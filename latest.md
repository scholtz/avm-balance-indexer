# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-25 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 68,197,600 to 68,207,599) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 15 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 194 rounds/s | 574 rounds/s |
| Effects written | 568,938 (11,043/s) | 568,938 (32,684/s) |
| Time for the range | 51.5 s | 17.4 s |
| Stored size | 95.5 MiB | 381.4 MiB |
| Per round | 9.77 KiB | 39.06 KiB |
| Per effect | 172 bytes | 688 bytes |
| If all 66 M MainNet rounds were like these | 0.6 TiB | 2.4 TiB |

Block download is the same for both and not part of the table: 258 rounds/s from the public archival nodes (164,335 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 47.9 MiB, effects_by_token_bucket 37.9 MiB, effect_buckets_by_account_token 3.7 MiB, holdings_by_token 1.8 MiB, accounts_touched_by_token 1.8 MiB
- PostgreSQL 17.12: effects_by_account_token 204.1 MiB, effects_by_token_bucket 152.2 MiB, holdings_by_token 8.0 MiB, accounts_touched_by_token 8.0 MiB, holdings_by_account 7.3 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 2 ARC-200 tokens, 3,933 ASAs. 2,396 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 397,474 | 4,401 | 11,718 |
| asa:31566704 |  | 30,135 | 282 | 3,934 |
| asa:127746157 |  | 29,883 | 0 | 1 |
| asa:127745593 |  | 24,780 | 0 | 1 |
| asa:849191641 |  | 18,691 | 1,185 | 4,957 |
| asa:127746786 |  | 10,437 | 0 | 1 |
| asa:3145863799 |  | 10,193 | 4,095 | 4,130 |
| asa:3737581431 |  | 4,800 | 24 | 24 |
| asa:1284444444 |  | 4,332 | 15 | 30 |
| asa:2726252423 |  | 2,535 | 24 | 58 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.4 / 2.8 / 5.3 ms; 3,075 req/s, p95 11 ms | 0.6 / 0.8 / 1.0 ms; 5,140 req/s, p95 5 ms |
| account holdings | 1.7 / 2.4 / 3.3 ms; 1,962 req/s, p95 15 ms | 1.3 / 1.7 / 2.3 ms; 2,320 req/s, p95 11 ms |
| balance, latest | 2.5 / 3.6 / 4.7 ms; 1,713 req/s, p95 15 ms | 1.8 / 2.3 / 3.4 ms; 1,810 req/s, p95 13 ms |
| balance, past round | 2.2 / 2.7 / 3.5 ms; 1,972 req/s, p95 13 ms | 1.6 / 2.2 / 3.7 ms; 1,995 req/s, p95 12 ms |
| history, busiest account | 5.7 / 7.3 / 8.1 ms; 575 req/s, p95 60 ms | 3.4 / 4.4 / 6.5 ms; 833 req/s, p95 32 ms |
| history, typical account | 1.3 / 1.5 / 2.1 ms; 3,922 req/s, p95 7 ms | 1.3 / 1.7 / 2.4 ms; 2,395 req/s, p95 11 ms |
| holders, native, latest | 7.5 / 9.2 / 10.0 ms; 497 req/s, p95 47 ms | 2.1 / 2.9 / 4.1 ms; 1,218 req/s, p95 21 ms |
| holders, native, past round | 21.6 / 24.2 / 29.2 ms; 103 req/s, p95 187 ms | 5.4 / 5.9 / 7.2 ms; 486 req/s, p95 50 ms |
| holders, busiest ASA, latest | 34.6 / 38.5 / 41.8 ms; 150 req/s, p95 128 ms | 2.0 / 2.4 / 2.4 ms; 1,206 req/s, p95 19 ms |
| holders, busiest ARC-200, latest | 1.4 / 2.1 / 2.9 ms; 2,694 req/s, p95 10 ms | 1.0 / 1.1 / 1.5 ms; 3,768 req/s, p95 6 ms |
| token info | 0.5 / 0.7 / 0.8 ms; 10,568 req/s, p95 3 ms | 0.4 / 0.5 / 0.5 ms; 8,553 req/s, p95 3 ms |

## voi

Measured on 2026-12-25 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,713,364 to 25,813,363) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 15 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 1,379 rounds/s | 7,840 rounds/s |
| Effects written | 138,665 (1,912/s) | 138,665 (10,872/s) |
| Time for the range | 72.5 s | 12.8 s |
| Stored size | 6.7 MiB | 74.6 MiB |
| Per round | 0.07 KiB | 0.76 KiB |
| Per effect | 51 bytes | 564 bytes |

