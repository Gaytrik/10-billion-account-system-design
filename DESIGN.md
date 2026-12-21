# 10 Billion Accounts – System Design

## 1. Project Overview

This document proposes a distributed account registration system capable of supporting up to 10 billion accounts.

The system provides fast username and email availability checks while guaranteeing global uniqueness during account registration.

The design focuses on low latency, horizontal scalability, concurrency control, memory efficiency, and fault tolerance.

## 2. Problem Statement

The system must:

- Support up to 10 billion accounts.
- Check username and email availability within milliseconds under normal operating conditions.
- Prevent duplicate usernames and email addresses globally.
- Handle millions of concurrent availability requests.
- Support concurrent signup requests safely.
- Use memory efficiently.
- Recover from server crashes and network failures.

## 3. Non-Functional Requirements

| Requirement | Design Approach |
|---|---|
| Low latency | Redis cache and Bloom Filters |
| High availability | Multiple application instances |
| Scalability | Partitioned identity registry |
| Consistency | Atomic identifier reservations |
| Durability | Replicated persistent storage |
| Reliability | Idempotency and recovery workflows |
| Security | Input validation and password hashing |

Exact latency and availability targets must be validated through load testing.

## 4. Proposed Technology Stack

- Java 17
- Spring Boot
- PostgreSQL
- Redis
- Bloom Filter
- Apache Kafka (optional)
- Docker
- Prometheus and Grafana for monitoring

## 5. High-Level Architecture

The system contains the following components:

1. Client application
2. Load balancer
3. Spring Boot application instances
4. Redis cache
5. Bloom Filter service
6. Global Identity Registry
7. Partitioned PostgreSQL databases
8. Optional Kafka event processing

### Request Flow

Client → Load Balancer → Spring Boot API → Cache/Bloom Filter → Identity Registry → Database

The identity registry is responsible for authoritative username and email reservations.

Redis and Bloom Filters are performance optimizations, not sources of final uniqueness decisions.

## 6. API Design

```text
GET  /api/v1/accounts/username/availability?username=gaytri123
GET  /api/v1/accounts/email/availability?email=user@example.com
POST /api/v1/accounts/signup      (header: Idempotency-Key: <uuid>)
```

Availability response:

```json
{ "username": "gaytri123", "available": true }
```

Signup request:

```json
{ "username": "gaytri123", "email": "user@example.com", "password": "secure-password" }
```

Responses: 201 Created, 400 Invalid input, 409 Already taken (or key reused with a different body), 429 Too many requests, 503 Temporarily unavailable.

Availability results are informational only. Signup always performs an atomic reservation. Both availability APIs are rate limited to reduce account enumeration.

## 7. Database Schema

Identifiers are normalized (trimmed and lowercased) before hashing, storage and lookup.

