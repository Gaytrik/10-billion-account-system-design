# System Architecture – 10 Billion Accounts

## 1. High-Level Architecture

```mermaid
flowchart TD
    A[Client Application] --> B[Load Balancer]
    B --> C[Spring Boot API Cluster]

    C --> D[Availability Check API]
    C --> E[Signup API]

    D --> F[Redis Cache]
    D --> G[Bloom Filter]

    F --> H[Global Identity Registry]
    G --> H

    E --> H
    H --> I[Username Partitions]
    H --> J[Email Partitions]

    E --> K[Account Database Shards]

    K --> L[Committed Account Records]
    H --> M[Reservation Recovery Worker]
```

## 2. Availability Check Flow

1. Client requests username or email availability.
2. Spring Boot receives the request.
3. Redis is checked for a cached result.
4. On a cache miss, the Bloom Filter may help identify definitely absent identifiers.
5. Potential matches are verified against the authoritative identity registry.
6. The API returns the availability result.

The availability response is informational. It does not reserve the identifier.

## 3. Signup Flow

1. Client submits username, email, and password.
2. API validates and normalizes the identifiers.
3. The system reserves the username atomically.
4. The system reserves the email atomically.
5. Identifiers are added to the Bloom Filters.
6. Account information is persisted.
7. Reservations are marked committed.
8. Cache entries are invalidated.
9. API returns a successful response.

If a reservation fails, the system releases any reservation already acquired or schedules safe recovery.

## 4. Important Design Principle

The Global Identity Registry is the authoritative source for identifier uniqueness.

Redis and Bloom Filters are optimization layers. They cannot replace atomic reservations.

## 5. Scalability

- Multiple Spring Boot instances handle incoming requests.
- Identity records are partitioned by normalized identifier.
- Account records are distributed across database shards.
- Redis and Bloom Filters reduce unnecessary database lookups.
- Recovery workers handle incomplete reservations.
