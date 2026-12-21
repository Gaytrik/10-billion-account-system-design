# Capacity Estimation – 10 Billion Accounts

## 1. Assumptions

For initial capacity planning, assume:

- Total accounts: 10 billion
- Average username length: 20 bytes
- Average email length: 40 bytes
- Password hash: 60 bytes (approximate)
- Additional metadata: 100 bytes per account (approximate)

These are planning assumptions, not measured production values.

## 2. Account Storage Estimation

Estimated data per account:

| Field | Approximate Size |
|---|---:|
| Username | 20 bytes |
| Email | 40 bytes |
| Password hash | 60 bytes |
| Metadata | 100 bytes |
| Total | 220 bytes |

For 10 billion accounts:

220 bytes × 10 billion = 2.2 trillion bytes.

Approximately 2.2 TB of raw data.

This excludes database indexes, row overhead, replication, backups, and transaction logs. Actual storage will be significantly higher.

## 3. Bloom Filter Memory Estimation

Assumptions:

- Number of identifiers: 10 billion
- False positive probability: 1%

Formula:

m = -(n × ln(p)) / (ln(2)²)

Where:

- m = required number of bits
- n = number of identifiers
- p = false positive probability

For these assumptions:

- Approximately 9.6 bits per identifier.
- Approximately 96 billion bits.
- Approximately 12 GB of raw memory for one Bloom Filter.

If separate filters are maintained for usernames and emails, approximately 24 GB of raw memory is required.

This excludes replicas and operational overhead.

## 4. Database Distribution

The account database should be partitioned across multiple database servers.

The identity registry should use a separate partitioning strategy based on normalized username and email hashes.

This allows:

- Distributed storage.
- Horizontal scaling.
- Faster identifier lookups.
- Global uniqueness enforcement.

## 5. Redis Capacity

Redis memory depends on:

- Number of cached identifiers.
- Average key and value size.
- TTL configuration.
- Redis data structure overhead.
- Replication requirements.

The cache should contain frequently accessed availability results rather than all 10 billion accounts.

## 6. Important Considerations

These estimates are theoretical starting points.

Production capacity planning must include:

- Peak requests per second.
- Read-to-write traffic ratio.
- Index sizes.
- Database replication.
- Cache hit ratio.
- Network bandwidth.
- Failure and recovery capacity.
- Growth over time.

## 7. Conclusion

Bloom Filters can reduce unnecessary lookups using relatively little memory.

Database sharding distributes persistent account data, while the identity registry maintains global identifier uniqueness.

Actual infrastructure sizing requires load testing and benchmarking.