```sql
-- Sharded by account_id
CREATE TABLE accounts (
    account_id UUID PRIMARY KEY,
    status VARCHAR(10) NOT NULL CHECK (status IN ('ACTIVE', 'ABORTED')),
    username VARCHAR(100),
    email VARCHAR(320),
    password_hash VARCHAR(255),
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CHECK (status = 'ABORTED' OR
           (username IS NOT NULL AND email IS NOT NULL AND password_hash IS NOT NULL))
);

-- Sharded by hash(identifier_type, normalized_identifier)
CREATE TABLE identity_registry (
    identifier_type VARCHAR(20) NOT NULL,
    normalized_identifier VARCHAR(320) NOT NULL,
    account_id UUID NOT NULL,
    operation_id UUID NOT NULL,
    status VARCHAR(20) NOT NULL CHECK (status IN ('PENDING', 'COMMITTED')),
    expires_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (identifier_type, normalized_identifier)
);
CREATE INDEX idx_pending ON identity_registry (expires_at) WHERE status = 'PENDING';

-- Sharded by operation_id (the Idempotency-Key)
CREATE TABLE signup_operations (
    operation_id UUID PRIMARY KEY,
    account_id UUID NOT NULL,
    request_hash VARCHAR(128) NOT NULL,
    status VARCHAR(20) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

`request_hash` must be a keyed hash (HMAC), because the request contains a password.

## 8. Concurrent Signup Handling

1. Create or load the signup operation using the idempotency key. A retry reuses the same `account_id`.
2. Reserve the username with `INSERT ... ON CONFLICT DO NOTHING`. If no row is inserted and the existing row has another `operation_id`, return 409.
3. Reserve the email the same way. On conflict, release the username and return 409.
4. Add both identifiers to the Bloom Filters.
5. Insert the ACTIVE account row.
6. Mark both reservations COMMITTED, update the operation, delete cache entries and return 201.

If two users request the same username together, the primary key lets only one insert succeed. A release deletes a row only when `operation_id` matches and status is PENDING.

## 9. Sharding Strategy

```text
logical_partition = stable_hash(identifier_type, normalized_identifier) % 4096
physical_shard    = partition_map[logical_partition]
```

The number of logical partitions stays fixed. To add servers, whole partitions are moved and the partition map is updated, with writes to a moving partition paused during the switch. One identifier therefore has exactly one authoritative owner at any time.

## 10. Redis Caching Strategy

- Keys such as `username:gaytri123`, values TAKEN or AVAILABLE, with a short TTL.
- Cache entries are deleted after a reservation or release.
- A concurrent read can still write a stale value back; the TTL limits how long it lasts.
- A stale value can never create a duplicate, because signup does not rely on the cache.
- If Redis is down, read from the registry and rate limit to protect it.

## 11. Bloom Filter Design

A Bloom Filter answers either "definitely absent" or "possibly present". "Possibly present" is verified in the registry.

- Identifiers are added at reservation time (step 4). If the update fails, the affected filter is marked unhealthy and bypassed until rebuilt.
- A standard filter cannot delete entries. Released identifiers only cause extra registry lookups. Periodic rebuilds remove them.
- A rebuild must also receive new writes before it replaces the old filter.
- The filter never authorizes a signup or rejects one on its own.

Memory: m = -(n x ln p) / (ln 2)^2. For n = 10 billion and p = 1%, m is about 96 billion bits, or 12 GB. Separate username and email filters need about 24 GB, excluding replicas. The filters are split into partitions across several nodes.

## 12. Failure Recovery

A worker scans each registry shard for expired PENDING reservations.

1. It tries to insert an ABORTED row for that `account_id` with `ON CONFLICT DO NOTHING`.
2. It reads the account row.
3. If the row is ACTIVE, the signup succeeded: mark reservations COMMITTED.
4. If the row is ABORTED, release the reservations. A delayed signup request can no longer create this account, because the primary key is already used.

The same key cannot restart an aborted signup; the client must send a new one. All recovery steps are safe to repeat.

## 13. Scalability and Availability

- API instances are stateless and scale behind a load balancer.
- Each database shard has replicas. Uniqueness decisions and pending checks use the primary.
- Synchronous replication protects committed reservations during failover.
- If the owning shard is unavailable, signup returns 503. Correctness is preferred over availability.
- Monitor latency, cache hit ratio, Bloom false positive rate, pending reservations and shard load.

## 14. Security

Passwords are hashed with Argon2id or bcrypt. All traffic uses TLS. Inputs are validated and signup is rate limited.

## 15. Trade-offs and Limitations

- Multi-step reservation avoids a distributed transaction but needs recovery logic.
- A username can stay blocked until an abandoned reservation expires.
- Synchronous replication increases write latency.
- Bloom Filters save lookups but add rebuild and consistency work.
- PostgreSQL sharding must be managed by the application or a sharding layer. A distributed SQL database is an alternative.
- Kafka is not needed for correctness and can be added for events such as welcome emails.
- This design has not been implemented or load tested.
