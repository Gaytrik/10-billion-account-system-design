# Sequence Diagrams – 10 Billion Accounts

## 1. Username Availability Check

```mermaid
sequenceDiagram
    participant U as User
    participant API as Spring Boot API
    participant R as Redis
    participant B as Bloom Filter
    participant I as Identity Registry

    U->>API: Check username availability
    API->>API: Normalize username
    API->>R: Check cached result

    alt Cache hit
        R-->>API: Cached result
    else Cache miss
        API->>B: Check username
        alt Definitely absent
            B-->>API: Definitely not present
            API->>R: Cache AVAILABLE with short TTL
        else Possibly present
            B-->>API: Might be present
            API->>I: Verify authoritative record
            I-->>API: Available or taken
            API->>R: Cache result with TTL
        end
    end

    API-->>U: Return availability response
```

**Important:** Availability is only an informational check. Another user may reserve the username immediately afterward.

## 2. Account Signup Flow

```mermaid
sequenceDiagram
    participant U as User
    participant API as Spring Boot API
    participant I as Identity Registry
    participant DB as Account Database
    participant W as Recovery Worker

    U->>API: Submit signup with idempotency key
    API->>API: Validate and normalize identifiers

    API->>I: Reserve username atomically

    alt Username already taken
        I-->>API: Reservation rejected
        API-->>U: 409 Conflict
    else Username reserved
        I-->>API: Username reservation created

        API->>I: Reserve email atomically

        alt Email already taken
            I-->>API: Reservation rejected
            API->>I: Release username reservation
            API-->>U: 409 Conflict
        else Email reserved
            I-->>API: Email reservation created

            API->>API: Add identifiers to Bloom Filters
            API->>DB: Create account idempotently

            alt Account creation successful
                DB-->>API: Account persisted
                API->>I: Mark both reservations committed
                I-->>API: Reservations committed
                API-->>U: 201 Created
            else Account creation failed
                DB-->>API: Failure
                API->>W: Schedule reservation recovery
                API-->>U: Temporary error
            end
        end
    end
```

## 3. Failure Recovery

A recovery worker handles incomplete reservations.

Possible reservation states:

- PENDING: Identifier reserved, signup not completed.
- COMMITTED: Account successfully created.
- Released reservations are deleted.

Recovery rules:

1. Find expired PENDING reservations.
2. Insert an ABORTED account row if none exists, then read the row.
3. If the row is ACTIVE, commit the reservations.
4. If the row is ABORTED, release the reservations.
5. Retry recovery steps safely if they fail.

## 4. Idempotency

Every signup request should carry an idempotency key.

If a client retries because of a network timeout, the system checks the existing operation instead of creating another account.

This prevents duplicate account creation during retries.

## 5. Consistency Guarantee

The identity registry is the authoritative source for username and email uniqueness.

A successful signup is returned only after the account is persisted and both reservations are confirmed as committed.

For a distributed deployment, the reservation workflow must support retries, compensation, timeouts, and recovery.
