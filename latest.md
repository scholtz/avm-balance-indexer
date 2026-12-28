# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-28 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 68,291,373 to 68,301,372) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 116 rounds/s | 236 rounds/s |
| Effects written | 796,302 (9,237/s) | 796,302 (18,769/s) |
| Time for the range | 86.2 s | 42.4 s |
| Stored size | 133.5 MiB | 536.4 MiB |
| Per round | 13.67 KiB | 54.92 KiB |
| Per effect | 172 bytes | 690 bytes |
| If all 66 M MainNet rounds were like these | 0.8 TiB | 3.4 TiB |

Block download is the same for both and not part of the table: 285 rounds/s from the public archival nodes (216,204 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 67.5 MiB, effects_by_token_bucket 52.7 MiB, effect_buckets_by_account_token 5.2 MiB, holdings_by_token 2.6 MiB, accounts_touched_by_token 2.5 MiB
- PostgreSQL 17.12: effects_by_account_token 285.9 MiB, effects_by_token_bucket 213.7 MiB, holdings_by_token 11.6 MiB, accounts_touched_by_token 11.5 MiB, holdings_by_account 10.6 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 5 ARC-200 tokens, 7,491 ASAs. 3,903 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 556,588 | 4,926 | 17,611 |
| asa:31566704 |  | 57,494 | 481 | 6,903 |
| asa:849191641 |  | 52,418 | 3,370 | 9,359 |
| asa:127746157 |  | 30,372 | 0 | 1 |
| asa:127745593 |  | 23,866 | 0 | 1 |
| asa:127746786 |  | 10,967 | 0 | 1 |
| asa:1284444444 |  | 5,466 | 16 | 29 |
| asa:3737581431 |  | 4,800 | 23 | 24 |
| asa:3203964481 |  | 2,733 | 60 | 93 |
| asa:2726252423 |  | 2,535 | 34 | 62 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.3 / 2.8 / 3.9 ms; 3,035 req/s, p95 11 ms | 0.9 / 1.2 / 1.6 ms; 3,526 req/s, p95 8 ms |
| account holdings | 1.9 / 3.0 / 3.7 ms; 1,709 req/s, p95 17 ms | 1.9 / 2.2 / 2.9 ms; 1,807 req/s, p95 14 ms |
| balance, latest | 3.0 / 5.7 / 8.9 ms; 1,469 req/s, p95 18 ms | 2.6 / 3.2 / 4.0 ms; 1,264 req/s, p95 19 ms |
| balance, past round | 2.6 / 3.1 / 3.4 ms; 1,539 req/s, p95 16 ms | 2.1 / 2.7 / 3.5 ms; 1,384 req/s, p95 17 ms |
| history, busiest account | 7.5 / 15.0 / 19.5 ms; 588 req/s, p95 63 ms | 6.4 / 8.9 / 10.8 ms; 514 req/s, p95 58 ms |
| history, typical account | 1.5 / 1.8 / 2.2 ms; 3,310 req/s, p95 9 ms | 1.7 / 2.2 / 2.7 ms; 2,051 req/s, p95 12 ms |
| holders, native, latest | 12.8 / 15.2 / 16.8 ms; 295 req/s, p95 77 ms | 2.5 / 3.4 / 4.5 ms; 1,057 req/s, p95 21 ms |
| holders, native, past round | 28.4 / 34.5 / 38.4 ms; 78 req/s, p95 246 ms | 7.8 / 8.7 / 9.9 ms; 308 req/s, p95 79 ms |
| holders, busiest ASA, latest | 49.6 / 55.8 / 61.4 ms; 100 req/s, p95 197 ms | 2.8 / 3.4 / 3.8 ms; 877 req/s, p95 26 ms |
| holders, busiest ARC-200, latest | 1.7 / 2.1 / 2.4 ms; 2,277 req/s, p95 11 ms | 1.3 / 1.6 / 1.8 ms; 2,669 req/s, p95 9 ms |
| token info | 0.6 / 0.7 / 0.9 ms; 8,638 req/s, p95 3 ms | 0.6 / 0.7 / 0.7 ms; 5,343 req/s, p95 5 ms |

## voi

Measured on 2026-12-28 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,808,923 to 25,908,922) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 1,037 rounds/s | 4,620 rounds/s |
| Effects written | 171,532 (1,779/s) | 171,532 (7,924/s) |
| Time for the range | 96.4 s | 21.6 s |
| Stored size | 11.5 MiB | 94.8 MiB |
| Per round | 0.12 KiB | 0.97 KiB |
| Per effect | 70 bytes | 579 bytes |

