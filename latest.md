# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-10 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 67,746,921 to 67,756,920) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 82 rounds/s | 242 rounds/s |
| Effects written | 916,038 (7,471/s) | 916,038 (22,208/s) |
| Time for the range | 122.6 s | 41.2 s |
| Stored size | 156.1 MiB | 616.5 MiB |
| Per round | 15.98 KiB | 63.13 KiB |
| Per effect | 175 bytes | 691 bytes |
| If all 66 M MainNet rounds were like these | 1.0 TiB | 3.9 TiB |

Block download is the same for both and not part of the table: 275 rounds/s from the public archival nodes (236,288 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 78.9 MiB, effects_by_token_bucket 59.9 MiB, effect_buckets_by_account_token 6.8 MiB, holdings_by_account 3.5 MiB, holdings_by_token 3.2 MiB
- PostgreSQL 17.12: effects_by_account_token 327.3 MiB, effects_by_token_bucket 246.3 MiB, holdings_by_token 14.1 MiB, accounts_touched_by_token 14.1 MiB, holdings_by_account 12.7 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 4,136 ASAs. 2,605 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 613,154 | 6,247 | 19,474 |
| asa:849191641 |  | 66,470 | 8,539 | 16,042 |
| asa:3145862805 |  | 65,055 | 10,856 | 10,857 |
| asa:31566704 |  | 48,097 | 401 | 4,971 |
| asa:127746157 |  | 36,140 | 0 | 1 |
| asa:127745593 |  | 19,022 | 0 | 1 |
| asa:127746786 |  | 10,917 | 0 | 1 |
| asa:1284444444 |  | 5,475 | 15 | 26 |
| asa:3737581431 |  | 4,800 | 23 | 24 |
| asa:3203964481 |  | 2,713 | 46 | 72 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.5 / 3.0 / 4.0 ms; 3,111 req/s, p95 10 ms | 0.8 / 0.9 / 1.1 ms; 3,908 req/s, p95 8 ms |
| account holdings | 1.9 / 3.3 / 4.2 ms; 1,747 req/s, p95 16 ms | 1.7 / 2.4 / 3.0 ms; 1,798 req/s, p95 13 ms |
| balance, latest | 3.1 / 4.5 / 6.2 ms; 1,393 req/s, p95 18 ms | 2.5 / 3.3 / 3.9 ms; 1,243 req/s, p95 20 ms |
| balance, past round | 2.7 / 3.1 / 3.4 ms; 1,429 req/s, p95 18 ms | 2.0 / 2.9 / 3.5 ms; 1,514 req/s, p95 16 ms |
| history, busiest account | 8.5 / 18.2 / 22.6 ms; 556 req/s, p95 60 ms | 4.7 / 6.6 / 7.5 ms; 733 req/s, p95 34 ms |
| history, typical account | 1.7 / 1.9 / 2.3 ms; 2,503 req/s, p95 11 ms | 2.0 / 2.4 / 2.8 ms; 1,755 req/s, p95 14 ms |
| holders, native, latest | 13.4 / 16.4 / 20.8 ms; 289 req/s, p95 77 ms | 2.6 / 4.0 / 5.6 ms; 1,004 req/s, p95 22 ms |
| holders, native, past round | 43.4 / 55.5 / 64.1 ms; 52 req/s, p95 391 ms | 7.8 / 9.0 / 10.6 ms; 278 req/s, p95 84 ms |
| holders, busiest ASA, latest | 9.3 / 13.0 / 16.8 ms; 379 req/s, p95 57 ms | 2.4 / 3.1 / 3.3 ms; 1,057 req/s, p95 21 ms |
| token info | 0.7 / 0.9 / 0.9 ms; 6,059 req/s, p95 5 ms | 0.6 / 0.7 / 0.8 ms; 4,882 req/s, p95 6 ms |

## voi

Measured on 2026-12-10 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,250,187 to 25,350,186) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 1,250 rounds/s | 6,856 rounds/s |
| Effects written | 83,457 (1,043/s) | 83,457 (5,722/s) |
| Time for the range | 80.0 s | 14.6 s |
| Stored size | 3.8 MiB | 45.5 MiB |
| Per round | 0.04 KiB | 0.47 KiB |
| Per effect | 48 bytes | 572 bytes |

Block download is the same for both and not part of the table: 63 rounds/s from the public archival nodes (2,001 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 2.3 MiB, effects_by_token_bucket 1.4 MiB, effect_buckets_by_account_token 0.0 MiB, holdings_by_account 0.0 MiB, holdings_by_token 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 26.1 MiB, effects_by_token_bucket 18.8 MiB, holdings_by_token 0.1 MiB, accounts_touched_by_token 0.1 MiB, holdings_by_account 0.1 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 14 ARC-200 tokens, 3 ASAs. 2 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 82,645 | 190 | 224 |
| asa:586896 |  | 456 | 1 | 2 |
| arc200:300279 |  | 60 | 16 | 17 |
| arc200:404004 |  | 60 | 16 | 17 |
| arc200:411311 |  | 60 | 16 | 17 |
| arc200:416000 |  | 60 | 16 | 17 |
| arc200:420019 |  | 60 | 16 | 17 |
| arc200:420069 |  | 16 | 3 | 5 |
| arc200:390001 |  | 12 | 3 | 5 |
| arc200:770561 |  | 6 | 1 | 3 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.0 / 1.5 / 2.3 ms; 2,766 req/s, p95 11 ms | 0.7 / 0.9 / 1.1 ms; 3,576 req/s, p95 8 ms |
| account holdings | 1.7 / 2.1 / 2.9 ms; 1,854 req/s, p95 15 ms | 1.7 / 2.0 / 2.2 ms; 1,962 req/s, p95 12 ms |
| balance, latest | 2.9 / 3.5 / 4.0 ms; 1,387 req/s, p95 17 ms | 2.5 / 3.1 / 3.5 ms; 1,317 req/s, p95 18 ms |
| balance, past round | 2.8 / 3.5 / 4.1 ms; 1,349 req/s, p95 18 ms | 2.1 / 2.8 / 3.3 ms; 1,428 req/s, p95 17 ms |
| history, busiest account | 9.0 / 11.7 / 12.4 ms; 440 req/s, p95 96 ms | 6.8 / 10.5 / 11.8 ms; 538 req/s, p95 61 ms |
| history, typical account | 1.8 / 3.1 / 3.7 ms; 1,899 req/s, p95 15 ms | 1.5 / 2.9 / 3.2 ms; 1,766 req/s, p95 14 ms |
| holders, native, latest | 3.9 / 6.4 / 10.4 ms; 587 req/s, p95 49 ms | 2.5 / 3.7 / 4.6 ms; 1,060 req/s, p95 22 ms |
| holders, native, past round | 17.7 / 22.6 / 27.1 ms; 94 req/s, p95 204 ms | 7.6 / 8.4 / 10.1 ms; 286 req/s, p95 80 ms |
| holders, busiest ASA, latest | 2.4 / 3.7 / 4.4 ms; 1,551 req/s, p95 17 ms | 1.3 / 1.4 / 1.5 ms; 2,740 req/s, p95 8 ms |
| holders, busiest ARC-200, latest | 2.4 / 2.9 / 3.7 ms; 1,246 req/s, p95 21 ms | 1.5 / 1.9 / 2.2 ms; 2,031 req/s, p95 11 ms |
| token info | 0.7 / 0.8 / 0.9 ms; 5,554 req/s, p95 5 ms | 0.5 / 0.6 / 0.7 ms; 5,816 req/s, p95 5 ms |

