# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-01 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 67,474,323 to 67,484,322) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 91 rounds/s | 285 rounds/s |
| Effects written | 783,508 (7,107/s) | 783,508 (22,349/s) |
| Time for the range | 110.2 s | 35.1 s |
| Stored size | 132.6 MiB | 524.6 MiB |
| Per round | 13.58 KiB | 53.72 KiB |
| Per effect | 174 bytes | 687 bytes |
| If all 66 M MainNet rounds were like these | 0.8 TiB | 3.3 TiB |

Block download is the same for both and not part of the table: 173 rounds/s from the public archival nodes (230,790 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 67.0 MiB, effects_by_token_bucket 52.4 MiB, effect_buckets_by_account_token 5.0 MiB, holdings_by_account 2.7 MiB, holdings_by_token 2.5 MiB
- PostgreSQL 17.12: effects_by_account_token 280.5 MiB, effects_by_token_bucket 210.8 MiB, holdings_by_token 10.8 MiB, accounts_touched_by_token 10.8 MiB, holdings_by_account 9.7 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 5,341 ASAs. 2,761 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 533,654 | 6,311 | 15,609 |
| asa:3145862805 |  | 69,414 | 10,365 | 10,366 |
| asa:849191641 |  | 36,452 | 2,542 | 8,666 |
| asa:127746157 |  | 34,607 | 0 | 1 |
| asa:31566704 |  | 28,742 | 349 | 2,818 |
| asa:127745593 |  | 19,132 | 0 | 1 |
| asa:127746786 |  | 11,014 | 0 | 1 |
| asa:3737581431 |  | 4,768 | 24 | 24 |
| asa:1284444444 |  | 4,226 | 17 | 30 |
| asa:3203964481 |  | 3,749 | 53 | 82 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.2 / 2.5 / 2.9 ms; 2,751 req/s, p95 12 ms | 0.5 / 0.6 / 0.9 ms; 5,157 req/s, p95 6 ms |
| account holdings | 2.0 / 3.0 / 4.2 ms; 1,579 req/s, p95 18 ms | 1.2 / 1.7 / 2.5 ms; 2,485 req/s, p95 10 ms |
| balance, latest | 3.1 / 4.9 / 7.8 ms; 1,308 req/s, p95 19 ms | 2.2 / 2.9 / 3.3 ms; 1,525 req/s, p95 16 ms |
| balance, past round | 2.8 / 3.4 / 3.9 ms; 1,391 req/s, p95 17 ms | 1.7 / 2.2 / 2.8 ms; 1,857 req/s, p95 13 ms |
| history, busiest account | 8.3 / 13.5 / 17.2 ms; 505 req/s, p95 68 ms | 4.4 / 7.0 / 10.1 ms; 884 req/s, p95 28 ms |
| history, typical account | 1.7 / 1.9 / 2.6 ms; 2,673 req/s, p95 9 ms | 1.3 / 1.8 / 2.2 ms; 2,373 req/s, p95 11 ms |
| holders, native, latest | 10.1 / 12.0 / 15.7 ms; 338 req/s, p95 67 ms | 2.0 / 2.9 / 5.0 ms; 1,298 req/s, p95 20 ms |
| holders, native, past round | 41.4 / 51.7 / 58.1 ms; 54 req/s, p95 347 ms | 6.8 / 7.8 / 9.8 ms; 355 req/s, p95 71 ms |
| holders, busiest ASA, latest | 3.5 / 4.7 / 5.8 ms; 561 req/s, p95 51 ms | 1.6 / 2.1 / 3.3 ms; 1,428 req/s, p95 17 ms |
| token info | 0.7 / 0.8 / 0.9 ms; 5,660 req/s, p95 5 ms | 0.4 / 0.6 / 0.7 ms; 7,025 req/s, p95 4 ms |

## voi

Measured on 2026-12-01 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 24,967,222 to 25,067,221) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 1,210 rounds/s | 8,366 rounds/s |
| Effects written | 89,459 (1,082/s) | 89,459 (7,484/s) |
| Time for the range | 82.7 s | 12.0 s |
| Stored size | 4.7 MiB | 49.4 MiB |
| Per round | 0.05 KiB | 0.51 KiB |
| Per effect | 55 bytes | 578 bytes |

Block download is the same for both and not part of the table: 62 rounds/s from the public archival nodes (5,960 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 2.8 MiB, effects_by_token_bucket 1.7 MiB, effect_buckets_by_account_token 0.0 MiB, holdings_by_account 0.0 MiB, holdings_by_token 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 28.4 MiB, effects_by_token_bucket 20.4 MiB, holdings_by_token 0.1 MiB, accounts_touched_by_token 0.1 MiB, holdings_by_account 0.1 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 17 ARC-200 tokens, 2 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 88,508 | 148 | 213 |
| asa:586896 |  | 196 | 1 | 2 |
| arc200:390001 |  | 120 | 3 | 6 |
| arc200:395614 |  | 84 | 3 | 8 |
| arc200:300279 |  | 78 | 19 | 21 |
| arc200:404004 |  | 76 | 18 | 19 |
| arc200:411311 |  | 76 | 18 | 19 |
| arc200:416000 |  | 76 | 18 | 19 |
| arc200:420019 |  | 76 | 18 | 19 |
| arc200:47138068 |  | 68 | 5 | 7 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.1 / 1.4 / 2.0 ms; 2,953 req/s, p95 10 ms | 0.6 / 0.7 / 0.9 ms; 5,951 req/s, p95 5 ms |
| account holdings | 1.8 / 2.3 / 3.3 ms; 1,571 req/s, p95 20 ms | 1.1 / 1.5 / 2.2 ms; 2,729 req/s, p95 9 ms |
| balance, latest | 2.8 / 3.5 / 4.0 ms; 1,323 req/s, p95 19 ms | 1.6 / 2.2 / 3.1 ms; 1,911 req/s, p95 12 ms |
| balance, past round | 3.0 / 4.2 / 5.7 ms; 1,354 req/s, p95 19 ms | 1.4 / 1.8 / 2.3 ms; 1,955 req/s, p95 12 ms |
| history, busiest account | 8.1 / 11.2 / 13.3 ms; 620 req/s, p95 52 ms | 4.6 / 5.5 / 6.3 ms; 751 req/s, p95 40 ms |
| history, typical account | 1.7 / 3.2 / 3.9 ms; 1,931 req/s, p95 15 ms | 1.2 / 2.2 / 2.5 ms; 2,165 req/s, p95 12 ms |
| holders, native, latest | 5.5 / 8.3 / 13.1 ms; 486 req/s, p95 51 ms | 1.7 / 2.5 / 3.3 ms; 1,368 req/s, p95 18 ms |
| holders, native, past round | 21.0 / 25.7 / 32.0 ms; 81 req/s, p95 238 ms | 5.9 / 6.5 / 7.6 ms; 399 req/s, p95 62 ms |
| holders, busiest ASA, latest | 2.0 / 2.3 / 2.7 ms; 1,919 req/s, p95 12 ms | 0.9 / 1.0 / 1.2 ms; 4,070 req/s, p95 5 ms |
| holders, busiest ARC-200, latest | 2.2 / 2.9 / 3.7 ms; 1,687 req/s, p95 14 ms | 0.9 / 1.2 / 1.8 ms; 3,738 req/s, p95 6 ms |
| token info | 0.7 / 0.9 / 0.9 ms; 5,814 req/s, p95 5 ms | 0.4 / 0.7 / 0.7 ms; 8,527 req/s, p95 3 ms |

