# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2027-01-02 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 68,442,707 to 68,452,706) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 149 rounds/s | 262 rounds/s |
| Effects written | 723,286 (10,775/s) | 723,286 (18,946/s) |
| Time for the range | 67.1 s | 38.2 s |
| Stored size | 126.3 MiB | 492.7 MiB |
| Per round | 12.93 KiB | 50.45 KiB |
| Per effect | 179 bytes | 697 bytes |
| If all 66 M MainNet rounds were like these | 0.8 TiB | 3.1 TiB |

Block download is the same for both and not part of the table: 213 rounds/s from the public archival nodes (196,177 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 62.5 MiB, effects_by_token_bucket 48.8 MiB, effect_buckets_by_account_token 5.6 MiB, holdings_by_token 2.9 MiB, accounts_touched_by_token 2.8 MiB
- PostgreSQL 17.12: effects_by_account_token 259.0 MiB, effects_by_token_bucket 194.0 MiB, holdings_by_token 12.0 MiB, accounts_touched_by_token 11.9 MiB, holdings_by_account 11.1 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 4 ARC-200 tokens, 11,516 ASAs. 6,624 of those ASAs were created inside the range, 1 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 498,736 | 6,342 | 18,040 |
| asa:31566704 |  | 51,536 | 416 | 8,651 |
| asa:849191641 |  | 36,286 | 2,452 | 7,756 |
| asa:127746157 |  | 31,298 | 0 | 1 |
| asa:127745593 |  | 23,617 | 0 | 1 |
| asa:127746786 |  | 11,441 | 0 | 1 |
| asa:3737581431 |  | 4,790 | 24 | 24 |
| asa:1284444444 |  | 4,394 | 15 | 37 |
| asa:386192725 |  | 2,802 | 152 | 200 |
| asa:3203964481 |  | 2,658 | 48 | 102 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.2 / 2.1 / 3.5 ms; 4,177 req/s, p95 8 ms | 0.5 / 0.7 / 0.7 ms; 5,158 req/s, p95 6 ms |
| account holdings | 1.6 / 2.7 / 3.3 ms; 2,418 req/s, p95 12 ms | 1.4 / 1.8 / 3.0 ms; 2,332 req/s, p95 10 ms |
| balance, latest | 2.7 / 3.8 / 4.7 ms; 2,029 req/s, p95 12 ms | 2.1 / 2.7 / 3.1 ms; 1,543 req/s, p95 16 ms |
| balance, past round | 2.2 / 2.6 / 3.3 ms; 2,237 req/s, p95 11 ms | 1.7 / 2.3 / 2.8 ms; 1,721 req/s, p95 14 ms |
| history, busiest account | 6.3 / 8.5 / 11.1 ms; 578 req/s, p95 64 ms | 3.7 / 6.2 / 7.3 ms; 970 req/s, p95 26 ms |
| history, typical account | 1.5 / 1.9 / 2.2 ms; 4,275 req/s, p95 6 ms | 1.4 / 1.7 / 2.1 ms; 2,153 req/s, p95 11 ms |
| holders, native, latest | 7.6 / 8.9 / 9.8 ms; 585 req/s, p95 35 ms | 2.2 / 3.2 / 5.9 ms; 1,359 req/s, p95 19 ms |
| holders, native, past round | 17.0 / 20.7 / 24.6 ms; 134 req/s, p95 141 ms | 6.6 / 7.5 / 11.1 ms; 351 req/s, p95 71 ms |
| holders, busiest ASA, latest | 62.8 / 71.1 / 84.3 ms; 93 req/s, p95 192 ms | 2.1 / 2.6 / 3.8 ms; 1,070 req/s, p95 22 ms |
| holders, busiest ARC-200, latest | 1.7 / 2.6 / 3.8 ms; 2,871 req/s, p95 9 ms | 1.0 / 1.4 / 1.9 ms; 3,548 req/s, p95 7 ms |
| token info | 0.6 / 0.7 / 0.8 ms; 9,984 req/s, p95 3 ms | 0.4 / 0.5 / 0.5 ms; 7,707 req/s, p95 4 ms |

## voi

Measured on 2027-01-02 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,965,765 to 26,065,764) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 1,252 rounds/s | 6,678 rounds/s |
| Effects written | 153,994 (1,928/s) | 153,994 (10,284/s) |
| Time for the range | 79.9 s | 15.0 s |
| Stored size | 9.1 MiB | 86.6 MiB |
| Per round | 0.09 KiB | 0.89 KiB |
| Per effect | 62 bytes | 589 bytes |

