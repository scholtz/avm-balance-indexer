# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2027-01-01 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 68,413,242 to 68,423,241) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 208 rounds/s | 258 rounds/s |
| Effects written | 606,869 (12,622/s) | 606,869 (15,642/s) |
| Time for the range | 48.1 s | 38.8 s |
| Stored size | 105.4 MiB | 415.9 MiB |
| Per round | 10.79 KiB | 42.59 KiB |
| Per effect | 177 bytes | 700 bytes |
| If all 66 M MainNet rounds were like these | 0.7 TiB | 2.6 TiB |

Block download is the same for both and not part of the table: 274 rounds/s from the public archival nodes (170,214 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 51.6 MiB, effects_by_token_bucket 40.7 MiB, effect_buckets_by_account_token 4.9 MiB, holdings_by_token 2.5 MiB, accounts_touched_by_token 2.5 MiB
- PostgreSQL 17.12: effects_by_account_token 217.9 MiB, effects_by_token_bucket 162.5 MiB, holdings_by_token 10.8 MiB, accounts_touched_by_token 10.8 MiB, holdings_by_account 9.8 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 23 ARC-200 tokens, 10,140 ASAs. 5,220 of those ASAs were created inside the range, 1 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 428,868 | 5,565 | 15,708 |
| asa:31566704 |  | 36,739 | 395 | 7,690 |
| asa:127746157 |  | 30,817 | 0 | 1 |
| asa:127745593 |  | 23,969 | 0 | 1 |
| asa:849191641 |  | 19,877 | 923 | 5,925 |
| asa:127746786 |  | 11,609 | 0 | 1 |
| asa:3737581431 |  | 4,800 | 22 | 24 |
| asa:1284444444 |  | 4,373 | 22 | 35 |
| asa:2543151056 |  | 1,834 | 467 | 468 |
| asa:2726252423 |  | 1,148 | 27 | 57 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.8 / 1.1 / 1.8 ms; 4,824 req/s, p95 7 ms | 0.8 / 1.0 / 1.1 ms; 3,108 req/s, p95 9 ms |
| account holdings | 1.4 / 3.0 / 3.7 ms; 3,102 req/s, p95 9 ms | 1.9 / 2.2 / 2.5 ms; 1,552 req/s, p95 16 ms |
| balance, latest | 2.0 / 3.5 / 5.8 ms; 2,249 req/s, p95 13 ms | 3.0 / 4.3 / 4.7 ms; 1,023 req/s, p95 25 ms |
| balance, past round | 1.8 / 2.3 / 3.4 ms; 2,439 req/s, p95 10 ms | 2.4 / 3.2 / 3.9 ms; 1,143 req/s, p95 21 ms |
| history, busiest account | 4.0 / 6.1 / 7.6 ms; 517 req/s, p95 62 ms | 6.8 / 10.1 / 11.5 ms; 597 req/s, p95 55 ms |
| history, typical account | 1.4 / 1.8 / 2.5 ms; 3,540 req/s, p95 9 ms | 1.9 / 2.1 / 2.7 ms; 1,674 req/s, p95 15 ms |
| holders, native, latest | 5.9 / 8.1 / 10.0 ms; 573 req/s, p95 39 ms | 2.9 / 3.9 / 4.5 ms; 900 req/s, p95 27 ms |
| holders, native, past round | 19.0 / 23.3 / 28.2 ms; 127 req/s, p95 154 ms | 9.3 / 10.6 / 13.4 ms; 243 req/s, p95 98 ms |
| holders, busiest ASA, latest | 41.3 / 47.9 / 56.3 ms; 123 req/s, p95 158 ms | 3.5 / 4.7 / 8.0 ms; 715 req/s, p95 32 ms |
| holders, busiest ARC-200, latest | 1.1 / 1.7 / 2.3 ms; 3,601 req/s, p95 8 ms | 1.6 / 1.9 / 2.2 ms; 2,049 req/s, p95 11 ms |
| token info | 0.4 / 0.6 / 1.0 ms; 11,426 req/s, p95 3 ms | 0.6 / 0.7 / 0.8 ms; 4,750 req/s, p95 6 ms |

## voi

Measured on 2027-01-01 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,935,027 to 26,035,026) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 1,516 rounds/s | 4,144 rounds/s |
| Effects written | 172,434 (2,614/s) | 172,434 (7,146/s) |
| Time for the range | 66.0 s | 24.1 s |
| Stored size | 11.5 MiB | 99.4 MiB |
| Per round | 0.12 KiB | 1.02 KiB |
| Per effect | 70 bytes | 604 bytes |

