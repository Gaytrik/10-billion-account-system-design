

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
