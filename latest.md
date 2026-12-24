# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-24 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 68,166,552 to 68,176,551) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 192 rounds/s | 336 rounds/s |
| Effects written | 644,392 (12,347/s) | 644,392 (21,682/s) |
| Time for the range | 52.2 s | 29.7 s |
| Stored size | 113.9 MiB | 439.5 MiB |
| Per round | 11.66 KiB | 45.01 KiB |
| Per effect | 180 bytes | 695 bytes |
| If all 66 M MainNet rounds were like these | 0.7 TiB | 2.8 TiB |

Block download is the same for both and not part of the table: 299 rounds/s from the public archival nodes (185,936 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 56.2 MiB, effects_by_token_bucket 44.6 MiB, effect_buckets_by_account_token 5.1 MiB, holdings_by_token 2.5 MiB, accounts_touched_by_token 2.4 MiB
- PostgreSQL 17.12: effects_by_account_token 231.4 MiB, effects_by_token_bucket 173.6 MiB, holdings_by_token 10.9 MiB, accounts_touched_by_token 10.8 MiB, holdings_by_account 9.8 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 8,304 ASAs. 2,933 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 436,276 | 5,094 | 16,514 |
| asa:849191641 |  | 49,771 | 3,123 | 8,774 |
| asa:127746157 |  | 28,532 | 0 | 1 |
| asa:31566704 |  | 27,498 | 425 | 5,585 |
| asa:127745593 |  | 26,380 | 0 | 1 |
| asa:3145863799 |  | 10,975 | 4,233 | 4,261 |
| asa:127746786 |  | 10,433 | 0 | 1 |
| asa:3737581431 |  | 4,800 | 24 | 24 |
| asa:1284444444 |  | 4,495 | 31 | 51 |
| asa:2726252423 |  | 2,446 | 35 | 65 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.8 / 1.9 / 3.2 ms; 5,692 req/s, p95 6 ms | 0.5 / 0.7 / 1.0 ms; 5,206 req/s, p95 5 ms |
| account holdings | 1.2 / 2.0 / 4.3 ms; 2,999 req/s, p95 10 ms | 1.3 / 1.7 / 2.7 ms; 2,316 req/s, p95 11 ms |
| balance, latest | 2.0 / 3.2 / 4.8 ms; 2,001 req/s, p95 13 ms | 2.0 / 2.6 / 3.0 ms; 1,686 req/s, p95 15 ms |
| balance, past round | 1.8 / 2.6 / 3.2 ms; 2,227 req/s, p95 12 ms | 1.7 / 2.5 / 3.8 ms; 1,810 req/s, p95 13 ms |
| history, busiest account | 5.1 / 6.9 / 8.2 ms; 820 req/s, p95 39 ms | 5.2 / 6.8 / 7.4 ms; 951 req/s, p95 27 ms |
| history, typical account | 1.2 / 1.7 / 3.1 ms; 3,406 req/s, p95 8 ms | 1.5 / 1.9 / 2.2 ms; 2,395 req/s, p95 10 ms |
| holders, native, latest | 6.5 / 9.5 / 12.8 ms; 560 req/s, p95 38 ms | 2.2 / 3.0 / 3.8 ms; 1,420 req/s, p95 17 ms |
| holders, native, past round | 13.6 / 17.9 / 20.6 ms; 149 req/s, p95 135 ms | 6.8 / 7.6 / 8.4 ms; 360 req/s, p95 68 ms |
| holders, busiest ASA, latest | 6.4 / 7.6 / 9.1 ms; 538 req/s, p95 43 ms | 1.7 / 2.2 / 2.3 ms; 1,443 req/s, p95 17 ms |
| token info | 0.5 / 0.7 / 0.8 ms; 9,523 req/s, p95 3 ms | 0.4 / 0.5 / 0.6 ms; 8,800 req/s, p95 3 ms |

## voi

Measured on 2026-12-24 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,681,957 to 25,781,956) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 1,439 rounds/s | 7,396 rounds/s |
| Effects written | 135,630 (1,952/s) | 135,630 (10,031/s) |
| Time for the range | 69.5 s | 13.5 s |
| Stored size | 6.4 MiB | 73.4 MiB |
| Per round | 0.07 KiB | 0.75 KiB |
| Per effect | 49 bytes | 567 bytes |

Block download is the same for both and not part of the table: 59 rounds/s from the public archival nodes (3,843 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 3.8 MiB, effects_by_token_bucket 2.4 MiB, effect_buckets_by_account_token 0.0 MiB, holdings_by_account 0.0 MiB, holdings_by_token 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 42.2 MiB, effects_by_token_bucket 30.6 MiB, holdings_by_token 0.1 MiB, accounts_touched_by_token 0.1 MiB, holdings_by_account 0.1 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 21 ARC-200 tokens, 2 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 134,454 | 139 | 158 |
| arc200:390001 |  | 240 | 8 | 14 |
| asa:586896 |  | 210 | 1 | 2 |
| arc200:798968 |  | 140 | 3 | 16 |
| arc200:40153155 |  | 112 | 2 | 8 |
| arc200:300279 |  | 70 | 15 | 20 |
| arc200:420024 |  | 70 | 3 | 9 |
| asa:40152679 |  | 52 | 1 | 2 |
| arc200:404004 |  | 48 | 9 | 10 |
| arc200:411311 |  | 44 | 9 | 10 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.7 / 1.0 / 2.8 ms; 5,032 req/s, p95 7 ms | 0.5 / 0.7 / 0.8 ms; 5,684 req/s, p95 6 ms |
| account holdings | 1.1 / 1.4 / 2.4 ms; 2,858 req/s, p95 12 ms | 1.2 / 1.6 / 2.5 ms; 2,740 req/s, p95 9 ms |
| balance, latest | 1.9 / 2.5 / 3.2 ms; 2,361 req/s, p95 10 ms | 1.8 / 2.4 / 2.8 ms; 1,840 req/s, p95 13 ms |
| balance, past round | 1.8 / 2.3 / 3.1 ms; 2,388 req/s, p95 11 ms | 1.6 / 2.1 / 2.8 ms; 1,860 req/s, p95 13 ms |
| history, busiest account | 5.8 / 7.7 / 10.2 ms; 479 req/s, p95 65 ms | 5.2 / 7.1 / 7.7 ms; 769 req/s, p95 37 ms |
| history, typical account | 1.7 / 4.1 / 4.9 ms; 2,020 req/s, p95 16 ms | 1.6 / 2.6 / 3.1 ms; 1,567 req/s, p95 16 ms |
| holders, native, latest | 2.4 / 3.7 / 7.5 ms; 1,005 req/s, p95 27 ms | 2.1 / 2.8 / 4.2 ms; 1,510 req/s, p95 17 ms |
| holders, native, past round | 7.7 / 10.8 / 13.3 ms; 190 req/s, p95 109 ms | 6.3 / 7.3 / 8.8 ms; 351 req/s, p95 67 ms |
| holders, busiest ASA, latest | 1.1 / 1.2 / 1.3 ms; 3,310 req/s, p95 9 ms | 1.0 / 1.1 / 1.2 ms; 3,825 req/s, p95 6 ms |
| holders, busiest ARC-200, latest | 1.2 / 1.6 / 2.2 ms; 2,777 req/s, p95 10 ms | 1.1 / 1.4 / 1.7 ms; 3,238 req/s, p95 7 ms |
| token info | 0.4 / 0.5 / 0.6 ms; 11,967 req/s, p95 2 ms | 0.4 / 0.5 / 0.5 ms; 9,206 req/s, p95 3 ms |

