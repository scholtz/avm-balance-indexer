# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-03 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 67,512,180 to 67,522,179) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 135 rounds/s | 253 rounds/s |
| Effects written | 730,138 (9,821/s) | 730,138 (18,471/s) |
| Time for the range | 74.3 s | 39.5 s |
| Stored size | 121.3 MiB | 486.4 MiB |
| Per round | 12.42 KiB | 49.80 KiB |
| Per effect | 172 bytes | 690 bytes |
| If all 66 M MainNet rounds were like these | 0.8 TiB | 3.1 TiB |

Block download is the same for both and not part of the table: 292 rounds/s from the public archival nodes (199,870 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 61.3 MiB, effects_by_token_bucket 47.3 MiB, effect_buckets_by_account_token 4.7 MiB, holdings_by_token 2.4 MiB, accounts_touched_by_token 2.4 MiB
- PostgreSQL 17.12: effects_by_account_token 259.9 MiB, effects_by_token_bucket 194.5 MiB, holdings_by_token 9.9 MiB, accounts_touched_by_token 9.8 MiB, holdings_by_account 9.1 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 4 ARC-200 tokens, 7,556 ASAs. 4,079 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 501,124 | 5,921 | 12,496 |
| asa:3145862805 |  | 55,043 | 8,736 | 8,737 |
| asa:31566704 |  | 41,478 | 355 | 5,568 |
| asa:127746157 |  | 34,381 | 0 | 1 |
| asa:127745593 |  | 18,979 | 0 | 1 |
| asa:127746786 |  | 11,481 | 0 | 1 |
| asa:849191641 |  | 6,940 | 514 | 2,477 |
| asa:3737581431 |  | 4,800 | 24 | 24 |
| asa:1284444444 |  | 4,382 | 35 | 50 |
| asa:3178895177 |  | 3,169 | 144 | 253 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.0 / 1.9 / 2.4 ms; 3,485 req/s, p95 9 ms | 0.6 / 0.8 / 1.2 ms; 3,797 req/s, p95 8 ms |
| account holdings | 1.5 / 2.4 / 3.5 ms; 2,292 req/s, p95 13 ms | 1.4 / 1.8 / 2.6 ms; 2,120 req/s, p95 12 ms |
| balance, latest | 2.4 / 4.2 / 5.4 ms; 1,549 req/s, p95 18 ms | 2.2 / 2.9 / 3.5 ms; 1,442 req/s, p95 17 ms |
| balance, past round | 2.1 / 2.5 / 2.8 ms; 1,995 req/s, p95 12 ms | 1.8 / 2.4 / 2.9 ms; 1,566 req/s, p95 15 ms |
| history, busiest account | 6.6 / 9.4 / 12.0 ms; 586 req/s, p95 63 ms | 4.4 / 6.6 / 8.2 ms; 472 req/s, p95 53 ms |
| history, typical account | 1.3 / 1.6 / 2.0 ms; 3,789 req/s, p95 7 ms | 1.6 / 2.2 / 3.5 ms; 2,097 req/s, p95 12 ms |
| holders, native, latest | 6.4 / 8.2 / 10.2 ms; 547 req/s, p95 38 ms | 2.1 / 3.1 / 4.7 ms; 1,204 req/s, p95 19 ms |
| holders, native, past round | 25.7 / 32.9 / 37.4 ms; 93 req/s, p95 207 ms | 7.3 / 8.1 / 11.9 ms; 316 req/s, p95 77 ms |
| holders, busiest ASA, latest | 2.6 / 3.5 / 6.0 ms; 835 req/s, p95 34 ms | 1.9 / 2.4 / 2.9 ms; 1,220 req/s, p95 19 ms |
| holders, busiest ARC-200, latest | 1.4 / 3.6 / 6.6 ms; 2,496 req/s, p95 10 ms | 1.2 / 1.4 / 1.5 ms; 2,815 req/s, p95 8 ms |
| token info | 0.5 / 0.7 / 0.7 ms; 7,731 req/s, p95 4 ms | 0.5 / 0.5 / 0.5 ms; 6,261 req/s, p95 4 ms |

## voi

Measured on 2026-12-03 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,006,464 to 25,106,463) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 1,716 rounds/s | 6,437 rounds/s |
| Effects written | 86,927 (1,492/s) | 86,927 (5,595/s) |
| Time for the range | 58.3 s | 15.5 s |
| Stored size | 5.1 MiB | 48.9 MiB |
| Per round | 0.05 KiB | 0.50 KiB |
| Per effect | 61 bytes | 588 bytes |