Block download is the same for both and not part of the table: 55 rounds/s from the public archival nodes (4,227 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 4.0 MiB, effects_by_token_bucket 2.5 MiB, effect_buckets_by_account_token 0.0 MiB, holdings_by_account 0.0 MiB, holdings_by_token 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 42.7 MiB, effects_by_token_bucket 31.3 MiB, holdings_by_token 0.2 MiB, accounts_touched_by_token 0.2 MiB, holdings_by_account 0.1 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 22 ARC-200 tokens, 4 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 136,288 | 136 | 160 |
| arc200:390001 |  | 552 | 14 | 21 |
| asa:586896 |  | 366 | 1 | 2 |
| arc200:40153155 |  | 272 | 6 | 12 |
| arc200:420069 |  | 168 | 4 | 18 |
| arc200:420024 |  | 152 | 3 | 9 |
| arc200:798968 |  | 152 | 4 | 16 |
| asa:40152679 |  | 124 | 1 | 2 |
| arc200:300279 |  | 92 | 17 | 21 |
| arc200:404004 |  | 78 | 14 | 20 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.9 / 1.1 / 1.7 ms; 4,459 req/s, p95 7 ms | 0.7 / 0.9 / 1.3 ms; 4,739 req/s, p95 6 ms |
| account holdings | 1.5 / 2.1 / 3.1 ms; 2,228 req/s, p95 14 ms | 1.2 / 1.5 / 2.1 ms; 2,475 req/s, p95 10 ms |
| balance, latest | 2.4 / 3.0 / 5.1 ms; 1,795 req/s, p95 14 ms | 1.6 / 2.1 / 2.8 ms; 1,786 req/s, p95 13 ms |
| balance, past round | 2.3 / 2.7 / 3.0 ms; 2,053 req/s, p95 12 ms | 1.6 / 2.0 / 2.8 ms; 1,758 req/s, p95 14 ms |
| history, busiest account | 5.7 / 7.5 / 8.6 ms; 583 req/s, p95 59 ms | 5.5 / 7.1 / 7.9 ms; 816 req/s, p95 40 ms |
| history, typical account | 1.6 / 2.6 / 3.2 ms; 2,124 req/s, p95 14 ms | 1.5 / 2.4 / 2.8 ms; 1,609 req/s, p95 16 ms |
| holders, native, latest | 3.1 / 5.6 / 8.9 ms; 957 req/s, p95 26 ms | 2.0 / 2.9 / 3.7 ms; 1,412 req/s, p95 18 ms |
| holders, native, past round | 8.6 / 12.7 / 17.0 ms; 170 req/s, p95 119 ms | 5.6 / 6.2 / 6.7 ms; 469 req/s, p95 51 ms |
| holders, busiest ASA, latest | 1.4 / 1.5 / 1.6 ms; 2,950 req/s, p95 8 ms | 0.9 / 1.1 / 1.1 ms; 3,757 req/s, p95 6 ms |
| holders, busiest ARC-200, latest | 1.6 / 1.9 / 2.5 ms; 2,119 req/s, p95 12 ms | 1.1 / 1.3 / 1.5 ms; 2,983 req/s, p95 7 ms |
| token info | 0.5 / 0.6 / 0.7 ms; 9,201 req/s, p95 3 ms | 0.4 / 0.5 / 0.5 ms; 8,067 req/s, p95 4 ms |

