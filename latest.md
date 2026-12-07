# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-07 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 67,649,228 to 67,659,227) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 15 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 126 rounds/s | 171 rounds/s |
| Effects written | 993,284 (12,486/s) | 993,284 (16,973/s) |
| Time for the range | 79.6 s | 58.5 s |
| Stored size | 173.8 MiB | 669.7 MiB |
| Per round | 17.80 KiB | 68.58 KiB |
| Per effect | 178 bytes | 688 bytes |
| If all 66 M MainNet rounds were like these | 1.1 TiB | 4.2 TiB |

Block download is the same for both and not part of the table: 256 rounds/s from the public archival nodes (263,397 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 88.9 MiB, effects_by_token_bucket 68.2 MiB, effect_buckets_by_account_token 6.6 MiB, holdings_by_token 3.2 MiB, accounts_touched_by_token 3.1 MiB
- PostgreSQL 17.12: effects_by_account_token 356.4 MiB, effects_by_token_bucket 268.2 MiB, holdings_by_token 14.6 MiB, accounts_touched_by_token 14.6 MiB, holdings_by_account 13.3 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 5 ARC-200 tokens, 5,876 ASAs. 3,571 of those ASAs were created inside the range, 2 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 640,724 | 6,744 | 22,312 |
| asa:849191641 |  | 73,738 | 4,630 | 12,332 |
| asa:31566704 |  | 61,513 | 315 | 6,750 |
| asa:127746157 |  | 34,242 | 0 | 1 |
| asa:3145862805 |  | 20,869 | 3,204 | 3,205 |
| asa:127745593 |  | 19,255 | 0 | 1 |
| asa:127746786 |  | 11,496 | 0 | 1 |
| asa:2200000000 |  | 9,516 | 175 | 259 |
| asa:386192725 |  | 7,071 | 45 | 133 |
| asa:3006211886 |  | 5,877 | 1,969 | 1,990 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.1 / 2.1 / 2.8 ms; 4,014 req/s, p95 8 ms | 0.8 / 0.9 / 1.3 ms; 3,170 req/s, p95 9 ms |
| account holdings | 1.7 / 2.3 / 3.3 ms; 2,358 req/s, p95 12 ms | 2.0 / 3.6 / 5.3 ms; 1,426 req/s, p95 17 ms |
| balance, latest | 2.5 / 3.7 / 4.8 ms; 1,768 req/s, p95 15 ms | 3.2 / 4.1 / 4.5 ms; 994 req/s, p95 25 ms |
| balance, past round | 2.3 / 2.6 / 3.1 ms; 1,724 req/s, p95 16 ms | 2.6 / 3.5 / 4.6 ms; 1,099 req/s, p95 23 ms |
| history, busiest account | 6.0 / 8.8 / 11.5 ms; 706 req/s, p95 50 ms | 4.5 / 6.3 / 8.5 ms; 629 req/s, p95 40 ms |
| history, typical account | 1.3 / 1.6 / 1.8 ms; 3,993 req/s, p95 7 ms | 2.1 / 3.0 / 4.6 ms; 1,499 req/s, p95 17 ms |
| holders, native, latest | 8.2 / 10.5 / 14.7 ms; 496 req/s, p95 40 ms | 3.2 / 4.5 / 5.8 ms; 893 req/s, p95 26 ms |
| holders, native, past round | 19.4 / 24.5 / 28.0 ms; 102 req/s, p95 189 ms | 9.9 / 11.3 / 14.1 ms; 223 req/s, p95 106 ms |
| holders, busiest ASA, latest | 7.1 / 7.9 / 8.8 ms; 527 req/s, p95 39 ms | 2.8 / 3.6 / 5.0 ms; 898 req/s, p95 26 ms |
| holders, busiest ARC-200, latest | 1.4 / 1.7 / 2.6 ms; 2,896 req/s, p95 9 ms | 1.6 / 1.9 / 2.0 ms; 2,040 req/s, p95 11 ms |
| token info | 0.5 / 0.7 / 0.7 ms; 10,146 req/s, p95 3 ms | 0.6 / 0.8 / 1.1 ms; 4,116 req/s, p95 7 ms |

## voi

Measured on 2026-12-07 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,148,922 to 25,248,921) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 15 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 2,325 rounds/s | 4,691 rounds/s |
| Effects written | 80,820 (1,879/s) | 80,820 (3,792/s) |
| Time for the range | 43.0 s | 21.3 s |
| Stored size | 4.5 MiB | 45.1 MiB |
| Per round | 0.05 KiB | 0.46 KiB |
| Per effect | 58 bytes | 584 bytes |

