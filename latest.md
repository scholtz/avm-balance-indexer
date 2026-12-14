# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-14 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 67,870,569 to 67,880,568) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 92 rounds/s | 222 rounds/s |
| Effects written | 819,918 (7,519/s) | 819,918 (18,221/s) |
| Time for the range | 109.0 s | 45.0 s |
| Stored size | 135.0 MiB | 546.0 MiB |
| Per round | 13.83 KiB | 55.91 KiB |
| Per effect | 169 bytes | 685 bytes |
| If all 66 M MainNet rounds were like these | 0.8 TiB | 3.4 TiB |

Block download is the same for both and not part of the table: 284 rounds/s from the public archival nodes (213,026 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 69.5 MiB, effects_by_token_bucket 53.0 MiB, effect_buckets_by_account_token 5.0 MiB, holdings_by_account 2.6 MiB, holdings_by_token 2.3 MiB
- PostgreSQL 17.12: effects_by_account_token 293.2 MiB, effects_by_token_bucket 220.0 MiB, holdings_by_token 10.9 MiB, accounts_touched_by_token 10.9 MiB, holdings_by_account 9.9 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 1,994 ASAs. 1,070 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 546,532 | 5,044 | 15,001 |
| asa:3145862805 |  | 69,523 | 11,691 | 11,692 |
| asa:31566704 |  | 44,259 | 418 | 2,835 |
| asa:127746157 |  | 34,226 | 0 | 1 |
| asa:849191641 |  | 28,913 | 2,417 | 7,002 |
| asa:127745593 |  | 20,609 | 0 | 1 |
| asa:127746786 |  | 10,326 | 0 | 1 |
| asa:1284444444 |  | 5,412 | 17 | 30 |
| asa:3737581431 |  | 4,800 | 24 | 24 |
| asa:2726252423 |  | 3,044 | 26 | 58 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.1 / 2.1 / 2.7 ms; 2,481 req/s, p95 14 ms | 0.8 / 1.0 / 1.3 ms; 3,062 req/s, p95 9 ms |
| account holdings | 2.0 / 4.3 / 5.8 ms; 1,733 req/s, p95 16 ms | 2.0 / 2.3 / 3.1 ms; 1,541 req/s, p95 15 ms |
| balance, latest | 3.4 / 6.6 / 8.8 ms; 1,249 req/s, p95 21 ms | 3.0 / 4.0 / 4.6 ms; 1,011 req/s, p95 25 ms |
| balance, past round | 2.8 / 3.2 / 3.6 ms; 1,383 req/s, p95 18 ms | 2.6 / 3.6 / 3.9 ms; 1,109 req/s, p95 21 ms |
| history, busiest account | 8.2 / 11.9 / 15.7 ms; 587 req/s, p95 54 ms | 7.4 / 10.6 / 13.2 ms; 618 req/s, p95 50 ms |
| history, typical account | 1.7 / 2.0 / 2.3 ms; 2,895 req/s, p95 8 ms | 1.9 / 2.5 / 2.8 ms; 1,649 req/s, p95 15 ms |
| holders, native, latest | 15.0 / 18.4 / 22.7 ms; 281 req/s, p95 73 ms | 3.2 / 4.4 / 5.8 ms; 861 req/s, p95 27 ms |
| holders, native, past round | 32.5 / 45.6 / 55.9 ms; 67 req/s, p95 284 ms | 9.7 / 10.9 / 12.7 ms; 233 req/s, p95 101 ms |
| holders, busiest ASA, latest | 4.1 / 5.3 / 7.8 ms; 592 req/s, p95 42 ms | 2.7 / 3.4 / 3.9 ms; 923 req/s, p95 25 ms |
| token info | 0.7 / 0.8 / 0.9 ms; 5,518 req/s, p95 5 ms | 0.6 / 0.8 / 0.9 ms; 4,452 req/s, p95 6 ms |

## voi

Measured on 2026-12-14 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,377,661 to 25,477,660) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 827 rounds/s | 4,392 rounds/s |
| Effects written | 127,815 (1,057/s) | 127,815 (5,614/s) |
| Time for the range | 120.9 s | 22.8 s |
| Stored size | 5.3 MiB | 66.9 MiB |
| Per round | 0.05 KiB | 0.68 KiB |
| Per effect | 44 bytes | 548 bytes |

Block download is the same for both and not part of the table: 57 rounds/s from the public archival nodes (1,659 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 3.3 MiB, effects_by_token_bucket 1.9 MiB, effect_buckets_by_account_token 0.0 MiB, holdings_by_account 0.0 MiB, holdings_by_token 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 37.7 MiB, effects_by_token_bucket 28.5 MiB, holdings_by_token 0.2 MiB, accounts_touched_by_token 0.2 MiB, holdings_by_account 0.1 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 11 ARC-200 tokens, 2 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 127,244 | 126 | 143 |
| asa:586896 |  | 282 | 1 | 2 |
| arc200:300279 |  | 52 | 10 | 11 |
| arc200:404004 |  | 50 | 11 | 13 |
| arc200:411311 |  | 46 | 9 | 10 |
| arc200:416000 |  | 46 | 9 | 10 |
| arc200:420019 |  | 46 | 9 | 10 |
| arc200:420069 |  | 16 | 2 | 3 |
| arc200:390001 |  | 12 | 1 | 4 |
| arc200:828295 |  | 8 | 1 | 4 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.1 / 1.5 / 2.1 ms; 2,958 req/s, p95 10 ms | 0.8 / 1.2 / 2.1 ms; 3,026 req/s, p95 9 ms |
| account holdings | 1.7 / 2.0 / 2.8 ms; 1,754 req/s, p95 17 ms | 1.9 / 2.2 / 2.5 ms; 1,584 req/s, p95 16 ms |
| balance, latest | 2.9 / 3.4 / 3.9 ms; 1,384 req/s, p95 18 ms | 2.9 / 3.6 / 3.9 ms; 1,072 req/s, p95 23 ms |
| balance, past round | 2.7 / 3.2 / 3.6 ms; 1,472 req/s, p95 16 ms | 2.4 / 3.0 / 3.3 ms; 1,141 req/s, p95 20 ms |
| history, busiest account | 9.0 / 12.5 / 16.2 ms; 501 req/s, p95 76 ms | 7.8 / 11.3 / 12.3 ms; 513 req/s, p95 66 ms |
| history, typical account | 2.0 / 3.5 / 3.8 ms; 1,044 req/s, p95 28 ms | 2.1 / 3.7 / 4.9 ms; 1,255 req/s, p95 19 ms |
| holders, native, latest | 3.6 / 5.4 / 9.5 ms; 647 req/s, p95 41 ms | 2.9 / 3.9 / 5.0 ms; 930 req/s, p95 25 ms |
| holders, native, past round | 13.6 / 19.7 / 22.6 ms; 113 req/s, p95 177 ms | 10.0 / 11.1 / 12.6 ms; 221 req/s, p95 110 ms |
| holders, busiest ASA, latest | 2.1 / 2.9 / 4.3 ms; 1,909 req/s, p95 13 ms | 1.7 / 2.1 / 2.8 ms; 2,087 req/s, p95 10 ms |
| holders, busiest ARC-200, latest | 2.2 / 2.7 / 3.2 ms; 1,447 req/s, p95 18 ms | 1.9 / 2.2 / 2.6 ms; 1,754 req/s, p95 12 ms |
| token info | 0.7 / 0.9 / 0.9 ms; 6,184 req/s, p95 5 ms | 0.6 / 0.8 / 0.8 ms; 4,538 req/s, p95 6 ms |

