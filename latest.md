# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-19 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 68,012,460 to 68,022,459) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 174 rounds/s | 333 rounds/s |
| Effects written | 689,017 (12,021/s) | 689,017 (22,944/s) |
| Time for the range | 57.3 s | 30.0 s |
| Stored size | 123.0 MiB | 475.1 MiB |
| Per round | 12.60 KiB | 48.65 KiB |
| Per effect | 182 bytes | 704 bytes |
| If all 66 M MainNet rounds were like these | 0.8 TiB | 3.0 TiB |

Block download is the same for both and not part of the table: 285 rounds/s from the public archival nodes (190,510 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 60.1 MiB, effects_by_token_bucket 46.9 MiB, effect_buckets_by_account_token 6.1 MiB, holdings_by_token 3.0 MiB, accounts_touched_by_token 3.0 MiB
- PostgreSQL 17.12: effects_by_account_token 246.4 MiB, effects_by_token_bucket 185.0 MiB, holdings_by_token 13.5 MiB, accounts_touched_by_token 13.4 MiB, holdings_by_account 12.1 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 13,073 ASAs. 4,663 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 471,742 | 6,526 | 18,767 |
| asa:849191641 |  | 41,217 | 2,660 | 7,561 |
| asa:31566704 |  | 35,638 | 430 | 8,520 |
| asa:127746157 |  | 34,613 | 0 | 1 |
| asa:127745593 |  | 19,147 | 0 | 1 |
| asa:3145863799 |  | 12,943 | 4,988 | 5,012 |
| asa:127746786 |  | 11,550 | 0 | 1 |
| asa:3737581431 |  | 4,800 | 24 | 24 |
| asa:1284444444 |  | 4,386 | 25 | 40 |
| asa:2726252423 |  | 2,720 | 29 | 90 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.8 / 1.5 / 2.6 ms; 5,806 req/s, p95 5 ms | 0.6 / 0.7 / 0.9 ms; 5,332 req/s, p95 6 ms |
| account holdings | 1.4 / 2.3 / 4.0 ms; 2,422 req/s, p95 12 ms | 1.2 / 1.5 / 1.7 ms; 2,563 req/s, p95 10 ms |
| balance, latest | 1.9 / 3.6 / 5.4 ms; 2,326 req/s, p95 12 ms | 1.8 / 2.3 / 2.5 ms; 1,870 req/s, p95 13 ms |
| balance, past round | 1.8 / 2.2 / 2.7 ms; 2,307 req/s, p95 11 ms | 1.5 / 2.0 / 2.7 ms; 2,052 req/s, p95 12 ms |
| history, busiest account | 5.7 / 8.7 / 10.7 ms; 787 req/s, p95 44 ms | 3.1 / 4.5 / 5.5 ms; 624 req/s, p95 41 ms |
| history, typical account | 1.1 / 1.5 / 2.0 ms; 3,860 req/s, p95 7 ms | 1.4 / 1.8 / 2.0 ms; 2,575 req/s, p95 10 ms |
| holders, native, latest | 6.8 / 9.8 / 11.9 ms; 543 req/s, p95 40 ms | 1.6 / 2.1 / 2.6 ms; 1,556 req/s, p95 17 ms |
| holders, native, past round | 14.0 / 19.8 / 25.7 ms; 145 req/s, p95 142 ms | 5.5 / 6.0 / 7.0 ms; 417 req/s, p95 59 ms |
| holders, busiest ASA, latest | 7.0 / 8.5 / 10.5 ms; 519 req/s, p95 40 ms | 1.4 / 1.8 / 1.9 ms; 1,671 req/s, p95 14 ms |
| token info | 0.4 / 0.5 / 0.6 ms; 12,342 req/s, p95 3 ms | 0.4 / 0.6 / 0.7 ms; 8,972 req/s, p95 3 ms |

## voi

Measured on 2026-12-19 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,522,925 to 25,622,924) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 1,464 rounds/s | 7,299 rounds/s |
| Effects written | 152,227 (2,229/s) | 152,227 (11,111/s) |
| Time for the range | 68.3 s | 13.7 s |
| Stored size | 8.2 MiB | 80.4 MiB |
| Per round | 0.08 KiB | 0.82 KiB |
| Per effect | 57 bytes | 554 bytes |

Block download is the same for both and not part of the table: 49 rounds/s from the public archival nodes (9,565 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 4.8 MiB, effects_by_token_bucket 3.3 MiB, effect_buckets_by_account_token 0.0 MiB, holdings_by_account 0.0 MiB, holdings_by_token 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 45.0 MiB, effects_by_token_bucket 34.9 MiB, holdings_by_token 0.1 MiB, accounts_touched_by_token 0.1 MiB, holdings_by_account 0.1 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 11 ARC-200 tokens, 3 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 151,782 | 136 | 155 |
| asa:586896 |  | 208 | 1 | 2 |
| arc200:300279 |  | 42 | 10 | 11 |
| arc200:404004 |  | 42 | 10 | 11 |
| arc200:411311 |  | 42 | 10 | 11 |
| arc200:416000 |  | 42 | 10 | 11 |
| arc200:420019 |  | 42 | 10 | 11 |
| arc200:799115 |  | 12 | 5 | 7 |
| arc200:390001 |  | 4 | 1 | 3 |
| arc200:420069 |  | 4 | 1 | 2 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.7 / 0.8 / 0.9 ms; 5,775 req/s, p95 6 ms | 0.5 / 0.6 / 0.7 ms; 5,756 req/s, p95 6 ms |
| account holdings | 1.1 / 1.2 / 1.4 ms; 3,405 req/s, p95 9 ms | 1.1 / 1.5 / 2.0 ms; 3,033 req/s, p95 8 ms |
| balance, latest | 1.8 / 2.2 / 2.6 ms; 2,596 req/s, p95 10 ms | 1.7 / 2.2 / 2.6 ms; 1,968 req/s, p95 12 ms |
| balance, past round | 1.8 / 2.2 / 2.3 ms; 2,509 req/s, p95 10 ms | 1.5 / 2.1 / 2.6 ms; 2,062 req/s, p95 12 ms |
| history, busiest account | 6.2 / 9.0 / 12.8 ms; 713 req/s, p95 49 ms | 4.5 / 5.3 / 6.3 ms; 747 req/s, p95 40 ms |
| history, typical account | 1.5 / 2.6 / 3.1 ms; 1,870 req/s, p95 17 ms | 1.4 / 3.0 / 4.4 ms; 1,901 req/s, p95 13 ms |
| holders, native, latest | 2.7 / 4.2 / 5.9 ms; 1,013 req/s, p95 27 ms | 1.7 / 2.5 / 3.1 ms; 1,429 req/s, p95 17 ms |
| holders, native, past round | 6.8 / 8.9 / 11.6 ms; 219 req/s, p95 94 ms | 5.4 / 6.1 / 7.9 ms; 414 req/s, p95 59 ms |
| holders, busiest ASA, latest | 1.0 / 1.2 / 1.6 ms; 3,789 req/s, p95 7 ms | 0.9 / 1.0 / 1.6 ms; 4,179 req/s, p95 5 ms |
| holders, busiest ARC-200, latest | 1.2 / 1.5 / 2.2 ms; 2,967 req/s, p95 9 ms | 0.9 / 1.2 / 1.4 ms; 3,279 req/s, p95 7 ms |
| token info | 0.4 / 0.5 / 0.5 ms; 13,741 req/s, p95 2 ms | 0.3 / 0.4 / 0.5 ms; 10,585 req/s, p95 3 ms |

