# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-11 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 67,779,453 to 67,789,452) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 71 rounds/s | 209 rounds/s |
| Effects written | 948,156 (6,706/s) | 948,156 (19,798/s) |
| Time for the range | 141.4 s | 47.9 s |
| Stored size | 156.9 MiB | 631.9 MiB |
| Per round | 16.07 KiB | 64.70 KiB |
| Per effect | 171 bytes | 687 bytes |
| If all 66 M MainNet rounds were like these | 1.0 TiB | 4.0 TiB |

Block download is the same for both and not part of the table: 261 rounds/s from the public archival nodes (230,590 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 81.9 MiB, effects_by_token_bucket 60.6 MiB, effect_buckets_by_account_token 5.9 MiB, holdings_by_account 2.9 MiB, holdings_by_token 2.7 MiB
- PostgreSQL 17.12: effects_by_account_token 339.9 MiB, effects_by_token_bucket 254.8 MiB, holdings_by_token 12.6 MiB, accounts_touched_by_token 12.5 MiB, holdings_by_account 11.1 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 2,576 ASAs. 586 of those ASAs were created inside the range, 1 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 619,532 | 6,018 | 17,028 |
| asa:31566704 |  | 76,883 | 515 | 4,012 |
| asa:3145862805 |  | 75,191 | 12,615 | 12,616 |
| asa:849191641 |  | 35,813 | 1,902 | 7,617 |
| asa:127746157 |  | 25,988 | 0 | 1 |
| asa:127745593 |  | 14,211 | 0 | 1 |
| asa:127746786 |  | 7,471 | 0 | 1 |
| asa:1284444444 |  | 5,415 | 23 | 43 |
| asa:971384592 |  | 5,180 | 39 | 57 |
| asa:3203964481 |  | 5,074 | 47 | 87 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.4 / 4.0 / 8.6 ms; 2,630 req/s, p95 11 ms | 0.6 / 0.8 / 1.1 ms; 4,405 req/s, p95 7 ms |
| account holdings | 2.2 / 3.8 / 5.6 ms; 1,507 req/s, p95 18 ms | 1.4 / 1.7 / 2.5 ms; 1,917 req/s, p95 13 ms |
| balance, latest | 3.6 / 6.2 / 8.5 ms; 895 req/s, p95 28 ms | 2.2 / 2.7 / 3.0 ms; 1,401 req/s, p95 17 ms |
| balance, past round | 3.3 / 4.9 / 6.5 ms; 1,273 req/s, p95 20 ms | 1.8 / 2.3 / 2.8 ms; 1,626 req/s, p95 15 ms |
| history, busiest account | 7.9 / 12.5 / 17.1 ms; 592 req/s, p95 49 ms | 5.2 / 7.4 / 8.7 ms; 527 req/s, p95 52 ms |
| history, typical account | 2.0 / 2.9 / 3.7 ms; 2,238 req/s, p95 12 ms | 1.5 / 1.9 / 2.5 ms; 2,261 req/s, p95 11 ms |
| holders, native, latest | 17.0 / 21.8 / 26.5 ms; 243 req/s, p95 82 ms | 2.1 / 3.3 / 4.2 ms; 1,187 req/s, p95 20 ms |
| holders, native, past round | 44.3 / 54.7 / 61.8 ms; 52 req/s, p95 375 ms | 7.7 / 9.7 / 11.5 ms; 315 req/s, p95 76 ms |
| holders, busiest ASA, latest | 43.3 / 49.2 / 51.9 ms; 116 req/s, p95 161 ms | 2.2 / 2.9 / 6.2 ms; 1,164 req/s, p95 20 ms |
| token info | 0.8 / 1.5 / 1.9 ms; 5,377 req/s, p95 6 ms | 0.5 / 0.6 / 1.1 ms; 6,026 req/s, p95 5 ms |

## voi

Measured on 2026-12-11 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,283,698 to 25,383,697) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 733 rounds/s | 4,594 rounds/s |
| Effects written | 122,111 (894/s) | 122,111 (5,610/s) |
| Time for the range | 136.5 s | 21.8 s |
| Stored size | 5.1 MiB | 63.9 MiB |
| Per round | 0.05 KiB | 0.65 KiB |
| Per effect | 44 bytes | 549 bytes |

Block download is the same for both and not part of the table: 66 rounds/s from the public archival nodes (1,554 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 3.1 MiB, effects_by_token_bucket 1.9 MiB, effect_buckets_by_account_token 0.0 MiB, holdings_by_account 0.0 MiB, holdings_by_token 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 36.1 MiB, effects_by_token_bucket 27.2 MiB, holdings_by_token 0.1 MiB, holdings_by_account 0.1 MiB, accounts_touched_by_token 0.1 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 11 ARC-200 tokens, 3 ASAs. 2 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 121,668 | 180 | 207 |
| asa:586896 |  | 168 | 1 | 2 |
| arc200:300279 |  | 50 | 13 | 14 |
| arc200:404004 |  | 50 | 13 | 14 |
| arc200:411311 |  | 50 | 13 | 14 |
| arc200:416000 |  | 50 | 13 | 14 |
| arc200:420019 |  | 50 | 13 | 14 |
| arc200:390001 |  | 8 | 2 | 5 |
| arc200:420069 |  | 6 | 2 | 4 |
| arc200:799115 |  | 4 | 2 | 4 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.2 / 2.3 / 4.0 ms; 2,680 req/s, p95 11 ms | 0.6 / 0.7 / 0.8 ms; 4,233 req/s, p95 7 ms |
| account holdings | 2.0 / 3.3 / 4.4 ms; 1,627 req/s, p95 19 ms | 1.3 / 1.6 / 2.2 ms; 2,227 req/s, p95 11 ms |
| balance, latest | 3.4 / 4.9 / 6.4 ms; 1,267 req/s, p95 19 ms | 2.1 / 2.7 / 3.0 ms; 1,544 req/s, p95 15 ms |
| balance, past round | 3.3 / 4.6 / 5.9 ms; 1,161 req/s, p95 22 ms | 1.8 / 2.4 / 3.2 ms; 1,678 req/s, p95 14 ms |
| history, busiest account | 9.5 / 14.3 / 18.3 ms; 621 req/s, p95 47 ms | 4.9 / 6.1 / 7.2 ms; 457 req/s, p95 57 ms |
| history, typical account | 2.4 / 4.4 / 5.6 ms; 1,486 req/s, p95 19 ms | 1.8 / 5.0 / 6.5 ms; 1,568 req/s, p95 17 ms |
| holders, native, latest | 4.8 / 7.3 / 10.4 ms; 522 req/s, p95 53 ms | 2.3 / 3.3 / 4.6 ms; 1,278 req/s, p95 18 ms |
| holders, native, past round | 18.6 / 24.8 / 28.8 ms; 78 req/s, p95 259 ms | 7.6 / 8.3 / 8.6 ms; 311 req/s, p95 79 ms |
| holders, busiest ASA, latest | 2.4 / 3.9 / 4.9 ms; 1,582 req/s, p95 16 ms | 1.1 / 1.2 / 1.2 ms; 3,050 req/s, p95 7 ms |
| holders, busiest ARC-200, latest | 2.7 / 4.0 / 5.2 ms; 1,186 req/s, p95 22 ms | 1.3 / 1.6 / 1.9 ms; 2,432 req/s, p95 9 ms |
| token info | 0.8 / 1.3 / 2.0 ms; 5,237 req/s, p95 6 ms | 0.4 / 0.5 / 0.6 ms; 7,563 req/s, p95 3 ms |

