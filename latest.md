# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-27 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 68,259,212 to 68,269,211) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 138 rounds/s | 179 rounds/s |
| Effects written | 613,642 (8,447/s) | 613,642 (11,012/s) |
| Time for the range | 72.6 s | 55.7 s |
| Stored size | 104.6 MiB | 414.9 MiB |
| Per round | 10.71 KiB | 42.49 KiB |
| Per effect | 174 bytes | 690 bytes |
| If all 66 M MainNet rounds were like these | 0.7 TiB | 2.6 TiB |

Block download is the same for both and not part of the table: 320 rounds/s from the public archival nodes (171,537 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 52.0 MiB, effects_by_token_bucket 41.6 MiB, effect_buckets_by_account_token 4.2 MiB, holdings_by_token 2.1 MiB, accounts_touched_by_token 2.0 MiB
- PostgreSQL 17.12: effects_by_account_token 220.5 MiB, effects_by_token_bucket 164.9 MiB, holdings_by_token 9.2 MiB, accounts_touched_by_token 9.1 MiB, holdings_by_account 8.4 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 3 ARC-200 tokens, 6,344 ASAs. 3,837 of those ASAs were created inside the range, 3 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 426,538 | 4,624 | 14,861 |
| asa:849191641 |  | 46,533 | 2,932 | 8,386 |
| asa:31566704 |  | 30,764 | 409 | 5,520 |
| asa:127746157 |  | 30,013 | 0 | 1 |
| asa:127745593 |  | 23,986 | 0 | 1 |
| asa:127746786 |  | 11,094 | 0 | 1 |
| asa:1284444444 |  | 5,210 | 14 | 26 |
| asa:3737581431 |  | 4,800 | 24 | 24 |
| asa:2726252423 |  | 2,151 | 36 | 58 |
| asa:2543151056 |  | 1,809 | 460 | 464 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.2 / 2.6 / 5.1 ms; 2,922 req/s, p95 11 ms | 0.6 / 1.0 / 2.0 ms; 4,051 req/s, p95 7 ms |
| account holdings | 2.2 / 4.0 / 5.0 ms; 1,495 req/s, p95 19 ms | 1.5 / 1.9 / 3.0 ms; 2,121 req/s, p95 12 ms |
| balance, latest | 3.0 / 4.4 / 5.6 ms; 1,426 req/s, p95 18 ms | 2.1 / 2.7 / 3.6 ms; 1,515 req/s, p95 16 ms |
| balance, past round | 2.6 / 3.1 / 3.9 ms; 1,597 req/s, p95 16 ms | 1.7 / 2.3 / 2.5 ms; 1,654 req/s, p95 15 ms |
| history, busiest account | 7.6 / 11.2 / 14.4 ms; 616 req/s, p95 57 ms | 5.3 / 7.3 / 8.1 ms; 692 req/s, p95 48 ms |
| history, typical account | 1.5 / 1.7 / 2.2 ms; 3,168 req/s, p95 9 ms | 1.5 / 1.9 / 2.3 ms; 1,970 req/s, p95 13 ms |
| holders, native, latest | 10.1 / 14.2 / 17.4 ms; 384 req/s, p95 53 ms | 2.4 / 3.6 / 6.0 ms; 1,206 req/s, p95 19 ms |
| holders, native, past round | 23.7 / 28.2 / 32.7 ms; 91 req/s, p95 218 ms | 7.1 / 8.7 / 12.0 ms; 327 req/s, p95 72 ms |
| holders, busiest ASA, latest | 9.9 / 12.9 / 16.0 ms; 376 req/s, p95 55 ms | 1.9 / 2.4 / 2.6 ms; 1,230 req/s, p95 19 ms |
| holders, busiest ARC-200, latest | 1.8 / 2.4 / 2.7 ms; 2,240 req/s, p95 11 ms | 1.1 / 1.3 / 1.4 ms; 2,892 req/s, p95 7 ms |
| token info | 0.6 / 0.8 / 0.9 ms; 8,157 req/s, p95 4 ms | 0.5 / 0.5 / 0.6 ms; 6,306 req/s, p95 4 ms |

## voi

Measured on 2026-12-27 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,776,067 to 25,876,066) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 1,113 rounds/s | 3,777 rounds/s |
| Effects written | 146,428 (1,629/s) | 146,428 (5,531/s) |
| Time for the range | 89.9 s | 26.5 s |
| Stored size | 7.9 MiB | 80.2 MiB |
| Per round | 0.08 KiB | 0.82 KiB |
| Per effect | 57 bytes | 573 bytes |

