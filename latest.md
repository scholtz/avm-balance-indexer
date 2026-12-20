# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-20 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 68,043,680 to 68,053,679) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 152 rounds/s | 273 rounds/s |
| Effects written | 504,553 (7,689/s) | 504,553 (13,776/s) |
| Time for the range | 65.6 s | 36.6 s |
| Stored size | 96.0 MiB | 359.8 MiB |
| Per round | 9.83 KiB | 36.84 KiB |
| Per effect | 193 bytes | 723 bytes |
| If all 66 M MainNet rounds were like these | 0.6 TiB | 2.3 TiB |

Block download is the same for both and not part of the table: 301 rounds/s from the public archival nodes (128,086 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 46.8 MiB, effects_by_token_bucket 34.3 MiB, effect_buckets_by_account_token 5.6 MiB, holdings_by_token 2.8 MiB, accounts_touched_by_token 2.8 MiB
- PostgreSQL 17.12: effects_by_account_token 182.7 MiB, effects_by_token_bucket 136.1 MiB, holdings_by_token 12.5 MiB, accounts_touched_by_token 12.4 MiB, holdings_by_account 11.3 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 12,315 ASAs. 4,841 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 347,516 | 5,809 | 17,729 |
| asa:849191641 |  | 42,164 | 2,357 | 7,365 |
| asa:31566704 |  | 41,994 | 542 | 8,270 |
| asa:3145863799 |  | 11,266 | 4,543 | 4,568 |
| asa:3737581431 |  | 4,800 | 24 | 24 |
| asa:1284444444 |  | 4,370 | 14 | 26 |
| asa:2726252423 |  | 1,983 | 30 | 54 |
| asa:971384592 |  | 1,888 | 26 | 42 |
| asa:2543151056 |  | 1,752 | 446 | 447 |
| asa:3203964481 |  | 1,478 | 14 | 57 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.0 / 1.8 / 3.4 ms; 3,665 req/s, p95 9 ms | 0.6 / 0.8 / 0.9 ms; 4,210 req/s, p95 7 ms |
| account holdings | 1.4 / 2.6 / 4.2 ms; 2,198 req/s, p95 14 ms | 1.4 / 1.7 / 2.4 ms; 2,206 req/s, p95 11 ms |
| balance, latest | 2.5 / 7.1 / 11.3 ms; 1,750 req/s, p95 15 ms | 2.3 / 2.9 / 3.5 ms; 1,468 req/s, p95 17 ms |
| balance, past round | 2.1 / 2.5 / 2.9 ms; 1,809 req/s, p95 14 ms | 1.9 / 2.7 / 3.0 ms; 1,628 req/s, p95 15 ms |
| history, busiest account | 7.1 / 10.8 / 13.3 ms; 590 req/s, p95 65 ms | 4.7 / 7.5 / 9.3 ms; 488 req/s, p95 53 ms |
| history, typical account | 1.3 / 1.5 / 1.8 ms; 3,323 req/s, p95 8 ms | 1.7 / 2.2 / 2.8 ms; 2,169 req/s, p95 11 ms |
| holders, native, latest | 9.6 / 11.8 / 16.1 ms; 400 req/s, p95 55 ms | 2.3 / 3.0 / 3.8 ms; 1,181 req/s, p95 20 ms |
| holders, native, past round | 24.7 / 29.1 / 35.0 ms; 95 req/s, p95 204 ms | 7.3 / 8.0 / 8.8 ms; 315 req/s, p95 76 ms |
| holders, busiest ASA, latest | 9.9 / 10.8 / 12.0 ms; 381 req/s, p95 57 ms | 2.0 / 2.5 / 2.6 ms; 1,202 req/s, p95 20 ms |
| token info | 0.5 / 0.6 / 0.7 ms; 8,341 req/s, p95 3 ms | 0.5 / 0.6 / 0.6 ms; 6,191 req/s, p95 4 ms |

## voi

Measured on 2026-12-20 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,554,806 to 25,654,805) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 1,149 rounds/s | 6,101 rounds/s |
| Effects written | 130,924 (1,504/s) | 130,924 (7,988/s) |
| Time for the range | 87.1 s | 16.4 s |
| Stored size | 5.7 MiB | 68.7 MiB |
| Per round | 0.06 KiB | 0.70 KiB |
| Per effect | 45 bytes | 550 bytes |

Block download is the same for both and not part of the table: 53 rounds/s from the public archival nodes (2,221 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 3.5 MiB, effects_by_token_bucket 2.1 MiB, effect_buckets_by_account_token 0.0 MiB, holdings_by_account 0.0 MiB, holdings_by_token 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 38.8 MiB, effects_by_token_bucket 29.3 MiB, holdings_by_token 0.1 MiB, accounts_touched_by_token 0.1 MiB, holdings_by_account 0.1 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 20 ARC-200 tokens, 4 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 130,100 | 145 | 173 |
| arc200:390001 |  | 196 | 7 | 13 |
| arc200:420069 |  | 128 | 9 | 18 |
| asa:586896 |  | 110 | 1 | 2 |
| arc200:300279 |  | 54 | 11 | 17 |
| arc200:47138068 |  | 48 | 6 | 8 |
| arc200:404004 |  | 38 | 7 | 10 |
| arc200:395614 |  | 36 | 7 | 10 |
| arc200:411311 |  | 34 | 6 | 7 |
| arc200:416000 |  | 34 | 6 | 7 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.9 / 1.1 / 1.6 ms; 4,101 req/s, p95 8 ms | 0.6 / 0.8 / 1.0 ms; 4,366 req/s, p95 7 ms |
| account holdings | 1.3 / 1.6 / 3.1 ms; 2,217 req/s, p95 13 ms | 1.3 / 1.6 / 2.0 ms; 2,182 req/s, p95 11 ms |
| balance, latest | 2.2 / 2.6 / 3.1 ms; 1,827 req/s, p95 14 ms | 2.1 / 2.6 / 3.1 ms; 1,484 req/s, p95 17 ms |
| balance, past round | 2.2 / 2.7 / 3.1 ms; 1,884 req/s, p95 13 ms | 1.8 / 2.2 / 2.8 ms; 1,622 req/s, p95 14 ms |
| history, busiest account | 6.9 / 9.3 / 10.9 ms; 545 req/s, p95 62 ms | 5.6 / 7.5 / 8.5 ms; 843 req/s, p95 32 ms |
| history, typical account | 1.6 / 2.7 / 3.1 ms; 1,610 req/s, p95 19 ms | 1.7 / 2.8 / 3.2 ms; 1,425 req/s, p95 17 ms |
| holders, native, latest | 3.0 / 4.2 / 5.2 ms; 800 req/s, p95 32 ms | 2.3 / 3.3 / 3.8 ms; 1,273 req/s, p95 18 ms |
| holders, native, past round | 10.7 / 14.0 / 16.9 ms; 148 req/s, p95 134 ms | 7.2 / 7.7 / 8.0 ms; 324 req/s, p95 73 ms |
| holders, busiest ASA, latest | 1.4 / 1.7 / 2.0 ms; 2,563 req/s, p95 10 ms | 1.1 / 1.2 / 1.3 ms; 2,985 req/s, p95 7 ms |
| holders, busiest ARC-200, latest | 1.5 / 1.9 / 2.9 ms; 2,108 req/s, p95 12 ms | 1.2 / 1.4 / 1.7 ms; 2,628 req/s, p95 8 ms |
| token info | 0.5 / 0.6 / 0.6 ms; 7,728 req/s, p95 4 ms | 0.4 / 0.5 / 0.6 ms; 6,919 req/s, p95 4 ms |

