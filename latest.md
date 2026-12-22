# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-22 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 68,105,037 to 68,115,036) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 109 rounds/s | 281 rounds/s |
| Effects written | 637,474 (6,917/s) | 637,474 (17,928/s) |
| Time for the range | 92.2 s | 35.6 s |
| Stored size | 109.4 MiB | 428.6 MiB |
| Per round | 11.20 KiB | 43.89 KiB |
| Per effect | 175 bytes | 686 bytes |
| If all 66 M MainNet rounds were like these | 0.7 TiB | 2.7 TiB |

Block download is the same for both and not part of the table: 269 rounds/s from the public archival nodes (185,957 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 55.0 MiB, effects_by_token_bucket 44.0 MiB, effect_buckets_by_account_token 4.2 MiB, holdings_by_account 2.1 MiB, holdings_by_token 2.0 MiB
- PostgreSQL 17.12: effects_by_account_token 228.8 MiB, effects_by_token_bucket 171.7 MiB, accounts_touched_by_token 9.2 MiB, holdings_by_token 9.2 MiB, holdings_by_account 8.4 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 3,539 ASAs. 496 of those ASAs were created inside the range, 3 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 429,896 | 4,385 | 14,597 |
| asa:849191641 |  | 50,132 | 3,141 | 8,825 |
| asa:127746157 |  | 35,381 | 0 | 1 |
| asa:31566704 |  | 26,330 | 403 | 3,518 |
| asa:127745593 |  | 19,692 | 0 | 1 |
| asa:127746786 |  | 12,400 | 0 | 1 |
| asa:3145863799 |  | 11,954 | 4,184 | 4,216 |
| asa:3737581431 |  | 4,800 | 24 | 24 |
| asa:1284444444 |  | 4,436 | 34 | 49 |
| asa:1185173782 |  | 3,967 | 65 | 83 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.6 / 4.2 / 5.6 ms; 2,775 req/s, p95 11 ms | 0.9 / 1.0 / 1.2 ms; 3,648 req/s, p95 8 ms |
| account holdings | 2.0 / 3.3 / 3.9 ms; 1,472 req/s, p95 19 ms | 1.8 / 2.3 / 3.3 ms; 1,672 req/s, p95 16 ms |
| balance, latest | 3.0 / 4.5 / 5.8 ms; 1,289 req/s, p95 19 ms | 2.7 / 3.7 / 4.0 ms; 1,250 req/s, p95 19 ms |
| balance, past round | 2.7 / 3.3 / 4.3 ms; 1,096 req/s, p95 25 ms | 2.2 / 2.9 / 3.6 ms; 1,283 req/s, p95 19 ms |
| history, busiest account | 7.7 / 11.9 / 16.0 ms; 648 req/s, p95 45 ms | 6.5 / 8.8 / 9.7 ms; 523 req/s, p95 59 ms |
| history, typical account | 1.7 / 1.9 / 2.6 ms; 2,488 req/s, p95 10 ms | 1.7 / 2.2 / 2.5 ms; 2,079 req/s, p95 11 ms |
| holders, native, latest | 15.1 / 17.1 / 19.6 ms; 266 req/s, p95 78 ms | 2.7 / 3.7 / 4.8 ms; 1,038 req/s, p95 22 ms |
| holders, native, past round | 22.4 / 28.1 / 30.5 ms; 79 req/s, p95 251 ms | 7.6 / 8.4 / 9.2 ms; 308 req/s, p95 81 ms |
| holders, busiest ASA, latest | 12.9 / 14.0 / 16.9 ms; 264 req/s, p95 90 ms | 2.3 / 2.8 / 2.9 ms; 1,070 req/s, p95 21 ms |
| token info | 0.7 / 0.9 / 0.9 ms; 6,080 req/s, p95 5 ms | 0.6 / 0.7 / 1.0 ms; 5,519 req/s, p95 5 ms |

## voi

Measured on 2026-12-22 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,618,860 to 25,718,859) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 834 rounds/s | 4,940 rounds/s |
| Effects written | 135,482 (1,129/s) | 135,482 (6,693/s) |
| Time for the range | 120.0 s | 20.2 s |
| Stored size | 6.4 MiB | 73.9 MiB |
| Per round | 0.07 KiB | 0.76 KiB |
| Per effect | 50 bytes | 571 bytes |

Block download is the same for both and not part of the table: 56 rounds/s from the public archival nodes (3,913 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 3.9 MiB, effects_by_token_bucket 2.4 MiB, effect_buckets_by_account_token 0.0 MiB, holdings_by_account 0.0 MiB, holdings_by_token 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 42.8 MiB, effects_by_token_bucket 30.5 MiB, holdings_by_token 0.1 MiB, accounts_touched_by_token 0.1 MiB, holdings_by_account 0.1 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 23 ARC-200 tokens, 2 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 134,274 | 152 | 185 |
| arc200:390001 |  | 236 | 7 | 15 |
| asa:586896 |  | 200 | 1 | 2 |
| arc200:51438816 |  | 146 | 8 | 8 |
| arc200:420069 |  | 132 | 8 | 17 |
| arc200:798968 |  | 92 | 3 | 10 |
| arc200:300279 |  | 54 | 10 | 16 |
| arc200:47138068 |  | 48 | 6 | 8 |
| arc200:404004 |  | 38 | 6 | 9 |
| arc200:395614 |  | 36 | 7 | 10 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.0 / 1.3 / 1.7 ms; 3,119 req/s, p95 10 ms | 0.8 / 1.0 / 1.8 ms; 4,005 req/s, p95 7 ms |
| account holdings | 1.7 / 2.2 / 3.0 ms; 1,755 req/s, p95 16 ms | 1.8 / 2.4 / 3.1 ms; 1,798 req/s, p95 13 ms |
| balance, latest | 2.9 / 3.3 / 3.9 ms; 1,426 req/s, p95 17 ms | 2.6 / 3.2 / 3.8 ms; 1,303 req/s, p95 18 ms |
| balance, past round | 2.8 / 3.3 / 3.7 ms; 1,451 req/s, p95 16 ms | 2.2 / 2.8 / 3.1 ms; 1,516 req/s, p95 15 ms |
| history, busiest account | 8.1 / 10.4 / 13.1 ms; 435 req/s, p95 84 ms | 4.8 / 6.4 / 7.5 ms; 768 req/s, p95 32 ms |
| history, typical account | 2.0 / 3.6 / 4.6 ms; 1,432 req/s, p95 20 ms | 2.2 / 3.9 / 5.1 ms; 1,227 req/s, p95 21 ms |
| holders, native, latest | 3.6 / 5.8 / 9.5 ms; 644 req/s, p95 41 ms | 2.7 / 3.7 / 4.1 ms; 1,027 req/s, p95 23 ms |
| holders, native, past round | 14.5 / 18.2 / 21.2 ms; 98 req/s, p95 201 ms | 8.0 / 8.8 / 10.3 ms; 298 req/s, p95 77 ms |
| holders, busiest ASA, latest | 2.0 / 2.3 / 3.1 ms; 1,911 req/s, p95 13 ms | 1.3 / 1.4 / 1.7 ms; 2,800 req/s, p95 8 ms |
| holders, busiest ARC-200, latest | 2.2 / 2.6 / 3.4 ms; 1,529 req/s, p95 16 ms | 1.5 / 1.7 / 2.1 ms; 2,315 req/s, p95 10 ms |
| token info | 0.7 / 0.8 / 0.9 ms; 5,172 req/s, p95 6 ms | 0.5 / 0.6 / 0.6 ms; 5,412 req/s, p95 5 ms |

