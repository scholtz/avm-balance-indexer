# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-12 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 67,808,876 to 67,818,875) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 100 rounds/s | 466 rounds/s |
| Effects written | 600,839 (5,995/s) | 600,839 (28,026/s) |
| Time for the range | 100.2 s | 21.4 s |
| Stored size | 108.3 MiB | 415.7 MiB |
| Per round | 11.09 KiB | 42.57 KiB |
| Per effect | 183 bytes | 702 bytes |
| If all 66 M MainNet rounds were like these | 0.7 TiB | 2.6 TiB |

Block download is the same for both and not part of the table: 309 rounds/s from the public archival nodes (141,923 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 54.5 MiB, effects_by_token_bucket 39.8 MiB, effect_buckets_by_account_token 5.6 MiB, holdings_by_token 2.6 MiB, accounts_touched_by_token 2.6 MiB
- PostgreSQL 17.12: effects_by_account_token 216.8 MiB, effects_by_token_bucket 162.5 MiB, holdings_by_token 11.8 MiB, accounts_touched_by_token 11.8 MiB, holdings_by_account 10.8 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 4,757 ASAs. 2,718 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 407,962 | 5,498 | 18,906 |
| asa:849191641 |  | 72,029 | 4,129 | 11,888 |
| asa:31566704 |  | 36,664 | 275 | 5,130 |
| asa:3145862805 |  | 30,564 | 4,183 | 4,184 |
| asa:1284444444 |  | 5,281 | 10 | 31 |
| asa:3737581431 |  | 4,800 | 24 | 24 |
| asa:2726252423 |  | 2,041 | 20 | 44 |
| asa:386192725 |  | 1,657 | 22 | 81 |
| asa:3777442148 |  | 1,321 | 0 | 661 |
| asa:3777442149 |  | 1,321 | 0 | 661 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.2 / 2.6 / 3.5 ms; 2,713 req/s, p95 11 ms | 0.6 / 0.8 / 1.0 ms; 4,684 req/s, p95 6 ms |
| account holdings | 1.9 / 3.3 / 4.1 ms; 1,608 req/s, p95 18 ms | 1.3 / 1.4 / 2.2 ms; 2,336 req/s, p95 11 ms |
| balance, latest | 3.2 / 6.9 / 8.0 ms; 1,311 req/s, p95 19 ms | 1.8 / 2.2 / 2.8 ms; 1,756 req/s, p95 14 ms |
| balance, past round | 2.8 / 3.2 / 3.6 ms; 1,368 req/s, p95 18 ms | 1.6 / 2.0 / 2.6 ms; 1,780 req/s, p95 13 ms |
| history, busiest account | 7.8 / 11.8 / 15.7 ms; 653 req/s, p95 44 ms | 5.5 / 7.2 / 7.9 ms; 815 req/s, p95 37 ms |
| history, typical account | 1.6 / 1.8 / 2.1 ms; 2,574 req/s, p95 10 ms | 1.2 / 1.7 / 2.3 ms; 2,409 req/s, p95 10 ms |
| holders, native, latest | 14.3 / 18.0 / 23.7 ms; 288 req/s, p95 70 ms | 2.1 / 2.9 / 4.2 ms; 1,351 req/s, p95 18 ms |
| holders, native, past round | 35.8 / 45.6 / 51.3 ms; 57 req/s, p95 339 ms | 5.6 / 6.2 / 6.9 ms; 471 req/s, p95 51 ms |
| holders, busiest ASA, latest | 12.5 / 14.0 / 15.9 ms; 309 req/s, p95 66 ms | 1.7 / 2.1 / 2.2 ms; 1,425 req/s, p95 16 ms |
| token info | 0.7 / 0.9 / 1.0 ms; 5,946 req/s, p95 5 ms | 0.4 / 0.5 / 0.6 ms; 7,186 req/s, p95 4 ms |

## voi

Measured on 2026-12-12 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,313,700 to 25,413,699) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 852 rounds/s | 8,302 rounds/s |
| Effects written | 126,995 (1,082/s) | 126,995 (10,543/s) |
| Time for the range | 117.4 s | 12.0 s |
| Stored size | 5.2 MiB | 66.4 MiB |
| Per round | 0.05 KiB | 0.68 KiB |
| Per effect | 43 bytes | 548 bytes |

Block download is the same for both and not part of the table: 56 rounds/s from the public archival nodes (1,375 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 3.2 MiB, effects_by_token_bucket 1.9 MiB, effect_buckets_by_account_token 0.0 MiB, holdings_by_account 0.0 MiB, holdings_by_token 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 37.5 MiB, effects_by_token_bucket 28.3 MiB, holdings_by_token 0.1 MiB, accounts_touched_by_token 0.1 MiB, holdings_by_account 0.1 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 10 ARC-200 tokens, 1 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 126,588 | 168 | 189 |
| asa:586896 |  | 188 | 1 | 2 |
| arc200:300279 |  | 44 | 10 | 14 |
| arc200:404004 |  | 38 | 12 | 13 |
| arc200:411311 |  | 38 | 12 | 13 |
| arc200:416000 |  | 38 | 12 | 13 |
| arc200:420019 |  | 38 | 12 | 13 |
| arc200:390001 |  | 12 | 2 | 6 |
| arc200:420069 |  | 6 | 2 | 4 |
| arc200:770561 |  | 2 | 1 | 2 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.0 / 2.0 / 2.4 ms; 3,177 req/s, p95 10 ms | 0.6 / 0.8 / 1.0 ms; 4,792 req/s, p95 6 ms |
| account holdings | 1.7 / 2.0 / 3.2 ms; 1,779 req/s, p95 16 ms | 1.2 / 1.4 / 2.0 ms; 2,659 req/s, p95 9 ms |
| balance, latest | 2.7 / 3.2 / 3.6 ms; 1,441 req/s, p95 17 ms | 1.8 / 2.2 / 2.8 ms; 1,829 req/s, p95 13 ms |
| balance, past round | 2.7 / 3.1 / 3.5 ms; 1,431 req/s, p95 17 ms | 1.6 / 1.9 / 2.6 ms; 1,792 req/s, p95 14 ms |
| history, busiest account | 8.4 / 11.3 / 12.7 ms; 581 req/s, p95 61 ms | 5.3 / 6.9 / 7.5 ms; 827 req/s, p95 38 ms |
| history, typical account | 2.0 / 4.6 / 7.0 ms; 1,640 req/s, p95 17 ms | 1.3 / 2.4 / 2.6 ms; 1,985 req/s, p95 13 ms |
| holders, native, latest | 3.6 / 5.8 / 11.8 ms; 641 req/s, p95 40 ms | 1.9 / 2.6 / 3.4 ms; 1,291 req/s, p95 19 ms |
| holders, native, past round | 15.0 / 18.5 / 22.2 ms; 93 req/s, p95 214 ms | 5.4 / 6.0 / 6.6 ms; 482 req/s, p95 51 ms |
| holders, busiest ASA, latest | 2.0 / 2.3 / 2.5 ms; 1,917 req/s, p95 13 ms | 0.9 / 1.0 / 1.2 ms; 3,802 req/s, p95 6 ms |
| holders, busiest ARC-200, latest | 2.2 / 2.8 / 3.3 ms; 1,449 req/s, p95 16 ms | 1.0 / 1.2 / 1.5 ms; 3,175 req/s, p95 7 ms |
| token info | 0.7 / 0.8 / 0.9 ms; 5,645 req/s, p95 5 ms | 0.4 / 0.5 / 0.5 ms; 8,181 req/s, p95 4 ms |

