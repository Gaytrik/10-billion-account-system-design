Sequence Diagrams – 10 Billion Accounts
1. Username Availability Check
Identity Registry
Bloom Filter
Redis
Spring Boot API
User
Identity Registry
Bloom Filter
Redis
Spring Boot API
User
alt
[Definitely absent]
[Possibly present]
alt
[Cache hit]
[Cache miss]
Check username availability
Normalize username
Check cached result
Cached result
Check username
Definitely not present
Cache AVAILABLE with short TTL
Might be present
Verify authoritative record
Available or taken
Cache result with TTL
Return availability response

Important: Availability is only an informational check. Another user may reserve the username immediately afterward.

2. Account Signup Flow
Recovery Worker
Account Database
Identity Registry
Spring Boot API
User
Recovery Worker
Account Database
Identity Registry
Spring Boot API
User
alt
[Account creation successful]
[Account creation failed]
alt
[Email already taken]
[Email reserved]
alt
[Username already taken]
[Username reserved]
Submit signup with idempotency key
Validate and normalize identifiers
Reserve username atomically
Reservation rejected
409 Conflict
Username reservation created
Reserve email atomically
Reservation rejected
Release username reservation
409 Conflict
Email reservation created
Add identifiers to Bloom Filters
Create account idempotently
Account persisted
Mark both reservations committed
Reservations committed
201 Created
Failure
Schedule reservation recovery
Temporary error
3. Failure Recovery

A recovery worker handles incomplete reservations.

Possible reservation states:

PENDING: Identifier reserved, signup not completed.
COMMITTED: Account successfully created.
Released reservations are deleted.

Recovery rules:

Find expired PENDING reservations.
Insert an ABORTED account row if none exists, then read the row.
If the row is ACTIVE, commit the reservations.
If the row is ABORTED, release the reservations.
Retry recovery steps safely if they fail.
4. Idempotency

Every signup request should carry an idempotency key.

If a client retries because of a network timeout, the system checks the existing operation instead of creating another account.

This prevents duplicate account creation during retries.

5. Consistency Guarantee

The identity registry is the authoritative source for username and email uniqueness.

A successful signup is returned only after the account is persisted and both reservations are confirmed as committed.

For a distributed deployment, the reservation workflow must support retries, compensation, timeouts, and recovery.