Block download is the same for both and not part of the table: 18 rounds/s from the public archival nodes (6,945 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 3.0 MiB, effects_by_token_bucket 1.8 MiB, effect_buckets_by_account_token 0.1 MiB, holdings_by_token 0.0 MiB, holdings_by_account 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 28.0 MiB, effects_by_token_bucket 20.0 MiB, holdings_by_token 0.2 MiB, accounts_touched_by_token 0.2 MiB, holdings_by_account 0.2 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 33 ARC-200 tokens, 6 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 83,497 | 176 | 209 |
| arc200:390001 |  | 880 | 24 | 29 |
| arc200:47138068 |  | 518 | 11 | 21 |
| arc200:300279 |  | 272 | 22 | 33 |
| arc200:395614 |  | 264 | 6 | 14 |
| asa:586896 |  | 216 | 1 | 2 |
| arc200:412682 |  | 214 | 7 | 15 |
| arc200:420069 |  | 134 | 11 | 19 |
| arc200:40153155 |  | 96 | 11 | 14 |
| arc200:410111 |  | 86 | 8 | 10 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.9 / 1.0 / 1.7 ms; 4,029 req/s, p95 8 ms | 0.6 / 0.8 / 1.0 ms; 4,266 req/s, p95 7 ms |
| account holdings | 1.3 / 1.5 / 2.2 ms; 2,447 req/s, p95 11 ms | 1.4 / 1.6 / 1.8 ms; 2,087 req/s, p95 12 ms |
| balance, latest | 2.2 / 2.5 / 3.7 ms; 1,847 req/s, p95 13 ms | 2.2 / 2.6 / 2.9 ms; 1,527 req/s, p95 15 ms |
| balance, past round | 2.2 / 2.8 / 3.3 ms; 1,879 req/s, p95 13 ms | 1.8 / 2.6 / 3.2 ms; 1,665 req/s, p95 14 ms |
| history, busiest account | 6.6 / 8.9 / 10.5 ms; 544 req/s, p95 63 ms | 5.3 / 7.5 / 8.9 ms; 554 req/s, p95 50 ms |
| history, typical account | 1.4 / 2.4 / 2.9 ms; 2,483 req/s, p95 11 ms | 1.5 / 2.6 / 3.1 ms; 2,041 req/s, p95 12 ms |
| holders, native, latest | 3.1 / 6.6 / 9.3 ms; 674 req/s, p95 40 ms | 2.1 / 2.8 / 3.2 ms; 1,250 req/s, p95 19 ms |
| holders, native, past round | 14.9 / 19.1 / 22.5 ms; 145 req/s, p95 134 ms | 7.0 / 7.6 / 7.7 ms; 330 req/s, p95 71 ms |
| holders, busiest ASA, latest | 1.4 / 1.7 / 2.3 ms; 2,578 req/s, p95 10 ms | 1.1 / 1.2 / 1.3 ms; 3,010 req/s, p95 7 ms |
| holders, busiest ARC-200, latest | 1.7 / 2.5 / 2.8 ms; 1,591 req/s, p95 17 ms | 1.4 / 1.9 / 2.2 ms; 2,131 req/s, p95 11 ms |
| token info | 0.5 / 0.6 / 0.7 ms; 7,427 req/s, p95 4 ms | 0.4 / 0.5 / 0.5 ms; 6,425 req/s, p95 4 ms |

