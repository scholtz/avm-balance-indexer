# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-09 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 67,713,690 to 67,723,689) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 117 rounds/s | 210 rounds/s |
| Effects written | 878,553 (10,315/s) | 878,553 (18,443/s) |
| Time for the range | 85.2 s | 47.6 s |
| Stored size | 152.7 MiB | 591.3 MiB |
| Per round | 15.63 KiB | 60.55 KiB |
| Per effect | 178 bytes | 689 bytes |
| If all 66 M MainNet rounds were like these | 1.0 TiB | 3.7 TiB |

Block download is the same for both and not part of the table: 296 rounds/s from the public archival nodes (237,495 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 77.0 MiB, effects_by_token_bucket 59.7 MiB, effect_buckets_by_account_token 6.2 MiB, holdings_by_token 3.0 MiB, holdings_by_account 3.0 MiB
- PostgreSQL 17.12: effects_by_account_token 313.7 MiB, effects_by_token_bucket 236.4 MiB, holdings_by_token 13.4 MiB, accounts_touched_by_token 13.3 MiB, holdings_by_account 11.9 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 5,829 ASAs. 4,023 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 584,558 | 6,988 | 20,019 |
| asa:849191641 |  | 71,621 | 4,295 | 12,161 |
| asa:31566704 |  | 45,094 | 467 | 5,055 |
| asa:3145862805 |  | 43,275 | 7,162 | 7,163 |
| asa:127746157 |  | 35,864 | 0 | 1 |
| asa:127745593 |  | 19,044 | 0 | 1 |
| asa:127746786 |  | 11,130 | 0 | 1 |
| asa:3737581431 |  | 4,800 | 24 | 24 |
| asa:1284444444 |  | 4,013 | 16 | 22 |
| asa:386192725 |  | 2,999 | 63 | 111 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.9 / 1.6 / 2.7 ms; 3,709 req/s, p95 9 ms | 0.8 / 0.9 / 1.0 ms; 3,187 req/s, p95 9 ms |
| account holdings | 1.5 / 2.3 / 3.1 ms; 2,213 req/s, p95 13 ms | 1.8 / 2.1 / 2.8 ms; 1,573 req/s, p95 15 ms |
| balance, latest | 2.5 / 4.4 / 7.0 ms; 1,775 req/s, p95 16 ms | 2.8 / 3.8 / 4.3 ms; 1,084 req/s, p95 22 ms |
| balance, past round | 2.2 / 2.5 / 2.8 ms; 1,867 req/s, p95 14 ms | 2.3 / 3.3 / 3.9 ms; 1,155 req/s, p95 21 ms |
| history, busiest account | 6.7 / 10.2 / 15.3 ms; 655 req/s, p95 53 ms | 6.9 / 9.7 / 10.4 ms; 615 req/s, p95 53 ms |
| history, typical account | 1.3 / 1.6 / 2.0 ms; 3,588 req/s, p95 7 ms | 1.8 / 2.0 / 2.4 ms; 1,709 req/s, p95 14 ms |
| holders, native, latest | 10.6 / 13.7 / 16.6 ms; 397 req/s, p95 51 ms | 2.7 / 4.0 / 5.8 ms; 931 req/s, p95 25 ms |
| holders, native, past round | 26.0 / 33.2 / 40.2 ms; 90 req/s, p95 208 ms | 8.4 / 9.8 / 11.4 ms; 259 req/s, p95 89 ms |
| holders, busiest ASA, latest | 8.6 / 10.1 / 12.8 ms; 436 req/s, p95 47 ms | 2.5 / 3.0 / 3.5 ms; 948 req/s, p95 25 ms |
| token info | 0.5 / 0.6 / 0.8 ms; 8,430 req/s, p95 4 ms | 0.6 / 0.8 / 0.8 ms; 4,805 req/s, p95 6 ms |

## voi

Measured on 2026-12-09 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,216,275 to 25,316,274) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 2,195 rounds/s | 6,197 rounds/s |
| Effects written | 69,894 (1,534/s) | 69,894 (4,331/s) |
| Time for the range | 45.6 s | 16.1 s |
| Stored size | 4.1 MiB | 40.0 MiB |
| Per round | 0.04 KiB | 0.41 KiB |
| Per effect | 61 bytes | 599 bytes |

Block download is the same for both and not part of the table: 71 rounds/s from the public archival nodes (4,017 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 2.4 MiB, effects_by_token_bucket 1.5 MiB, effect_buckets_by_account_token 0.1 MiB, holdings_by_account 0.0 MiB, holdings_by_token 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 23.1 MiB, effects_by_token_bucket 16.1 MiB, holdings_by_token 0.2 MiB, accounts_touched_by_token 0.2 MiB, holdings_by_account 0.2 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 32 ARC-200 tokens, 7 ASAs. 2 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 65,581 | 217 | 283 |
| arc200:390001 |  | 948 | 20 | 25 |
| asa:586896 |  | 748 | 1 | 2 |
| arc200:300279 |  | 376 | 19 | 33 |
| arc200:47138068 |  | 339 | 20 | 24 |
| arc200:395614 |  | 296 | 4 | 12 |
| arc200:40153155 |  | 264 | 11 | 14 |
| arc200:410811 |  | 166 | 4 | 13 |
| arc200:412682 |  | 122 | 5 | 12 |
| arc200:420069 |  | 120 | 12 | 21 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.8 / 1.2 / 2.3 ms; 3,704 req/s, p95 9 ms | 0.8 / 0.8 / 1.3 ms; 3,159 req/s, p95 9 ms |
| account holdings | 1.3 / 1.5 / 2.4 ms; 2,467 req/s, p95 11 ms | 1.8 / 2.1 / 2.7 ms; 1,535 req/s, p95 16 ms |
| balance, latest | 2.2 / 2.7 / 3.6 ms; 1,930 req/s, p95 13 ms | 3.0 / 4.4 / 5.2 ms; 1,054 req/s, p95 25 ms |
| balance, past round | 2.1 / 2.4 / 2.9 ms; 1,858 req/s, p95 14 ms | 2.2 / 2.8 / 3.1 ms; 1,176 req/s, p95 20 ms |
| history, busiest account | 7.0 / 9.9 / 10.7 ms; 458 req/s, p95 71 ms | 7.1 / 10.1 / 10.8 ms; 655 req/s, p95 52 ms |
| history, typical account | 1.4 / 2.4 / 3.2 ms; 2,495 req/s, p95 11 ms | 1.7 / 2.6 / 3.2 ms; 1,579 req/s, p95 15 ms |
| holders, native, latest | 3.9 / 5.7 / 7.2 ms; 639 req/s, p95 38 ms | 2.7 / 3.6 / 4.5 ms; 948 req/s, p95 24 ms |
| holders, native, past round | 21.4 / 24.4 / 28.2 ms; 99 req/s, p95 191 ms | 8.8 / 9.6 / 10.0 ms; 244 req/s, p95 96 ms |
| holders, busiest ASA, latest | 1.5 / 1.8 / 2.4 ms; 2,672 req/s, p95 10 ms | 1.5 / 1.6 / 1.8 ms; 2,205 req/s, p95 10 ms |
| holders, busiest ARC-200, latest | 1.8 / 2.4 / 5.6 ms; 1,509 req/s, p95 19 ms | 1.8 / 2.2 / 2.4 ms; 1,701 req/s, p95 13 ms |
| token info | 0.6 / 0.7 / 0.8 ms; 6,462 req/s, p95 5 ms | 0.5 / 0.6 / 0.8 ms; 4,591 req/s, p95 6 ms |

