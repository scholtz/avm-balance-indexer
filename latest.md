# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-06 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 67,616,846 to 67,626,845) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 89 rounds/s | 188 rounds/s |
| Effects written | 1,006,206 (8,951/s) | 1,006,206 (18,913/s) |
| Time for the range | 112.4 s | 53.2 s |
| Stored size | 173.2 MiB | 677.1 MiB |
| Per round | 17.74 KiB | 69.33 KiB |
| Per effect | 176 bytes | 690 bytes |
| If all 66 M MainNet rounds were like these | 1.1 TiB | 4.3 TiB |

Block download is the same for both and not part of the table: 304 rounds/s from the public archival nodes (257,109 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 88.5 MiB, effects_by_token_bucket 67.4 MiB, effect_buckets_by_account_token 6.6 MiB, holdings_by_token 3.3 MiB, accounts_touched_by_token 3.2 MiB
- PostgreSQL 17.12: effects_by_account_token 360.8 MiB, effects_by_token_bucket 270.7 MiB, holdings_by_token 14.3 MiB, accounts_touched_by_token 14.2 MiB, holdings_by_account 12.8 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 11,528 ASAs. 5,043 of those ASAs were created inside the range, 4 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 654,422 | 6,950 | 20,839 |
| asa:31566704 |  | 82,097 | 483 | 7,535 |
| asa:849191641 |  | 67,083 | 5,390 | 12,426 |
| asa:127746157 |  | 33,905 | 0 | 1 |
| asa:127745593 |  | 19,543 | 0 | 1 |
| asa:3145862805 |  | 19,268 | 2,537 | 2,538 |
| asa:127746786 |  | 12,114 | 0 | 1 |
| asa:971384592 |  | 5,800 | 42 | 60 |
| asa:386192725 |  | 5,303 | 70 | 121 |
| asa:971381860 |  | 5,029 | 45 | 67 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.2 / 3.7 / 5.9 ms; 3,890 req/s, p95 8 ms | 0.6 / 0.8 / 1.0 ms; 4,210 req/s, p95 7 ms |
| account holdings | 1.8 / 5.1 / 9.2 ms; 2,159 req/s, p95 14 ms | 1.4 / 2.0 / 2.7 ms; 2,075 req/s, p95 12 ms |
| balance, latest | 2.9 / 7.4 / 14.0 ms; 1,682 req/s, p95 16 ms | 2.3 / 2.8 / 3.2 ms; 1,406 req/s, p95 17 ms |
| balance, past round | 2.6 / 5.8 / 8.3 ms; 1,593 req/s, p95 16 ms | 1.7 / 2.5 / 2.8 ms; 1,666 req/s, p95 14 ms |
| history, busiest account | 7.0 / 12.0 / 15.5 ms; 693 req/s, p95 50 ms | 4.3 / 6.4 / 8.9 ms; 806 req/s, p95 31 ms |
| history, typical account | 1.6 / 4.6 / 11.4 ms; 3,371 req/s, p95 9 ms | 1.8 / 2.3 / 3.0 ms; 2,026 req/s, p95 12 ms |
| holders, native, latest | 11.0 / 24.4 / 40.2 ms; 382 req/s, p95 59 ms | 2.8 / 3.9 / 4.8 ms; 1,131 req/s, p95 21 ms |
| holders, native, past round | 33.0 / 52.3 / 63.8 ms; 87 req/s, p95 236 ms | 8.0 / 9.1 / 10.7 ms; 298 req/s, p95 78 ms |
| holders, busiest ASA, latest | 64.0 / 105.9 / 126.9 ms; 102 req/s, p95 191 ms | 2.9 / 3.5 / 3.9 ms; 951 req/s, p95 24 ms |
| token info | 0.6 / 2.3 / 3.4 ms; 8,661 req/s, p95 4 ms | 0.5 / 0.7 / 0.8 ms; 5,450 req/s, p95 5 ms |

## voi

Measured on 2026-12-06 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,115,987 to 25,215,986) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 1,285 rounds/s | 6,649 rounds/s |
| Effects written | 77,470 (996/s) | 77,470 (5,151/s) |
| Time for the range | 77.8 s | 15.0 s |
| Stored size | 3.7 MiB | 42.6 MiB |
| Per round | 0.04 KiB | 0.44 KiB |
| Per effect | 50 bytes | 576 bytes |

Block download is the same for both and not part of the table: 64 rounds/s from the public archival nodes (2,671 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 2.2 MiB, effects_by_token_bucket 1.4 MiB, effect_buckets_by_account_token 0.0 MiB, holdings_by_account 0.0 MiB, holdings_by_token 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 24.6 MiB, effects_by_token_bucket 17.4 MiB, holdings_by_token 0.1 MiB, accounts_touched_by_token 0.1 MiB, holdings_by_account 0.1 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 18 ARC-200 tokens, 4 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 76,330 | 121 | 147 |
| asa:586896 |  | 622 | 1 | 2 |
| arc200:390001 |  | 68 | 5 | 10 |
| arc200:300279 |  | 62 | 14 | 18 |
| arc200:404004 |  | 54 | 12 | 13 |
| arc200:411311 |  | 54 | 12 | 13 |
| arc200:416000 |  | 54 | 12 | 13 |
| arc200:420019 |  | 54 | 12 | 13 |
| arc200:420069 |  | 40 | 2 | 3 |
| arc200:47138068 |  | 38 | 2 | 7 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.1 / 2.8 / 5.7 ms; 4,795 req/s, p95 6 ms | 0.6 / 0.7 / 1.2 ms; 4,363 req/s, p95 6 ms |
| account holdings | 2.0 / 7.1 / 12.3 ms; 2,104 req/s, p95 14 ms | 1.4 / 1.7 / 1.9 ms; 2,133 req/s, p95 12 ms |
| balance, latest | 3.2 / 10.5 / 14.8 ms; 1,531 req/s, p95 17 ms | 2.2 / 2.7 / 3.1 ms; 1,509 req/s, p95 16 ms |
| balance, past round | 3.1 / 10.1 / 15.0 ms; 1,736 req/s, p95 15 ms | 1.9 / 2.5 / 3.2 ms; 1,496 req/s, p95 16 ms |
| history, busiest account | 5.5 / 11.6 / 15.8 ms; 878 req/s, p95 34 ms | 6.2 / 8.8 / 10.8 ms; 801 req/s, p95 34 ms |
| history, typical account | 2.8 / 9.3 / 15.2 ms; 1,861 req/s, p95 16 ms | 1.5 / 2.7 / 3.3 ms; 1,463 req/s, p95 17 ms |
| holders, native, latest | 5.0 / 13.4 / 26.9 ms; 663 req/s, p95 38 ms | 2.5 / 3.9 / 5.1 ms; 1,182 req/s, p95 19 ms |
| holders, native, past round | 16.6 / 30.9 / 43.9 ms; 145 req/s, p95 137 ms | 8.5 / 9.4 / 9.8 ms; 300 req/s, p95 78 ms |
| holders, busiest ASA, latest | 2.0 / 6.5 / 12.3 ms; 2,332 req/s, p95 13 ms | 1.2 / 1.3 / 1.3 ms; 2,902 req/s, p95 8 ms |
| holders, busiest ARC-200, latest | 2.0 / 5.1 / 6.3 ms; 2,109 req/s, p95 13 ms | 1.3 / 1.4 / 1.8 ms; 2,546 req/s, p95 9 ms |
| token info | 0.7 / 2.0 / 3.3 ms; 7,813 req/s, p95 4 ms | 0.5 / 0.5 / 0.5 ms; 5,939 req/s, p95 5 ms |