Block download is the same for both and not part of the table: 65 rounds/s from the public archival nodes (4,031 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 2.6 MiB, effects_by_token_bucket 1.6 MiB, effect_buckets_by_account_token 0.1 MiB, holdings_by_account 0.0 MiB, holdings_by_token 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 26.0 MiB, effects_by_token_bucket 18.4 MiB, holdings_by_token 0.2 MiB, accounts_touched_by_token 0.2 MiB, holdings_by_account 0.2 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 28 ARC-200 tokens, 5 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 76,454 | 143 | 215 |
| arc200:390001 |  | 944 | 19 | 25 |
| asa:586896 |  | 880 | 1 | 2 |
| arc200:300279 |  | 368 | 16 | 30 |
| arc200:47138068 |  | 339 | 20 | 24 |
| arc200:395614 |  | 296 | 4 | 12 |
| arc200:40153155 |  | 264 | 11 | 14 |
| arc200:410811 |  | 166 | 4 | 13 |
| arc200:412682 |  | 122 | 5 | 12 |
| arc200:420069 |  | 106 | 10 | 19 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.9 / 1.5 / 1.8 ms; 4,639 req/s, p95 7 ms | 0.8 / 1.0 / 1.3 ms; 2,990 req/s, p95 10 ms |
| account holdings | 1.6 / 2.6 / 4.4 ms; 2,508 req/s, p95 11 ms | 1.9 / 2.5 / 3.5 ms; 1,540 req/s, p95 16 ms |
| balance, latest | 2.3 / 2.7 / 3.0 ms; 1,860 req/s, p95 14 ms | 3.1 / 4.1 / 4.7 ms; 1,054 req/s, p95 22 ms |
| balance, past round | 2.3 / 2.8 / 3.1 ms; 1,851 req/s, p95 13 ms | 2.6 / 3.5 / 4.0 ms; 1,110 req/s, p95 22 ms |
| history, busiest account | 6.4 / 7.3 / 8.3 ms; 964 req/s, p95 30 ms | 6.9 / 9.8 / 10.8 ms; 621 req/s, p95 51 ms |
| history, typical account | 1.5 / 2.5 / 2.9 ms; 2,398 req/s, p95 12 ms | 1.9 / 3.8 / 4.6 ms; 1,449 req/s, p95 17 ms |
| holders, native, latest | 4.2 / 5.4 / 7.0 ms; 787 req/s, p95 28 ms | 2.9 / 3.8 / 4.6 ms; 927 req/s, p95 25 ms |
| holders, native, past round | 9.8 / 13.0 / 15.4 ms; 182 req/s, p95 103 ms | 9.4 / 10.6 / 11.6 ms; 230 req/s, p95 100 ms |
| holders, busiest ASA, latest | 1.3 / 1.5 / 1.6 ms; 3,098 req/s, p95 8 ms | 1.6 / 1.8 / 2.2 ms; 2,038 req/s, p95 11 ms |
| holders, busiest ARC-200, latest | 1.6 / 2.0 / 2.2 ms; 2,102 req/s, p95 13 ms | 1.9 / 2.3 / 2.6 ms; 1,601 req/s, p95 14 ms |
| token info | 0.6 / 0.8 / 0.9 ms; 8,354 req/s, p95 3 ms | 0.6 / 0.8 / 0.8 ms; 4,738 req/s, p95 6 ms |

