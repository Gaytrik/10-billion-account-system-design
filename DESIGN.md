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

### Check Username Availability

GET /api/v1/accounts/username/availability?username=gaytri123

Example response:

{
  "username": "gaytri123",
  "available": true
}

### Check Email Availability

GET /api/v1/accounts/email/availability?email=user@example.com

Example response:

{
  "email": "user@example.com",
  "available": true
}

### Register Account

POST /api/v1/accounts/signup

Example request:

{
  "username": "gaytri123",
  "email": "user@example.com",
  "password": "secure-password"
}

Possible responses:

- 201 Created: Account successfully registered.
- 409 Conflict: Username or email already exists.
- 400 Bad Request: Invalid input.
- 503 Service Unavailable: Reservation service temporarily unavailable.

Availability endpoints provide informational results only. The signup endpoint must always perform authoritative atomic reservations.

## 7. Database Schema

### Accounts Table

```sql
CREATE TABLE accounts (
    account_id UUID PRIMARY KEY,
    username VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

The account database stores committed account information.

### Identity Registry

The identity registry maintains unique ownership of normalized usernames and email addresses.

Conceptual schema:

```sql
CREATE TABLE identity_registry (
    identifier_type VARCHAR(20) NOT NULL,
    normalized_identifier VARCHAR(320) NOT NULL,
    account_id UUID NOT NULL,
    status VARCHAR(20) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (identifier_type, normalized_identifier)
);
```

The primary key guarantees uniqueness within the authoritative partition.

For a distributed deployment, identifier records are partitioned by a stable hash of the normalized identifier.

Username and email reservations may belong to different partitions. Therefore, signup requires a recoverable multi-step reservation workflow rather than assuming one local database transaction covers everything.

## 8. Global Identity Registry

A global identity registry ensures that the same normalized username or email always reaches the same authoritative partition.

Example routing:

```text
partition = hash(identifier_type + normalized_identifier)
             % number_of_partitions
```

A production design should use a stable partition map or consistent hashing strategy so that partition changes do not cause inconsistent routing.

The registry supports:

- Atomic identifier reservation.
- Unique ownership.
- Reservation status tracking.
- Reservation expiry.
- Recovery of incomplete registrations.

## 9. Redis Caching Strategy

Redis improves availability lookup performance.

Example keys:

```text
username:gaytri123
email:user@example.com
```

Possible cached values:

```text
TAKEN
AVAILABLE
```

Cache entries use a short TTL.

Important rules:

- Cache results are not authoritative.
- A stale AVAILABLE result must never allow duplicate registration.
- Signup always performs an authoritative reservation.
- Cache invalidation occurs after successful reservation.
- If Redis fails, the system falls back to the identity registry.

## 10. Bloom Filter Design

A Bloom Filter is a probabilistic data structure used to reduce unnecessary lookups.

It supports two outcomes:

- Definitely absent: The identifier is not in the filter.
- Possibly present: The identifier may exist and requires authoritative verification.

Bloom Filters can produce false positives but should not produce false negatives when correctly maintained.

The filter is an optimization only. It must never authorize a signup or reject a registration without checking authoritative state.

### Memory Estimation

For a standard Bloom Filter:

m = -(n × ln(p)) / (ln(2)²)

Where:

- n = number of stored identifiers.
- p = false positive probability.
- m = required number of bits.

For 10 billion identifiers and a 1% false positive probability:

- Approximately 9.6 bits per identifier.
- Approximately 96 billion bits.
- Approximately 12 GB of raw memory for one filter.

Username and email filters together require approximately 24 GB of raw memory, excluding replicas and