Block download is the same for both and not part of the table: 63 rounds/s from the public archival nodes (13,984 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 6.7 MiB, effects_by_token_bucket 4.6 MiB, effect_buckets_by_account_token 0.1 MiB, holdings_by_token 0.0 MiB, holdings_by_account 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 58.3 MiB, effects_by_token_bucket 40.4 MiB, holdings_by_token 0.2 MiB, accounts_touched_by_token 0.2 MiB, holdings_by_account 0.2 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 42 ARC-200 tokens, 9 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 159,080 | 167 | 198 |
| arc200:390001 |  | 4,076 | 20 | 22 |
| arc200:51438816 |  | 2,224 | 18 | 19 |
| arc200:410111 |  | 2,102 | 4 | 24 |
| arc200:410811 |  | 1,908 | 5 | 12 |
| asa:586896 |  | 1,410 | 1 | 2 |
| arc200:47138068 |  | 212 | 8 | 11 |
| arc200:395614 |  | 128 | 5 | 7 |
| arc200:420069 |  | 114 | 5 | 10 |
| arc200:401384 |  | 104 | 2 | 5 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.7 / 0.9 / 1.0 ms; 6,260 req/s, p95 5 ms | 0.8 / 0.9 / 1.4 ms; 2,814 req/s, p95 10 ms |
| account holdings | 1.1 / 1.4 / 2.0 ms; 3,306 req/s, p95 9 ms | 1.9 / 2.3 / 3.4 ms; 1,587 req/s, p95 15 ms |
| balance, latest | 1.8 / 2.4 / 2.8 ms; 2,424 req/s, p95 11 ms | 2.8 / 3.7 / 4.1 ms; 1,085 req/s, p95 22 ms |
| balance, past round | 1.8 / 2.4 / 2.9 ms; 2,471 req/s, p95 10 ms | 2.3 / 2.9 / 3.4 ms; 1,235 req/s, p95 20 ms |
| history, busiest account | 5.7 / 7.1 / 8.1 ms; 794 req/s, p95 39 ms | 7.1 / 10.4 / 11.7 ms; 532 req/s, p95 60 ms |
| history, typical account | 1.4 / 2.3 / 2.7 ms; 1,957 req/s, p95 15 ms | 2.1 / 3.3 / 3.8 ms; 1,235 req/s, p95 19 ms |
| holders, native, latest | 2.7 / 3.8 / 4.4 ms; 1,027 req/s, p95 25 ms | 2.7 / 3.6 / 4.4 ms; 784 req/s, p95 32 ms |
| holders, native, past round | 8.9 / 13.0 / 16.9 ms; 200 req/s, p95 100 ms | 9.2 / 10.3 / 10.5 ms; 241 req/s, p95 97 ms |
| holders, busiest ASA, latest | 1.1 / 1.5 / 2.1 ms; 3,750 req/s, p95 7 ms | 1.6 / 1.7 / 1.9 ms; 2,219 req/s, p95 10 ms |
| holders, busiest ARC-200, latest | 1.2 / 1.7 / 2.1 ms; 2,557 req/s, p95 11 ms | 1.8 / 2.3 / 2.5 ms; 1,662 req/s, p95 13 ms |
| token info | 0.4 / 0.5 / 0.6 ms; 10,075 req/s, p95 3 ms | 0.6 / 0.6 / 0.7 ms; 4,818 req/s, p95 6 ms |

