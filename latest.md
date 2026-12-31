# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-31 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 68,382,628 to 68,392,627) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 78 rounds/s | 217 rounds/s |
| Effects written | 912,789 (7,119/s) | 912,789 (19,843/s) |
| Time for the range | 128.2 s | 46.0 s |
| Stored size | 158.1 MiB | 619.7 MiB |
| Per round | 16.19 KiB | 63.46 KiB |
| Per effect | 177 bytes | 695 bytes |
| If all 66 M MainNet rounds were like these | 1.0 TiB | 3.9 TiB |

Block download is the same for both and not part of the table: 259 rounds/s from the public archival nodes (238,099 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 79.7 MiB, effects_by_token_bucket 61.5 MiB, effect_buckets_by_account_token 6.5 MiB, holdings_by_token 3.3 MiB, accounts_touched_by_token 3.2 MiB
- PostgreSQL 17.12: effects_by_account_token 326.9 MiB, effects_by_token_bucket 245.3 MiB, holdings_by_token 14.7 MiB, accounts_touched_by_token 14.7 MiB, holdings_by_account 13.2 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 13,248 ASAs. 4,319 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 610,366 | 5,914 | 21,075 |
| asa:31566704 |  | 82,429 | 569 | 10,195 |
| asa:849191641 |  | 43,710 | 2,939 | 8,666 |
| asa:127746157 |  | 30,660 | 0 | 1 |
| asa:127745593 |  | 23,422 | 0 | 1 |
| asa:127746786 |  | 12,387 | 0 | 1 |
| asa:2317534335 |  | 6,445 | 245 | 252 |
| asa:3737581431 |  | 4,800 | 23 | 24 |
| asa:1284444444 |  | 4,463 | 19 | 37 |
| asa:971384592 |  | 3,345 | 33 | 59 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.5 / 3.1 / 4.7 ms; 2,984 req/s, p95 10 ms | 0.8 / 1.2 / 1.8 ms; 3,324 req/s, p95 8 ms |
| account holdings | 2.1 / 3.5 / 4.5 ms; 1,685 req/s, p95 16 ms | 1.8 / 2.2 / 2.8 ms; 1,445 req/s, p95 18 ms |
| balance, latest | 3.1 / 4.8 / 8.1 ms; 1,174 req/s, p95 22 ms | 3.0 / 4.0 / 4.6 ms; 994 req/s, p95 25 ms |
| balance, past round | 2.8 / 3.5 / 4.8 ms; 1,335 req/s, p95 18 ms | 2.3 / 3.2 / 3.6 ms; 1,126 req/s, p95 21 ms |
| history, busiest account | 8.2 / 13.2 / 18.8 ms; 610 req/s, p95 47 ms | 4.5 / 6.5 / 8.3 ms; 628 req/s, p95 41 ms |
| history, typical account | 1.7 / 1.9 / 2.3 ms; 2,520 req/s, p95 10 ms | 2.0 / 2.7 / 3.4 ms; 1,456 req/s, p95 18 ms |
| holders, native, latest | 14.9 / 16.8 / 18.1 ms; 263 req/s, p95 85 ms | 2.8 / 3.8 / 6.1 ms; 903 req/s, p95 26 ms |
| holders, native, past round | 40.7 / 49.8 / 58.2 ms; 55 req/s, p95 350 ms | 8.8 / 9.7 / 11.8 ms; 248 req/s, p95 96 ms |
| holders, busiest ASA, latest | 85.4 / 91.4 / 98.5 ms; 60 req/s, p95 327 ms | 3.1 / 3.6 / 6.2 ms; 737 req/s, p95 31 ms |
| token info | 0.7 / 0.9 / 0.9 ms; 5,956 req/s, p95 5 ms | 0.6 / 0.8 / 1.1 ms; 4,487 req/s, p95 6 ms |

## voi

Measured on 2026-12-31 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,903,086 to 26,003,085) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 767 rounds/s | 4,126 rounds/s |
| Effects written | 177,641 (1,363/s) | 177,641 (7,330/s) |
| Time for the range | 130.3 s | 24.2 s |
| Stored size | 12.2 MiB | 101.6 MiB |
| Per round | 0.12 KiB | 1.04 KiB |
| Per effect | 72 bytes | 599 bytes |

Block download is the same for both and not part of the table: 62 rounds/s from the public archival nodes (15,230 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 7.1 MiB, effects_by_token_bucket 5.0 MiB, effect_buckets_by_account_token 0.1 MiB, holdings_by_token 0.0 MiB, holdings_by_account 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 59.1 MiB, effects_by_token_bucket 41.6 MiB, holdings_by_token 0.2 MiB, accounts_touched_by_token 0.2 MiB, holdings_by_account 0.2 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 38 ARC-200 tokens, 9 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 161,372 | 169 | 204 |
| arc200:390001 |  | 5,368 | 19 | 21 |
| arc200:410111 |  | 2,776 | 4 | 24 |
| arc200:410811 |  | 2,760 | 5 | 12 |
| asa:586896 |  | 1,908 | 1 | 2 |
| arc200:51438816 |  | 1,790 | 24 | 25 |
| arc200:47138068 |  | 224 | 7 | 9 |
| arc200:395614 |  | 132 | 5 | 7 |
| arc200:420069 |  | 130 | 5 | 10 |
| arc200:401384 |  | 124 | 2 | 5 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.0 / 1.4 / 2.2 ms; 3,008 req/s, p95 10 ms | 0.8 / 1.0 / 1.3 ms; 3,293 req/s, p95 9 ms |
| account holdings | 1.7 / 2.0 / 2.6 ms; 1,787 req/s, p95 16 ms | 1.9 / 2.3 / 2.8 ms; 1,496 req/s, p95 16 ms |
| balance, latest | 2.8 / 3.3 / 3.7 ms; 1,421 req/s, p95 17 ms | 2.9 / 3.9 / 4.1 ms; 1,112 req/s, p95 21 ms |
| balance, past round | 2.7 / 3.1 / 3.8 ms; 1,458 req/s, p95 16 ms | 2.3 / 2.8 / 3.3 ms; 1,179 req/s, p95 20 ms |
| history, busiest account | 8.3 / 11.8 / 12.8 ms; 489 req/s, p95 87 ms | 7.2 / 10.5 / 11.0 ms; 528 req/s, p95 59 ms |
| history, typical account | 2.0 / 3.5 / 3.8 ms; 1,394 req/s, p95 20 ms | 2.1 / 3.5 / 4.2 ms; 1,228 req/s, p95 20 ms |
| holders, native, latest | 4.7 / 6.7 / 10.2 ms; 564 req/s, p95 42 ms | 2.7 / 3.8 / 4.5 ms; 948 req/s, p95 24 ms |
| holders, native, past round | 18.1 / 23.5 / 26.5 ms; 91 req/s, p95 229 ms | 9.2 / 10.4 / 11.5 ms; 241 req/s, p95 98 ms |
| holders, busiest ASA, latest | 2.1 / 2.8 / 3.5 ms; 1,667 req/s, p95 16 ms | 1.5 / 1.6 / 1.9 ms; 2,141 req/s, p95 10 ms |
| holders, busiest ARC-200, latest | 2.4 / 3.0 / 3.6 ms; 1,246 req/s, p95 20 ms | 1.8 / 2.2 / 2.6 ms; 1,670 req/s, p95 13 ms |
| token info | 0.7 / 0.8 / 0.9 ms; 5,733 req/s, p95 5 ms | 0.6 / 0.6 / 0.6 ms; 4,310 req/s, p95 7 ms |

