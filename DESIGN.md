

# 10 Billion Accounts – System Design

## 1. Project Overview

This project focuses on designing a highly scalable and reliable system that checks username and email availability during user registration.

The system should support up to 10 billion accounts while providing fast responses, preventing duplicate usernames and emails, and maintaining data consistency.

## 2. Problem Statement

The system must solve the following challenges:

- Check username and email availability within milliseconds.
- Prevent two users from registering with the same username or email.
- Handle billions of user accounts.
- Use memory efficiently.
- Support multiple users registering simultaneously.
- Protect data against server crashes and failures.

## 3. Goals

1. High availability.
2. Low response latency.
3. Data consistency.
4. Horizontal scalability.
5. Reliable account registration.
6. Efficient memory utilization.

## 4. Proposed Technology Stack

- Java 17
- Spring Boot
- PostgreSQL
- Redis
- Bloom Filter
- Apache Kafka (optional)
- Docker
- Git and GitHub

## 5. High-Level Architecture

The system will use a distributed architecture.

Components:

- Client: Sends registration requests.
- Spring Boot API: Handles signup and availability requests.
- Redis: Provides fast lookup and caching.
- Bloom Filter: Helps identify usernames that are definitely not registered.
- Distributed Database: Stores permanent account records and enforces uniqueness.

## 6. Key Design Requirements

The system must ensure that database-level uniqueness constraints are the final authority for preventing duplicate accounts.

Redis and Bloom Filters are optimization components and must not replace database consistency guarantees.

## 7. Scalability

The architecture should support horizontal scaling through multiple application instances, caching, and database partitioning.

## 8. Reliability

The system should handle application failures, database failures, cache failures, and network interruptions without losing committed account data.

## 9. Security

- Validate username and email inputs.
- Protect registration APIs.
- Never store passwords in plain text.
- Use secure authentication and authorization.

## 10. Future Improvements

- Multi-region deployment.
- Advanced database sharding.
- Monitoring and alerting.
- Automated recovery mechanisms.
- ## 6. Database Schema

The system uses a distributed database to store account information.

Each account contains:

- Account ID
- Username
- Email
- Password Hash
- Created At

Username and email must be unique.

The database uses unique constraints to prevent duplicate accounts.

## 7. Redis Caching

Redis is used to improve username and email availability lookup performance.

It stores frequently accessed availability information.

If Redis is unavailable, the system checks the authoritative database.

## 8. Bloom Filter

Bloom Filter is a memory-efficient probabilistic data structure.

It helps identify usernames that are definitely not registered.

It can return false positives, so database verification is required when an identifier might exist.

## 9. Concurrent Signup Handling

If two users try to register with the same username simultaneously:

1. Both requests reach the application.
2. Both requests attempt an atomic username reservation.
3. Only one request succeeds.
4. The other request receives a username already taken response.

Database uniqueness constraints provide the final protection.

## 10. Database Sharding

Sharding distributes account records across multiple database servers.

The system uses a distributed identity directory to maintain global username and email uniqueness.

This helps support billions of accounts.

## 11. Failure Handling

- Redis failure: Use the authoritative identity directory.
- Application crash: Retry using an idempotency key.
- Database failure: Return a temporary error and retry safely.
- Duplicate signup: Reject the duplicate reservation.
- Partial registration: Recover or release incomplete reservations.
