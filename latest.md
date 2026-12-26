# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-26 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 68,228,087 to 68,238,086) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 204 rounds/s | 346 rounds/s |
| Effects written | 617,035 (12,602/s) | 617,035 (21,336/s) |
| Time for the range | 49.0 s | 28.9 s |
| Stored size | 107.4 MiB | 417.4 MiB |
| Per round | 11.00 KiB | 42.74 KiB |
| Per effect | 178 bytes | 692 bytes |
| If all 66 M MainNet rounds were like these | 0.7 TiB | 2.6 TiB |

Block download is the same for both and not part of the table: 295 rounds/s from the public archival nodes (175,445 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 53.0 MiB, effects_by_token_bucket 42.1 MiB, effect_buckets_by_account_token 4.6 MiB, holdings_by_token 2.3 MiB, accounts_touched_by_token 2.3 MiB
- PostgreSQL 17.12: effects_by_account_token 221.1 MiB, effects_by_token_bucket 165.5 MiB, holdings_by_token 9.5 MiB, accounts_touched_by_token 9.5 MiB, holdings_by_account 8.7 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 17 ARC-200 tokens, 8,686 ASAs. 4,597 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 426,974 | 5,232 | 14,790 |
| asa:849191641 |  | 42,554 | 2,795 | 7,917 |
| asa:127746157 |  | 29,475 | 0 | 1 |
| asa:31566704 |  | 29,032 | 322 | 5,390 |
| asa:127745593 |  | 24,927 | 0 | 1 |
| asa:127746786 |  | 10,579 | 0 | 1 |
| asa:3737581431 |  | 4,800 | 23 | 24 |
| asa:3145863799 |  | 4,525 | 1,836 | 1,850 |
| asa:1284444444 |  | 4,335 | 11 | 26 |
| asa:2726252423 |  | 2,271 | 34 | 57 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.1 / 2.1 / 3.0 ms; 5,276 req/s, p95 7 ms | 0.5 / 0.7 / 1.6 ms; 5,874 req/s, p95 5 ms |
| account holdings | 1.3 / 2.4 / 3.0 ms; 2,486 req/s, p95 13 ms | 1.3 / 1.9 / 2.7 ms; 2,227 req/s, p95 11 ms |
| balance, latest | 1.9 / 2.7 / 3.4 ms; 2,360 req/s, p95 11 ms | 2.1 / 2.6 / 2.9 ms; 1,546 req/s, p95 16 ms |
| balance, past round | 1.7 / 2.1 / 2.6 ms; 2,661 req/s, p95 10 ms | 1.8 / 2.4 / 2.9 ms; 1,771 req/s, p95 14 ms |
| history, busiest account | 3.8 / 7.6 / 12.3 ms; 517 req/s, p95 60 ms | 4.2 / 6.0 / 7.0 ms; 922 req/s, p95 27 ms |
| history, typical account | 1.2 / 1.5 / 2.3 ms; 3,056 req/s, p95 9 ms | 1.5 / 1.8 / 2.0 ms; 2,266 req/s, p95 11 ms |
| holders, native, latest | 6.4 / 8.5 / 9.4 ms; 555 req/s, p95 43 ms | 2.0 / 2.8 / 3.7 ms; 1,190 req/s, p95 22 ms |
| holders, native, past round | 12.8 / 15.8 / 20.1 ms; 159 req/s, p95 128 ms | 6.5 / 7.9 / 12.6 ms; 355 req/s, p95 69 ms |
| holders, busiest ASA, latest | 6.5 / 7.6 / 11.8 ms; 553 req/s, p95 38 ms | 1.7 / 2.2 / 3.0 ms; 1,350 req/s, p95 17 ms |
| holders, busiest ARC-200, latest | 1.1 / 1.4 / 2.4 ms; 3,325 req/s, p95 8 ms | 1.0 / 1.2 / 1.6 ms; 3,357 req/s, p95 7 ms |
| token info | 0.4 / 0.5 / 0.6 ms; 11,544 req/s, p95 3 ms | 0.4 / 0.7 / 1.2 ms; 6,926 req/s, p95 4 ms |

## voi

Measured on 2026-12-26 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,744,349 to 25,844,348) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 1,522 rounds/s | 6,621 rounds/s |
| Effects written | 137,164 (2,088/s) | 137,164 (9,082/s) |
| Time for the range | 65.7 s | 15.1 s |
| Stored size | 6.5 MiB | 74.4 MiB |
| Per round | 0.07 KiB | 0.76 KiB |
| Per effect | 50 bytes | 569 bytes |

