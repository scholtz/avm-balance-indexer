# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-16 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 67,927,096 to 67,937,095) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 147 rounds/s | 184 rounds/s |
| Effects written | 851,581 (12,501/s) | 851,581 (15,704/s) |
| Time for the range | 68.1 s | 54.2 s |
| Stored size | 153.8 MiB | 581.0 MiB |
| Per round | 15.74 KiB | 59.49 KiB |
| Per effect | 184 bytes | 697 bytes |
| If all 66 M MainNet rounds were like these | 1.0 TiB | 3.7 TiB |

Block download is the same for both and not part of the table: 306 rounds/s from the public archival nodes (233,001 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 75.9 MiB, effects_by_token_bucket 59.1 MiB, effect_buckets_by_account_token 7.1 MiB, holdings_by_token 3.5 MiB, accounts_touched_by_token 3.5 MiB
- PostgreSQL 17.12: effects_by_account_token 303.7 MiB, effects_by_token_bucket 229.3 MiB, holdings_by_token 14.9 MiB, accounts_touched_by_token 14.9 MiB, holdings_by_account 13.5 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 10,695 ASAs. 7,233 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 574,274 | 12,423 | 25,136 |
| asa:849191641 |  | 91,191 | 5,691 | 14,122 |
| asa:31566704 |  | 36,295 | 247 | 6,119 |
| asa:127746157 |  | 35,117 | 0 | 1 |
| asa:127745593 |  | 19,760 | 0 | 1 |
| asa:3145863799 |  | 16,179 | 5,741 | 5,742 |
| asa:127746786 |  | 10,614 | 0 | 1 |
| asa:3737581431 |  | 4,800 | 22 | 24 |
| asa:1284444444 |  | 4,292 | 12 | 29 |
| asa:2726252423 |  | 2,866 | 24 | 57 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.9 / 2.1 / 3.9 ms; 5,210 req/s, p95 7 ms | 0.8 / 1.2 / 1.4 ms; 3,681 req/s, p95 8 ms |
| account holdings | 1.3 / 2.1 / 3.0 ms; 2,358 req/s, p95 14 ms | 1.8 / 2.1 / 2.3 ms; 1,844 req/s, p95 14 ms |
| balance, latest | 2.0 / 3.0 / 4.1 ms; 1,826 req/s, p95 18 ms | 2.7 / 3.3 / 3.9 ms; 1,232 req/s, p95 21 ms |
| balance, past round | 1.9 / 2.3 / 2.6 ms; 2,165 req/s, p95 11 ms | 2.2 / 3.0 / 3.3 ms; 1,419 req/s, p95 18 ms |
| history, busiest account | 6.6 / 10.2 / 12.4 ms; 704 req/s, p95 51 ms | 6.3 / 9.4 / 10.1 ms; 508 req/s, p95 60 ms |
| history, typical account | 1.3 / 1.5 / 2.3 ms; 3,597 req/s, p95 8 ms | 1.6 / 2.0 / 2.2 ms; 2,064 req/s, p95 11 ms |
| holders, native, latest | 5.1 / 7.6 / 11.2 ms; 686 req/s, p95 32 ms | 2.5 / 3.3 / 3.9 ms; 1,058 req/s, p95 22 ms |
| holders, native, past round | 17.1 / 20.7 / 26.4 ms; 134 req/s, p95 152 ms | 7.6 / 8.4 / 9.5 ms; 313 req/s, p95 77 ms |
| holders, busiest ASA, latest | 5.5 / 6.4 / 8.5 ms; 569 req/s, p95 42 ms | 2.3 / 2.9 / 3.1 ms; 1,090 req/s, p95 20 ms |
| token info | 0.4 / 0.5 / 0.6 ms; 10,602 req/s, p95 3 ms | 0.6 / 0.7 / 1.4 ms; 5,585 req/s, p95 5 ms |

## voi

Measured on 2026-12-16 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,435,761 to 25,535,760) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 1,451 rounds/s | 4,777 rounds/s |
| Effects written | 152,973 (2,220/s) | 152,973 (7,307/s) |
| Time for the range | 68.9 s | 20.9 s |
| Stored size | 8.4 MiB | 82.1 MiB |
| Per round | 0.09 KiB | 0.84 KiB |
| Per effect | 58 bytes | 562 bytes |

Block download is the same for both and not part of the table: 57 rounds/s from the public archival nodes (9,897 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 4.9 MiB, effects_by_token_bucket 3.4 MiB, effect_buckets_by_account_token 0.0 MiB, holdings_by_account 0.0 MiB, holdings_by_token 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 46.3 MiB, effects_by_token_bucket 35.0 MiB, holdings_by_token 0.2 MiB, accounts_touched_by_token 0.2 MiB, holdings_by_account 0.2 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 26 ARC-200 tokens, 3 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 151,516 | 140 | 165 |
| asa:586896 |  | 364 | 1 | 2 |
| arc200:390001 |  | 320 | 2 | 19 |
| arc200:47138068 |  | 168 | 12 | 14 |
| arc200:300279 |  | 82 | 15 | 20 |
| arc200:404004 |  | 52 | 10 | 11 |
| arc200:411311 |  | 52 | 10 | 11 |
| arc200:416000 |  | 52 | 10 | 11 |
| arc200:420019 |  | 52 | 10 | 11 |
| arc200:420069 |  | 52 | 4 | 10 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.8 / 1.0 / 1.7 ms; 4,677 req/s, p95 8 ms | 0.8 / 1.0 / 1.1 ms; 4,107 req/s, p95 7 ms |
| account holdings | 1.2 / 1.5 / 1.8 ms; 2,703 req/s, p95 11 ms | 1.8 / 2.4 / 3.4 ms; 1,802 req/s, p95 14 ms |
| balance, latest | 1.9 / 2.4 / 3.3 ms; 2,359 req/s, p95 10 ms | 2.6 / 3.1 / 3.5 ms; 1,294 req/s, p95 19 ms |
| balance, past round | 1.9 / 2.8 / 3.7 ms; 2,190 req/s, p95 12 ms | 2.1 / 2.6 / 3.1 ms; 1,450 req/s, p95 16 ms |
| history, busiest account | 4.8 / 8.0 / 9.4 ms; 484 req/s, p95 68 ms | 4.9 / 6.4 / 7.1 ms; 702 req/s, p95 36 ms |
| history, typical account | 1.8 / 4.4 / 5.3 ms; 2,166 req/s, p95 14 ms | 2.0 / 3.4 / 3.9 ms; 1,269 req/s, p95 19 ms |
| holders, native, latest | 2.8 / 5.0 / 7.1 ms; 877 req/s, p95 29 ms | 2.9 / 4.4 / 5.7 ms; 1,107 req/s, p95 21 ms |
| holders, native, past round | 8.6 / 11.2 / 13.8 ms; 179 req/s, p95 116 ms | 7.8 / 8.7 / 9.1 ms; 302 req/s, p95 78 ms |
| holders, busiest ASA, latest | 1.2 / 1.6 / 2.2 ms; 3,183 req/s, p95 9 ms | 1.3 / 1.4 / 1.5 ms; 2,816 req/s, p95 8 ms |
| holders, busiest ARC-200, latest | 1.3 / 1.6 / 2.4 ms; 2,688 req/s, p95 11 ms | 1.4 / 1.6 / 2.2 ms; 2,545 req/s, p95 9 ms |
| token info | 0.5 / 0.6 / 1.0 ms; 11,888 req/s, p95 2 ms | 0.5 / 0.6 / 0.6 ms; 5,416 req/s, p95 5 ms |