Block download is the same for both and not part of the table: 65 rounds/s from the public archival nodes (13,273 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 6.7 MiB, effects_by_token_bucket 4.6 MiB, effect_buckets_by_account_token 0.1 MiB, holdings_by_token 0.0 MiB, holdings_by_account 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 53.9 MiB, effects_by_token_bucket 40.1 MiB, holdings_by_token 0.2 MiB, accounts_touched_by_token 0.2 MiB, holdings_by_account 0.2 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 34 ARC-200 tokens, 9 ASAs. 1 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 154,344 | 174 | 206 |
| arc200:390001 |  | 6,840 | 20 | 26 |
| arc200:410811 |  | 3,666 | 4 | 13 |
| arc200:410111 |  | 3,460 | 3 | 24 |
| asa:586896 |  | 800 | 1 | 2 |
| arc200:420069 |  | 464 | 21 | 23 |
| arc200:47138068 |  | 237 | 9 | 13 |
| arc200:40153155 |  | 156 | 7 | 15 |
| arc200:395614 |  | 148 | 6 | 10 |
| arc200:410419 |  | 134 | 7 | 10 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.2 / 1.4 / 2.1 ms; 3,946 req/s, p95 7 ms | 0.8 / 1.0 / 1.1 ms; 3,796 req/s, p95 9 ms |
| account holdings | 1.8 / 2.1 / 3.2 ms; 1,971 req/s, p95 15 ms | 1.8 / 2.3 / 2.8 ms; 1,888 req/s, p95 13 ms |
| balance, latest | 2.8 / 3.3 / 3.6 ms; 1,512 req/s, p95 17 ms | 2.6 / 3.2 / 4.0 ms; 1,287 req/s, p95 19 ms |
| balance, past round | 2.7 / 3.3 / 3.8 ms; 1,455 req/s, p95 17 ms | 2.2 / 2.9 / 3.5 ms; 1,407 req/s, p95 17 ms |
| history, busiest account | 8.7 / 11.1 / 11.8 ms; 607 req/s, p95 55 ms | 6.9 / 10.0 / 10.5 ms; 496 req/s, p95 57 ms |
| history, typical account | 1.7 / 3.5 / 5.2 ms; 1,447 req/s, p95 22 ms | 1.9 / 3.2 / 3.6 ms; 1,575 req/s, p95 15 ms |
| holders, native, latest | 3.4 / 6.0 / 8.1 ms; 687 req/s, p95 40 ms | 2.5 / 3.6 / 5.1 ms; 1,065 req/s, p95 22 ms |
| holders, native, past round | 12.4 / 14.9 / 17.9 ms; 118 req/s, p95 170 ms | 8.1 / 8.9 / 9.0 ms; 289 req/s, p95 82 ms |
| holders, busiest ASA, latest | 1.7 / 1.9 / 2.1 ms; 2,228 req/s, p95 12 ms | 1.3 / 1.4 / 1.5 ms; 2,864 req/s, p95 8 ms |
| holders, busiest ARC-200, latest | 2.1 / 2.8 / 3.2 ms; 1,520 req/s, p95 17 ms | 1.6 / 2.0 / 2.3 ms; 1,998 req/s, p95 11 ms |
| token info | 0.6 / 0.7 / 0.8 ms; 7,345 req/s, p95 4 ms | 0.5 / 0.5 / 0.6 ms; 5,953 req/s, p95 5 ms |

