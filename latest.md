# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-13 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 67,837,886 to 67,847,885) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 87 rounds/s | 371 rounds/s |
| Effects written | 802,581 (6,986/s) | 802,581 (29,739/s) |
| Time for the range | 114.9 s | 27.0 s |
| Stored size | 138.2 MiB | 542.6 MiB |
| Per round | 14.16 KiB | 55.56 KiB |
| Per effect | 176 bytes | 692 bytes |
| If all 66 M MainNet rounds were like these | 0.9 TiB | 3.4 TiB |

Block download is the same for both and not part of the table: 290 rounds/s from the public archival nodes (207,189 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 68.9 MiB, effects_by_token_bucket 53.6 MiB, effect_buckets_by_account_token 6.1 MiB, holdings_by_token 3.0 MiB, accounts_touched_by_token 2.9 MiB
- PostgreSQL 17.12: effects_by_account_token 286.8 MiB, effects_by_token_bucket 215.9 MiB, holdings_by_token 12.6 MiB, accounts_touched_by_token 12.5 MiB, holdings_by_account 11.5 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 7,972 ASAs. 5,628 of those ASAs were created inside the range, 1 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 541,976 | 7,189 | 20,021 |
| asa:849191641 |  | 77,579 | 4,275 | 12,089 |
| asa:127746157 |  | 35,159 | 0 | 1 |
| asa:31566704 |  | 33,787 | 483 | 6,065 |
| asa:3145862805 |  | 27,551 | 3,760 | 3,761 |
| asa:127745593 |  | 20,929 | 0 | 1 |
| asa:127746786 |  | 10,026 | 0 | 1 |
| asa:1284444444 |  | 6,358 | 7 | 21 |
| asa:3737581431 |  | 4,800 | 23 | 24 |
| asa:2726252423 |  | 2,262 | 25 | 55 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.4 / 2.8 / 3.5 ms; 2,619 req/s, p95 12 ms | 0.7 / 0.8 / 1.1 ms; 4,647 req/s, p95 7 ms |
| account holdings | 1.9 / 4.2 / 6.0 ms; 1,848 req/s, p95 14 ms | 1.4 / 1.6 / 2.4 ms; 2,270 req/s, p95 12 ms |
| balance, latest | 3.0 / 3.8 / 4.7 ms; 1,281 req/s, p95 20 ms | 2.0 / 2.4 / 2.7 ms; 1,730 req/s, p95 14 ms |
| balance, past round | 2.7 / 3.2 / 3.6 ms; 1,351 req/s, p95 18 ms | 1.8 / 2.2 / 2.6 ms; 1,767 req/s, p95 14 ms |
| history, busiest account | 8.4 / 12.6 / 16.0 ms; 662 req/s, p95 44 ms | 5.9 / 7.2 / 7.7 ms; 667 req/s, p95 49 ms |
| history, typical account | 1.7 / 1.9 / 2.2 ms; 2,557 req/s, p95 10 ms | 1.5 / 1.7 / 2.0 ms; 2,384 req/s, p95 10 ms |
| holders, native, latest | 12.3 / 16.9 / 21.6 ms; 322 req/s, p95 64 ms | 2.2 / 3.1 / 4.6 ms; 1,254 req/s, p95 19 ms |
| holders, native, past round | 37.4 / 46.0 / 53.5 ms; 60 req/s, p95 317 ms | 6.1 / 6.8 / 7.3 ms; 411 req/s, p95 59 ms |
| holders, busiest ASA, latest | 13.0 / 14.5 / 16.2 ms; 274 req/s, p95 86 ms | 1.9 / 2.4 / 2.5 ms; 1,404 req/s, p95 16 ms |
| token info | 0.8 / 1.4 / 2.7 ms; 4,953 req/s, p95 6 ms | 0.5 / 0.6 / 0.7 ms; 7,771 req/s, p95 4 ms |

## voi

Measured on 2026-12-13 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,344,181 to 25,444,180) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 836 rounds/s | 8,072 rounds/s |
| Effects written | 126,715 (1,059/s) | 126,715 (10,229/s) |
| Time for the range | 119.6 s | 12.4 s |
| Stored size | 5.2 MiB | 66.2 MiB |
| Per round | 0.05 KiB | 0.68 KiB |
| Per effect | 43 bytes | 548 bytes |

Block download is the same for both and not part of the table: 63 rounds/s from the public archival nodes (1,455 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 3.2 MiB, effects_by_token_bucket 1.9 MiB, effect_buckets_by_account_token 0.0 MiB, holdings_by_account 0.0 MiB, holdings_by_token 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 37.3 MiB, effects_by_token_bucket 28.2 MiB, holdings_by_token 0.2 MiB, accounts_touched_by_token 0.2 MiB, holdings_by_account 0.2 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 9 ARC-200 tokens, 2 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 126,202 | 128 | 144 |
| asa:586896 |  | 288 | 1 | 2 |
| arc200:300279 |  | 44 | 10 | 11 |
| arc200:404004 |  | 42 | 11 | 13 |
| arc200:411311 |  | 38 | 9 | 10 |
| arc200:416000 |  | 38 | 9 | 10 |
| arc200:420019 |  | 38 | 9 | 10 |
| arc200:390001 |  | 12 | 1 | 4 |
| arc200:420069 |  | 4 | 1 | 2 |
| arc200:799115 |  | 4 | 1 | 2 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.0 / 1.2 / 1.4 ms; 3,131 req/s, p95 11 ms | 0.6 / 0.8 / 1.0 ms; 4,614 req/s, p95 6 ms |
| account holdings | 1.7 / 2.0 / 2.9 ms; 1,648 req/s, p95 18 ms | 1.2 / 1.5 / 2.1 ms; 2,305 req/s, p95 11 ms |
| balance, latest | 2.9 / 3.3 / 4.0 ms; 1,342 req/s, p95 19 ms | 1.7 / 2.2 / 2.8 ms; 1,845 req/s, p95 13 ms |
| balance, past round | 2.9 / 4.0 / 4.8 ms; 1,404 req/s, p95 17 ms | 1.6 / 2.0 / 2.4 ms; 1,820 req/s, p95 13 ms |
| history, busiest account | 8.6 / 14.0 / 17.6 ms; 624 req/s, p95 49 ms | 5.5 / 6.8 / 7.6 ms; 815 req/s, p95 37 ms |
| history, typical account | 1.9 / 3.5 / 4.4 ms; 1,474 req/s, p95 19 ms | 1.4 / 2.5 / 3.0 ms; 1,733 req/s, p95 15 ms |
| holders, native, latest | 3.6 / 5.2 / 9.2 ms; 660 req/s, p95 42 ms | 1.9 / 2.7 / 3.9 ms; 1,253 req/s, p95 20 ms |
| holders, native, past round | 14.2 / 17.9 / 20.9 ms; 113 req/s, p95 173 ms | 5.3 / 5.8 / 6.2 ms; 488 req/s, p95 50 ms |
| holders, busiest ASA, latest | 2.0 / 2.4 / 2.7 ms; 1,806 req/s, p95 14 ms | 1.0 / 1.1 / 1.2 ms; 3,873 req/s, p95 6 ms |
| holders, busiest ARC-200, latest | 2.5 / 3.6 / 5.9 ms; 1,441 req/s, p95 18 ms | 1.1 / 1.2 / 1.5 ms; 3,183 req/s, p95 7 ms |
| token info | 0.7 / 0.8 / 0.9 ms; 5,669 req/s, p95 6 ms | 0.4 / 0.5 / 0.5 ms; 7,613 req/s, p95 4 ms |