Block download is the same for both and not part of the table: 58 rounds/s from the public archival nodes (6,762 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 4.7 MiB, effects_by_token_bucket 3.0 MiB, effect_buckets_by_account_token 0.1 MiB, holdings_by_token 0.0 MiB, holdings_by_account 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 45.9 MiB, effects_by_token_bucket 33.4 MiB, holdings_by_token 0.2 MiB, accounts_touched_by_token 0.2 MiB, holdings_by_account 0.2 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 29 ARC-200 tokens, 10 ASAs. 1 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 139,434 | 144 | 175 |
| arc200:390001 |  | 2,340 | 24 | 27 |
| arc200:410111 |  | 1,058 | 3 | 24 |
| arc200:420069 |  | 592 | 22 | 24 |
| asa:586896 |  | 430 | 1 | 2 |
| arc200:40153155 |  | 308 | 10 | 17 |
| arc200:47138068 |  | 265 | 12 | 14 |
| arc200:410811 |  | 212 | 3 | 13 |
| arc200:410419 |  | 178 | 8 | 11 |
| arc200:420024 |  | 168 | 3 | 10 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.0 / 1.2 / 1.5 ms; 3,792 req/s, p95 9 ms | 0.6 / 0.8 / 0.9 ms; 4,200 req/s, p95 7 ms |
| account holdings | 1.7 / 2.1 / 3.0 ms; 2,054 req/s, p95 14 ms | 1.4 / 1.6 / 2.6 ms; 2,079 req/s, p95 12 ms |
| balance, latest | 2.9 / 3.4 / 5.6 ms; 1,625 req/s, p95 16 ms | 2.1 / 2.7 / 3.0 ms; 1,470 req/s, p95 16 ms |
| balance, past round | 2.9 / 3.6 / 4.4 ms; 1,473 req/s, p95 18 ms | 1.8 / 2.3 / 2.7 ms; 1,579 req/s, p95 15 ms |
| history, busiest account | 7.8 / 10.3 / 11.7 ms; 617 req/s, p95 55 ms | 6.3 / 8.7 / 9.6 ms; 714 req/s, p95 46 ms |
| history, typical account | 1.8 / 3.3 / 3.9 ms; 1,630 req/s, p95 17 ms | 1.8 / 3.0 / 3.5 ms; 1,302 req/s, p95 19 ms |
| holders, native, latest | 3.2 / 4.7 / 9.4 ms; 744 req/s, p95 37 ms | 2.4 / 3.5 / 5.1 ms; 1,223 req/s, p95 19 ms |
| holders, native, past round | 12.3 / 17.1 / 21.7 ms; 127 req/s, p95 155 ms | 7.5 / 8.4 / 9.0 ms; 304 req/s, p95 79 ms |
| holders, busiest ASA, latest | 1.7 / 2.5 / 3.3 ms; 2,374 req/s, p95 11 ms | 1.2 / 1.3 / 1.4 ms; 2,900 req/s, p95 8 ms |
| holders, busiest ARC-200, latest | 2.1 / 2.9 / 3.2 ms; 1,467 req/s, p95 18 ms | 1.5 / 2.0 / 2.1 ms; 2,008 req/s, p95 11 ms |
| token info | 0.6 / 0.7 / 0.7 ms; 7,423 req/s, p95 4 ms | 0.5 / 0.6 / 0.6 ms; 6,451 req/s, p95 4 ms |

