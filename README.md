# 10-billion-account-system-design
System design for scalable username and email availability checking
# 10 Billion Accounts – System Design

## Project Overview

A scalable system design for checking username and email availability during user registration.

## Problem

The system is designed to:

- Support up to 10 billion accounts.
- Check username and email availability quickly.
- Prevent duplicate registrations.
- Handle simultaneous signup requests.
- Maintain data consistency.
- Recover safely from failures.

## Technology Stack

- Java 17
- Spring Boot
- PostgreSQL
- Redis
- Bloom Filter
- Apache Kafka (optional)
- Docker

## Key Design Concepts

1. Database unique constraints
2. Redis caching
3. Bloom Filter
4. Concurrent signup handling
5. Database sharding
6. Global identity directory
7. Failure recovery

## Documentation

See [DESIGN.md](DESIGN.md) for the detailed system design.

## Author

Gaytri Dattatraya Kolhe
