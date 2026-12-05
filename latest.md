# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-05 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 67,586,527 to 67,596,526) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 74 rounds/s | 172 rounds/s |
| Effects written | 1,032,834 (7,630/s) | 1,032,834 (17,748/s) |
| Time for the range | 135.4 s | 58.2 s |
| Stored size | 174.9 MiB | 691.3 MiB |
| Per round | 17.91 KiB | 70.79 KiB |
| Per effect | 174 bytes | 688 bytes |
| If all 66 M MainNet rounds were like these | 1.1 TiB | 4.4 TiB |

Block download is the same for both and not part of the table: 287 rounds/s from the public archival nodes (254,233 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 90.9 MiB, effects_by_token_bucket 68.4 MiB, effect_buckets_by_account_token 5.8 MiB, holdings_by_token 2.9 MiB, accounts_touched_by_token 2.9 MiB
- PostgreSQL 17.12: effects_by_account_token 371.6 MiB, effects_by_token_bucket 278.3 MiB, holdings_by_token 12.7 MiB, accounts_touched_by_token 12.7 MiB, holdings_by_account 11.5 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 9,971 ASAs. 5,650 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 658,102 | 6,647 | 18,792 |
| asa:31566704 |  | 96,852 | 531 | 6,036 |
| asa:849191641 |  | 62,866 | 3,760 | 10,566 |
| asa:127746157 |  | 25,727 | 0 | 1 |
| asa:3145862805 |  | 20,220 | 2,659 | 2,660 |
| asa:127745593 |  | 14,744 | 0 | 1 |
| asa:127746786 |  | 9,193 | 0 | 1 |
| asa:971384592 |  | 7,487 | 35 | 49 |
| asa:3203964481 |  | 6,556 | 26 | 80 |
| asa:386192725 |  | 6,067 | 49 | 120 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.3 / 3.7 / 5.6 ms; 2,856 req/s, p95 10 ms | 0.8 / 0.9 / 1.4 ms; 3,240 req/s, p95 9 ms |
| account holdings | 2.0 / 3.6 / 7.3 ms; 1,753 req/s, p95 15 ms | 1.9 / 2.4 / 3.0 ms; 1,477 req/s, p95 17 ms |
| balance, latest | 3.2 / 5.4 / 6.4 ms; 1,383 req/s, p95 18 ms | 3.0 / 3.8 / 4.3 ms; 967 req/s, p95 25 ms |
| balance, past round | 2.8 / 3.2 / 4.0 ms; 1,262 req/s, p95 19 ms | 2.4 / 3.2 / 4.0 ms; 1,102 req/s, p95 22 ms |
| history, busiest account | 8.0 / 12.7 / 18.5 ms; 606 req/s, p95 55 ms | 4.4 / 6.8 / 9.1 ms; 651 req/s, p95 38 ms |
| history, typical account | 1.7 / 2.0 / 2.5 ms; 2,503 req/s, p95 11 ms | 1.9 / 2.5 / 3.1 ms; 1,384 req/s, p95 18 ms |
| holders, native, latest | 10.5 / 13.6 / 15.9 ms; 328 req/s, p95 68 ms | 2.9 / 3.8 / 4.8 ms; 894 req/s, p95 27 ms |
| holders, native, past round | 37.1 / 46.9 / 54.2 ms; 61 req/s, p95 313 ms | 9.2 / 10.4 / 13.5 ms; 243 req/s, p95 99 ms |
| holders, busiest ASA, latest | 58.8 / 63.4 / 69.9 ms; 85 req/s, p95 230 ms | 3.1 / 3.8 / 5.9 ms; 673 req/s, p95 38 ms |
| token info | 0.7 / 0.9 / 0.9 ms; 6,066 req/s, p95 4 ms | 0.6 / 0.8 / 1.2 ms; 4,397 req/s, p95 6 ms |

## voi

Measured on 2026-12-05 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,084,535 to 25,184,534) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 1,356 rounds/s | 5,107 rounds/s |
| Effects written | 79,903 (1,083/s) | 79,903 (4,081/s) |
| Time for the range | 73.8 s | 19.6 s |
| Stored size | 4.2 MiB | 44.3 MiB |
| Per round | 0.04 KiB | 0.45 KiB |
| Per effect | 54 bytes | 581 bytes |

Block download is the same for both and not part of the table: 25 rounds/s from the public archival nodes (3,975 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 2.5 MiB, effects_by_token_bucket 1.5 MiB, effect_buckets_by_account_token 0.1 MiB, holdings_by_account 0.0 MiB, holdings_by_token 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 25.5 MiB, effects_by_token_bucket 18.1 MiB, holdings_by_token 0.2 MiB, accounts_touched_by_token 0.2 MiB, holdings_by_account 0.2 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 22 ARC-200 tokens, 6 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 78,391 | 271 | 303 |
| asa:586896 |  | 412 | 1 | 2 |
| arc200:390001 |  | 240 | 11 | 16 |
| arc200:47138068 |  | 132 | 5 | 11 |
| arc200:300279 |  | 108 | 16 | 23 |
| arc200:395614 |  | 102 | 5 | 13 |
| arc200:420069 |  | 68 | 6 | 10 |
| arc200:404004 |  | 62 | 12 | 13 |
| arc200:411311 |  | 62 | 12 | 13 |
| arc200:416000 |  | 62 | 12 | 13 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.1 / 1.6 / 2.4 ms; 2,977 req/s, p95 10 ms | 0.8 / 0.9 / 1.1 ms; 3,140 req/s, p95 9 ms |
| account holdings | 1.7 / 2.0 / 2.8 ms; 1,774 req/s, p95 17 ms | 1.8 / 2.2 / 2.9 ms; 1,588 req/s, p95 15 ms |
| balance, latest | 2.9 / 3.3 / 4.5 ms; 1,452 req/s, p95 17 ms | 2.7 / 3.4 / 3.8 ms; 1,138 req/s, p95 21 ms |
| balance, past round | 2.7 / 3.2 / 3.6 ms; 1,163 req/s, p95 23 ms | 2.3 / 3.0 / 3.5 ms; 1,227 req/s, p95 19 ms |
| history, busiest account | 8.2 / 10.6 / 12.5 ms; 522 req/s, p95 64 ms | 7.2 / 10.6 / 12.2 ms; 509 req/s, p95 63 ms |
| history, typical account | 1.7 / 2.6 / 3.5 ms; 2,336 req/s, p95 11 ms | 1.7 / 3.0 / 4.0 ms; 1,683 req/s, p95 14 ms |
| holders, native, latest | 4.8 / 6.3 / 8.6 ms; 548 req/s, p95 43 ms | 2.8 / 3.6 / 4.3 ms; 959 req/s, p95 23 ms |
| holders, native, past round | 21.2 / 26.8 / 29.1 ms; 75 req/s, p95 256 ms | 9.4 / 10.1 / 12.4 ms; 223 req/s, p95 107 ms |
| holders, busiest ASA, latest | 2.0 / 2.3 / 2.7 ms; 1,890 req/s, p95 13 ms | 1.6 / 1.7 / 1.8 ms; 2,148 req/s, p95 10 ms |
| holders, busiest ARC-200, latest | 2.2 / 2.9 / 3.8 ms; 1,470 req/s, p95 17 ms | 1.8 / 2.1 / 2.5 ms; 1,826 req/s, p95 12 ms |
| token info | 0.7 / 0.9 / 1.0 ms; 5,711 req/s, p95 5 ms | 0.6 / 0.7 / 0.8 ms; 4,615 req/s, p95 6 ms |

