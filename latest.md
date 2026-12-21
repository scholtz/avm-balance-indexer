# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-21 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 68,075,449 to 68,085,448) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 139 rounds/s | 265 rounds/s |
| Effects written | 526,010 (7,331/s) | 526,010 (13,949/s) |
| Time for the range | 71.8 s | 37.7 s |
| Stored size | 97.1 MiB | 366.2 MiB |
| Per round | 9.95 KiB | 37.50 KiB |
| Per effect | 187 bytes | 707 bytes |
| If all 66 M MainNet rounds were like these | 0.6 TiB | 2.3 TiB |

Block download is the same for both and not part of the table: 304 rounds/s from the public archival nodes (135,877 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 48.5 MiB, effects_by_token_bucket 35.8 MiB, effect_buckets_by_account_token 4.9 MiB, holdings_by_token 2.4 MiB, accounts_touched_by_token 2.4 MiB
- PostgreSQL 17.12: effects_by_account_token 190.3 MiB, effects_by_token_bucket 142.1 MiB, holdings_by_token 10.6 MiB, accounts_touched_by_token 10.5 MiB, holdings_by_account 9.5 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 7,819 ASAs. 4,128 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 353,450 | 5,899 | 15,940 |
| asa:849191641 |  | 46,294 | 2,849 | 8,042 |
| asa:31566704 |  | 41,469 | 376 | 5,766 |
| asa:3145863799 |  | 9,850 | 3,695 | 3,718 |
| asa:3737581431 |  | 4,800 | 24 | 24 |
| asa:1284444444 |  | 4,425 | 19 | 36 |
| asa:3178895177 |  | 3,964 | 241 | 263 |
| asa:2726252423 |  | 2,877 | 32 | 74 |
| asa:127746157 |  | 2,838 | 0 | 1 |
| asa:3203964481 |  | 2,825 | 13 | 78 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.2 / 2.4 / 3.9 ms; 3,347 req/s, p95 9 ms | 0.8 / 0.9 / 1.1 ms; 3,076 req/s, p95 10 ms |
| account holdings | 2.1 / 4.0 / 5.7 ms; 1,971 req/s, p95 15 ms | 1.8 / 2.2 / 2.6 ms; 1,550 req/s, p95 16 ms |
| balance, latest | 3.1 / 5.0 / 6.0 ms; 1,428 req/s, p95 18 ms | 2.9 / 3.9 / 4.6 ms; 1,046 req/s, p95 23 ms |
| balance, past round | 2.7 / 3.2 / 3.7 ms; 1,549 req/s, p95 15 ms | 2.3 / 3.4 / 4.1 ms; 1,192 req/s, p95 20 ms |
| history, busiest account | 8.6 / 12.5 / 16.2 ms; 517 req/s, p95 66 ms | 6.7 / 9.8 / 10.7 ms; 536 req/s, p95 61 ms |
| history, typical account | 1.5 / 1.8 / 2.3 ms; 2,875 req/s, p95 10 ms | 1.8 / 2.4 / 2.9 ms; 1,680 req/s, p95 14 ms |
| holders, native, latest | 10.7 / 13.0 / 15.9 ms; 366 req/s, p95 55 ms | 2.8 / 4.3 / 7.1 ms; 923 req/s, p95 24 ms |
| holders, native, past round | 22.3 / 27.8 / 32.5 ms; 88 req/s, p95 217 ms | 8.5 / 9.4 / 12.4 ms; 255 req/s, p95 91 ms |
| holders, busiest ASA, latest | 11.8 / 13.2 / 15.0 ms; 342 req/s, p95 58 ms | 2.7 / 3.3 / 3.9 ms; 922 req/s, p95 24 ms |
| token info | 0.6 / 0.8 / 0.9 ms; 7,743 req/s, p95 4 ms | 0.7 / 1.0 / 1.4 ms; 4,743 req/s, p95 6 ms |

## voi

Measured on 2026-12-21 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,587,313 to 25,687,312) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 1,107 rounds/s | 4,323 rounds/s |
| Effects written | 133,352 (1,476/s) | 133,352 (5,765/s) |
| Time for the range | 90.3 s | 23.1 s |
| Stored size | 6.0 MiB | 71.1 MiB |
| Per round | 0.06 KiB | 0.73 KiB |
| Per effect | 47 bytes | 559 bytes |

Block download is the same for both and not part of the table: 42 rounds/s from the public archival nodes (3,048 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 3.7 MiB, effects_by_token_bucket 2.2 MiB, effect_buckets_by_account_token 0.0 MiB, holdings_by_account 0.0 MiB, holdings_by_token 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 40.5 MiB, effects_by_token_bucket 29.9 MiB, holdings_by_token 0.2 MiB, accounts_touched_by_token 0.2 MiB, holdings_by_account 0.2 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 22 ARC-200 tokens, 2 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 132,306 | 145 | 180 |
| asa:586896 |  | 198 | 1 | 2 |
| arc200:390001 |  | 196 | 7 | 13 |
| arc200:51438816 |  | 146 | 8 | 8 |
| arc200:420069 |  | 128 | 9 | 18 |
| arc200:300279 |  | 50 | 10 | 16 |
| arc200:47138068 |  | 48 | 6 | 8 |
| arc200:395614 |  | 36 | 7 | 10 |
| arc200:404004 |  | 34 | 6 | 9 |
| arc200:411311 |  | 30 | 5 | 6 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.1 / 1.3 / 1.4 ms; 4,432 req/s, p95 7 ms | 0.8 / 0.9 / 1.0 ms; 3,194 req/s, p95 9 ms |
| account holdings | 1.8 / 2.5 / 3.2 ms; 1,821 req/s, p95 15 ms | 2.0 / 2.6 / 3.6 ms; 1,550 req/s, p95 16 ms |
| balance, latest | 2.8 / 3.4 / 3.7 ms; 1,550 req/s, p95 16 ms | 3.0 / 4.0 / 4.3 ms; 1,065 req/s, p95 23 ms |
| balance, past round | 2.6 / 3.3 / 3.7 ms; 1,682 req/s, p95 15 ms | 2.7 / 3.5 / 4.3 ms; 1,170 req/s, p95 20 ms |
| history, busiest account | 5.2 / 7.9 / 10.3 ms; 591 req/s, p95 48 ms | 6.7 / 10.0 / 10.8 ms; 612 req/s, p95 51 ms |
| history, typical account | 2.0 / 3.7 / 4.4 ms; 1,460 req/s, p95 20 ms | 2.0 / 3.4 / 3.9 ms; 1,217 req/s, p95 20 ms |
| holders, native, latest | 3.5 / 4.8 / 7.1 ms; 716 req/s, p95 38 ms | 2.9 / 3.8 / 5.4 ms; 767 req/s, p95 32 ms |
| holders, native, past round | 11.5 / 14.1 / 15.8 ms; 119 req/s, p95 170 ms | 10.1 / 11.0 / 12.8 ms; 234 req/s, p95 98 ms |
| holders, busiest ASA, latest | 1.7 / 2.0 / 2.2 ms; 2,374 req/s, p95 10 ms | 1.7 / 1.8 / 1.9 ms; 2,096 req/s, p95 10 ms |
| holders, busiest ARC-200, latest | 2.2 / 2.7 / 3.3 ms; 1,846 req/s, p95 13 ms | 1.8 / 2.2 / 2.5 ms; 1,820 req/s, p95 12 ms |
| token info | 0.6 / 0.7 / 0.8 ms; 6,787 req/s, p95 5 ms | 0.6 / 0.8 / 0.8 ms; 4,779 req/s, p95 6 ms |