Block download is the same for both and not part of the table: 64 rounds/s from the public archival nodes (3,931 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 3.9 MiB, effects_by_token_bucket 2.5 MiB, effect_buckets_by_account_token 0.0 MiB, holdings_by_account 0.0 MiB, holdings_by_token 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 42.7 MiB, effects_by_token_bucket 30.9 MiB, holdings_by_token 0.2 MiB, accounts_touched_by_token 0.2 MiB, holdings_by_account 0.2 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 21 ARC-200 tokens, 4 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 135,316 | 134 | 160 |
| asa:586896 |  | 446 | 1 | 2 |
| arc200:390001 |  | 336 | 14 | 19 |
| arc200:420069 |  | 176 | 6 | 21 |
| arc200:40153155 |  | 160 | 5 | 10 |
| arc200:300279 |  | 90 | 17 | 23 |
| arc200:404004 |  | 86 | 15 | 21 |
| arc200:420024 |  | 82 | 3 | 7 |
| asa:40152679 |  | 72 | 1 | 2 |
| arc200:410419 |  | 56 | 3 | 11 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.7 / 1.0 / 1.3 ms; 6,262 req/s, p95 5 ms | 0.5 / 0.7 / 0.8 ms; 5,658 req/s, p95 5 ms |
| account holdings | 1.1 / 1.6 / 2.3 ms; 2,737 req/s, p95 11 ms | 1.2 / 1.6 / 2.2 ms; 2,716 req/s, p95 9 ms |
| balance, latest | 2.1 / 2.9 / 3.6 ms; 2,165 req/s, p95 12 ms | 1.8 / 2.4 / 2.7 ms; 1,681 req/s, p95 14 ms |
| balance, past round | 1.9 / 2.8 / 3.3 ms; 2,113 req/s, p95 12 ms | 1.7 / 2.2 / 2.4 ms; 1,699 req/s, p95 14 ms |
| history, busiest account | 5.0 / 7.2 / 7.8 ms; 972 req/s, p95 30 ms | 5.8 / 7.5 / 8.3 ms; 786 req/s, p95 37 ms |
| history, typical account | 1.5 / 2.6 / 3.3 ms; 2,040 req/s, p95 15 ms | 1.5 / 2.7 / 3.2 ms; 1,522 req/s, p95 16 ms |
| holders, native, latest | 2.6 / 3.8 / 5.2 ms; 1,071 req/s, p95 24 ms | 2.0 / 2.8 / 4.3 ms; 1,222 req/s, p95 21 ms |
| holders, native, past round | 6.7 / 9.5 / 16.0 ms; 207 req/s, p95 104 ms | 6.6 / 7.5 / 8.3 ms; 357 req/s, p95 66 ms |
| holders, busiest ASA, latest | 1.1 / 1.4 / 1.6 ms; 3,695 req/s, p95 7 ms | 1.0 / 1.1 / 1.1 ms; 3,694 req/s, p95 6 ms |
| holders, busiest ARC-200, latest | 1.3 / 1.7 / 2.3 ms; 2,606 req/s, p95 11 ms | 1.1 / 1.4 / 1.7 ms; 2,869 req/s, p95 8 ms |
| token info | 0.4 / 0.5 / 0.6 ms; 10,019 req/s, p95 3 ms | 0.4 / 0.4 / 0.5 ms; 8,226 req/s, p95 3 ms |