Block download is the same for both and not part of the table: 49 rounds/s from the public archival nodes (9,272 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 5.4 MiB, effects_by_token_bucket 3.5 MiB, effect_buckets_by_account_token 0.1 MiB, holdings_by_token 0.0 MiB, holdings_by_account 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 50.4 MiB, effects_by_token_bucket 35.4 MiB, holdings_by_token 0.2 MiB, accounts_touched_by_token 0.2 MiB, holdings_by_account 0.2 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 51 ARC-200 tokens, 7 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 148,527 | 192 | 237 |
| arc200:51438816 |  | 1,319 | 16 | 19 |
| arc200:390001 |  | 920 | 12 | 25 |
| asa:586896 |  | 866 | 1 | 2 |
| arc200:420069 |  | 524 | 16 | 19 |
| arc200:410111 |  | 300 | 7 | 23 |
| arc200:410419 |  | 146 | 8 | 11 |
| arc200:47138068 |  | 128 | 9 | 13 |
| arc200:300279 |  | 118 | 15 | 19 |
| arc200:404004 |  | 118 | 14 | 17 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.1 / 1.6 / 1.9 ms; 4,544 req/s, p95 8 ms | 0.5 / 0.6 / 0.9 ms; 5,347 req/s, p95 5 ms |
| account holdings | 1.4 / 1.8 / 2.3 ms; 2,610 req/s, p95 11 ms | 1.2 / 1.6 / 2.5 ms; 2,763 req/s, p95 9 ms |
| balance, latest | 2.3 / 2.8 / 3.0 ms; 2,095 req/s, p95 12 ms | 1.8 / 2.4 / 4.1 ms; 1,808 req/s, p95 13 ms |
| balance, past round | 2.3 / 2.7 / 3.2 ms; 1,963 req/s, p95 14 ms | 1.5 / 2.1 / 2.4 ms; 1,876 req/s, p95 13 ms |
| history, busiest account | 6.6 / 8.5 / 10.2 ms; 648 req/s, p95 56 ms | 5.1 / 6.6 / 7.1 ms; 719 req/s, p95 43 ms |
| history, typical account | 1.7 / 2.8 / 3.2 ms; 2,155 req/s, p95 14 ms | 1.5 / 2.7 / 2.9 ms; 1,628 req/s, p95 15 ms |
| holders, native, latest | 3.2 / 4.3 / 5.9 ms; 913 req/s, p95 27 ms | 1.8 / 2.7 / 3.0 ms; 1,297 req/s, p95 20 ms |
| holders, native, past round | 10.7 / 13.6 / 16.2 ms; 157 req/s, p95 125 ms | 6.3 / 6.7 / 7.3 ms; 363 req/s, p95 68 ms |
| holders, busiest ASA, latest | 1.4 / 1.6 / 1.7 ms; 2,978 req/s, p95 9 ms | 0.9 / 1.0 / 1.1 ms; 3,861 req/s, p95 6 ms |
| holders, busiest ARC-200, latest | 1.7 / 2.3 / 2.7 ms; 2,157 req/s, p95 12 ms | 1.0 / 1.4 / 1.7 ms; 2,845 req/s, p95 9 ms |
| token info | 0.5 / 0.7 / 0.8 ms; 10,097 req/s, p95 3 ms | 0.3 / 0.4 / 0.4 ms; 8,349 req/s, p95 3 ms |

