# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-18 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 67,982,064 to 67,992,063) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 203 rounds/s | 263 rounds/s |
| Effects written | 668,615 (13,603/s) | 668,615 (17,618/s) |
| Time for the range | 49.2 s | 38.0 s |
| Stored size | 113.4 MiB | 451.1 MiB |
| Per round | 11.61 KiB | 46.19 KiB |
| Per effect | 175 bytes | 694 bytes |
| If all 66 M MainNet rounds were like these | 0.7 TiB | 2.8 TiB |

Block download is the same for both and not part of the table: 311 rounds/s from the public archival nodes (182,770 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 56.7 MiB, effects_by_token_bucket 44.1 MiB, effect_buckets_by_account_token 4.8 MiB, holdings_by_token 2.4 MiB, accounts_touched_by_token 2.4 MiB
- PostgreSQL 17.12: effects_by_account_token 239.2 MiB, effects_by_token_bucket 178.6 MiB, holdings_by_token 10.3 MiB, accounts_touched_by_token 10.3 MiB, holdings_by_account 9.4 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 8,621 ASAs. 3,994 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 462,608 | 5,769 | 14,622 |
| asa:31566704 |  | 46,184 | 482 | 6,663 |
| asa:127746157 |  | 34,387 | 0 | 1 |
| asa:849191641 |  | 21,873 | 1,351 | 5,061 |
| asa:127745593 |  | 19,501 | 0 | 1 |
| asa:3145863799 |  | 14,292 | 4,950 | 4,973 |
| asa:127746786 |  | 11,590 | 0 | 1 |
| asa:3737581431 |  | 4,800 | 24 | 24 |
| asa:1284444444 |  | 4,377 | 14 | 22 |
| asa:2726252423 |  | 2,877 | 43 | 69 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.8 / 1.2 / 2.3 ms; 4,571 req/s, p95 7 ms | 0.6 / 0.8 / 0.9 ms; 4,135 req/s, p95 7 ms |
| account holdings | 1.3 / 2.0 / 2.9 ms; 2,868 req/s, p95 10 ms | 1.5 / 1.7 / 2.3 ms; 2,203 req/s, p95 11 ms |
| balance, latest | 2.0 / 3.2 / 4.1 ms; 2,486 req/s, p95 11 ms | 2.1 / 2.7 / 3.1 ms; 1,456 req/s, p95 16 ms |
| balance, past round | 1.8 / 2.3 / 3.5 ms; 2,465 req/s, p95 10 ms | 1.7 / 2.3 / 2.8 ms; 1,662 req/s, p95 14 ms |
| history, busiest account | 5.3 / 7.2 / 8.0 ms; 699 req/s, p95 47 ms | 5.2 / 7.2 / 8.9 ms; 586 req/s, p95 49 ms |
| history, typical account | 1.2 / 2.0 / 2.9 ms; 3,666 req/s, p95 8 ms | 1.4 / 1.8 / 2.0 ms; 2,349 req/s, p95 10 ms |
| holders, native, latest | 6.1 / 8.5 / 9.7 ms; 599 req/s, p95 36 ms | 2.1 / 3.0 / 4.2 ms; 1,223 req/s, p95 20 ms |
| holders, native, past round | 15.7 / 18.6 / 22.4 ms; 144 req/s, p95 139 ms | 7.3 / 8.0 / 8.9 ms; 323 req/s, p95 77 ms |
| holders, busiest ASA, latest | 29.8 / 36.0 / 41.1 ms; 169 req/s, p95 112 ms | 2.2 / 3.1 / 3.8 ms; 1,042 req/s, p95 22 ms |
| token info | 0.4 / 0.6 / 0.7 ms; 10,852 req/s, p95 3 ms | 0.5 / 0.6 / 0.7 ms; 6,306 req/s, p95 4 ms |

## voi

Measured on 2026-12-18 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,491,890 to 25,591,889) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 1,573 rounds/s | 5,429 rounds/s |
| Effects written | 153,123 (2,409/s) | 153,123 (8,314/s) |
| Time for the range | 63.6 s | 18.4 s |
| Stored size | 8.4 MiB | 82.1 MiB |
| Per round | 0.09 KiB | 0.84 KiB |
| Per effect | 58 bytes | 562 bytes |

Block download is the same for both and not part of the table: 56 rounds/s from the public archival nodes (9,960 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 4.9 MiB, effects_by_token_bucket 3.4 MiB, effect_buckets_by_account_token 0.0 MiB, holdings_by_account 0.0 MiB, holdings_by_token 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 46.4 MiB, effects_by_token_bucket 35.1 MiB, holdings_by_token 0.1 MiB, accounts_touched_by_token 0.1 MiB, holdings_by_account 0.1 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 26 ARC-200 tokens, 4 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 151,784 | 130 | 160 |
| arc200:390001 |  | 316 | 2 | 19 |
| asa:586896 |  | 252 | 1 | 2 |
| arc200:47138068 |  | 168 | 12 | 14 |
| arc200:300279 |  | 84 | 15 | 20 |
| arc200:404004 |  | 54 | 10 | 11 |
| arc200:411311 |  | 54 | 10 | 11 |
| arc200:416000 |  | 54 | 10 | 11 |
| arc200:420019 |  | 54 | 10 | 11 |
| arc200:395614 |  | 48 | 8 | 11 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.7 / 1.0 / 1.2 ms; 6,043 req/s, p95 6 ms | 0.6 / 0.8 / 1.0 ms; 4,168 req/s, p95 6 ms |
| account holdings | 1.1 / 1.5 / 2.0 ms; 3,486 req/s, p95 8 ms | 1.3 / 1.6 / 2.1 ms; 2,039 req/s, p95 12 ms |
| balance, latest | 1.8 / 2.4 / 3.1 ms; 2,723 req/s, p95 9 ms | 1.9 / 2.4 / 2.6 ms; 1,485 req/s, p95 16 ms |
| balance, past round | 1.8 / 2.3 / 2.6 ms; 2,518 req/s, p95 10 ms | 1.7 / 2.2 / 2.5 ms; 1,685 req/s, p95 14 ms |
| history, busiest account | 5.3 / 6.7 / 7.2 ms; 812 req/s, p95 45 ms | 5.0 / 7.8 / 9.1 ms; 554 req/s, p95 52 ms |
| history, typical account | 1.5 / 2.7 / 4.2 ms; 2,189 req/s, p95 14 ms | 1.6 / 2.8 / 3.3 ms; 1,708 req/s, p95 14 ms |
| holders, native, latest | 2.3 / 3.4 / 5.0 ms; 1,194 req/s, p95 22 ms | 2.0 / 2.7 / 3.8 ms; 1,258 req/s, p95 19 ms |
| holders, native, past round | 6.8 / 10.8 / 13.3 ms; 235 req/s, p95 87 ms | 7.3 / 7.9 / 8.4 ms; 322 req/s, p95 75 ms |
| holders, busiest ASA, latest | 1.1 / 1.4 / 1.8 ms; 4,079 req/s, p95 6 ms | 1.1 / 1.2 / 2.0 ms; 3,080 req/s, p95 7 ms |
| holders, busiest ARC-200, latest | 1.1 / 1.5 / 1.7 ms; 3,528 req/s, p95 7 ms | 1.2 / 1.4 / 1.5 ms; 2,842 req/s, p95 8 ms |
| token info | 0.4 / 0.5 / 0.6 ms; 13,249 req/s, p95 2 ms | 0.4 / 0.5 / 0.5 ms; 6,695 req/s, p95 4 ms |

