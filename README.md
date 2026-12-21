# 10 Billion Accounts – System Design

A distributed system design for checking username and email availability at massive scale.

## 1. Project Overview

This project explores how to design a scalable, reliable, and memory-efficient account registration system capable of supporting up to 10 billion accounts.

The system focuses on fast availability checks, global uniqueness, concurrent registration requests, and fault tolerance.

## 2. Problem Requirements

- Support up to 10 billion accounts.
- Provide low-latency username and email availability checks.
- Guarantee globally unique usernames and email addresses.
- Handle concurrent signup requests safely.
- Scale horizontally across multiple servers.
- Recover from application, cache, and database failures.

## 3. Proposed Technology Stack

| Technology | Purpose |
|---|---|
| Java 17 | Backend development |
| Spring Boot | REST APIs |
| PostgreSQL | Persistent data storage |
| Redis | Availability caching |
| Bloom Filter | Fast probabilistic membership checks |
| Apache Kafka | Optional asynchronous processing |
| Docker | Containerization |

## 4. Key Architecture Concepts

- Global identity registry for username and email uniqueness.
- Redis caching for frequently requested availability checks.
- Bloom Filters to reduce unnecessary database lookups.
- Atomic identifier reservation to prevent duplicate registrations.
- Database partitioning and sharding for horizontal scalability.
- Idempotency and recovery mechanisms for reliable signup.

## 5. Documentation

See [DESIGN.md](DESIGN.md) for the detailed architecture, API design, database strategy, concurrency handling, scalability, and failure recovery.

## 6. Project Status

Design proposal. Not implemented or load tested.

## 7. Author

Gaytri Dattatraya Kolhe
