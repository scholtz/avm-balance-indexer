# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-04 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 67,546,492 to 67,556,491) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 172 rounds/s | 230 rounds/s |
| Effects written | 844,556 (14,561/s) | 844,556 (19,407/s) |
| Time for the range | 58.0 s | 43.5 s |
| Stored size | 134.1 MiB | 552.2 MiB |
| Per round | 13.74 KiB | 56.54 KiB |
| Per effect | 165 bytes | 679 bytes |
| If all 66 M MainNet rounds were like these | 0.8 TiB | 3.5 TiB |

Block download is the same for both and not part of the table: 286 rounds/s from the public archival nodes (201,322 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 72.7 MiB, effects_by_token_bucket 52.8 MiB, effect_buckets_by_account_token 3.4 MiB, holdings_by_token 1.7 MiB, holdings_by_account 1.7 MiB
- PostgreSQL 17.12: effects_by_account_token 304.4 MiB, effects_by_token_bucket 226.0 MiB, holdings_by_token 7.2 MiB, accounts_touched_by_token 7.1 MiB, holdings_by_account 6.4 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 8 ARC-200 tokens, 2,286 ASAs. 567 of those ASAs were created inside the range, 1 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 537,364 | 4,034 | 8,790 |
| asa:31566704 |  | 103,262 | 569 | 3,157 |
| asa:3145862805 |  | 41,435 | 6,794 | 6,795 |
| asa:386192725 |  | 10,321 | 88 | 137 |
| asa:2317534335 |  | 9,846 | 263 | 267 |
| asa:971384592 |  | 7,028 | 37 | 55 |
| asa:971381860 |  | 5,721 | 35 | 50 |
| asa:127746157 |  | 5,497 | 0 | 1 |
| asa:3178895177 |  | 5,074 | 118 | 254 |
| asa:3737581431 |  | 4,800 | 23 | 24 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.8 / 1.5 / 2.7 ms; 5,390 req/s, p95 7 ms | 0.6 / 0.8 / 0.9 ms; 4,109 req/s, p95 7 ms |
| account holdings | 1.3 / 2.8 / 4.4 ms; 2,154 req/s, p95 14 ms | 1.4 / 1.7 / 1.8 ms; 2,203 req/s, p95 12 ms |
| balance, latest | 2.0 / 3.3 / 4.5 ms; 1,968 req/s, p95 13 ms | 2.2 / 2.8 / 3.2 ms; 1,450 req/s, p95 16 ms |
| balance, past round | 1.8 / 2.2 / 2.7 ms; 2,345 req/s, p95 10 ms | 1.8 / 2.8 / 3.4 ms; 1,612 req/s, p95 15 ms |
| history, busiest account | 4.5 / 6.9 / 8.5 ms; 1,010 req/s, p95 29 ms | 4.7 / 7.1 / 8.5 ms; 486 req/s, p95 55 ms |
| history, typical account | 1.3 / 1.5 / 2.0 ms; 4,070 req/s, p95 8 ms | 1.5 / 1.9 / 2.3 ms; 2,085 req/s, p95 12 ms |
| holders, native, latest | 4.8 / 6.6 / 8.1 ms; 644 req/s, p95 37 ms | 2.1 / 2.8 / 3.2 ms; 1,169 req/s, p95 21 ms |
| holders, native, past round | 15.5 / 19.1 / 24.1 ms; 141 req/s, p95 139 ms | 7.5 / 8.3 / 9.4 ms; 306 req/s, p95 79 ms |
| holders, busiest ASA, latest | 11.1 / 12.6 / 14.6 ms; 374 req/s, p95 55 ms | 2.0 / 2.5 / 3.1 ms; 1,145 req/s, p95 21 ms |
| holders, busiest ARC-200, latest | 1.2 / 2.2 / 2.9 ms; 2,981 req/s, p95 10 ms | 1.2 / 1.4 / 1.7 ms; 2,788 req/s, p95 8 ms |
| token info | 0.5 / 0.7 / 0.9 ms; 8,179 req/s, p95 4 ms | 0.5 / 0.5 / 0.5 ms; 6,182 req/s, p95 4 ms |

## voi

Measured on 2026-12-04 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,041,619 to 25,141,618) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 2,490 rounds/s | 5,902 rounds/s |
| Effects written | 85,597 (2,131/s) | 85,597 (5,052/s) |
| Time for the range | 40.2 s | 16.9 s |
| Stored size | 5.0 MiB | 48.1 MiB |
| Per round | 0.05 KiB | 0.49 KiB |
| Per effect | 61 bytes | 588 bytes |

Block download is the same for both and not part of the table: 12 rounds/s from the public archival nodes (6,292 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 3.0 MiB, effects_by_token_bucket 1.8 MiB, effect_buckets_by_account_token 0.1 MiB, holdings_by_token 0.0 MiB, holdings_by_account 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 27.6 MiB, effects_by_token_bucket 19.6 MiB, holdings_by_token 0.2 MiB, accounts_touched_by_token 0.2 MiB, holdings_by_account 0.2 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 32 ARC-200 tokens, 7 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 81,531 | 287 | 318 |
| arc200:390001 |  | 1,072 | 25 | 32 |
| arc200:47138068 |  | 616 | 11 | 23 |
| arc200:395614 |  | 334 | 6 | 14 |
| arc200:300279 |  | 318 | 20 | 32 |
| asa:586896 |  | 246 | 1 | 2 |
| arc200:412682 |  | 220 | 5 | 14 |
| arc200:420069 |  | 176 | 11 | 19 |
| arc200:40153155 |  | 120 | 13 | 16 |
| arc200:410111 |  | 102 | 9 | 11 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.8 / 1.0 / 1.5 ms; 6,373 req/s, p95 5 ms | 0.6 / 0.8 / 1.0 ms; 4,416 req/s, p95 6 ms |
| account holdings | 1.1 / 1.5 / 2.0 ms; 3,185 req/s, p95 9 ms | 1.4 / 1.7 / 2.2 ms; 2,084 req/s, p95 12 ms |
| balance, latest | 1.9 / 2.4 / 3.4 ms; 2,501 req/s, p95 11 ms | 2.1 / 2.7 / 3.1 ms; 1,506 req/s, p95 16 ms |
| balance, past round | 1.8 / 2.2 / 2.5 ms; 2,436 req/s, p95 11 ms | 1.7 / 2.2 / 2.9 ms; 1,669 req/s, p95 14 ms |
| history, busiest account | 5.5 / 7.0 / 7.6 ms; 637 req/s, p95 59 ms | 4.8 / 7.7 / 9.0 ms; 475 req/s, p95 53 ms |
| history, typical account | 1.3 / 2.0 / 2.9 ms; 3,151 req/s, p95 10 ms | 1.6 / 3.4 / 5.0 ms; 1,913 req/s, p95 13 ms |
| holders, native, latest | 3.2 / 4.8 / 6.6 ms; 804 req/s, p95 34 ms | 2.1 / 2.9 / 3.5 ms; 1,202 req/s, p95 20 ms |
| holders, native, past round | 18.6 / 22.3 / 27.2 ms; 161 req/s, p95 125 ms | 7.4 / 8.0 / 8.6 ms; 316 req/s, p95 78 ms |
| holders, busiest ASA, latest | 1.1 / 1.4 / 3.0 ms; 3,724 req/s, p95 7 ms | 1.1 / 1.2 / 1.2 ms; 3,035 req/s, p95 7 ms |
| holders, busiest ARC-200, latest | 1.3 / 1.9 / 2.5 ms; 2,213 req/s, p95 12 ms | 1.4 / 1.8 / 2.5 ms; 2,142 req/s, p95 10 ms |
| token info | 0.4 / 0.5 / 0.6 ms; 10,639 req/s, p95 3 ms | 0.4 / 0.5 / 0.5 ms; 6,480 req/s, p95 4 ms |

