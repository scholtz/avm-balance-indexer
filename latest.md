# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-15 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 67,906,810 to 67,916,809) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 97 rounds/s | 171 rounds/s |
| Effects written | 1,201,545 (11,647/s) | 1,201,545 (20,582/s) |
| Time for the range | 103.2 s | 58.4 s |
| Stored size | 218.0 MiB | 825.4 MiB |
| Per round | 22.32 KiB | 84.52 KiB |
| Per effect | 188 bytes | 711 bytes |
| If all 66 M MainNet rounds were like these | 1.4 TiB | 5.2 TiB |

Block download is the same for both and not part of the table: 288 rounds/s from the public archival nodes (315,388 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 108.4 MiB, effects_by_token_bucket 78.6 MiB, effect_buckets_by_account_token 13.0 MiB, holdings_by_account 6.0 MiB, accounts_touched_by_token 5.8 MiB
- PostgreSQL 17.12: effects_by_account_token 423.9 MiB, effects_by_token_bucket 321.4 MiB, holdings_by_token 27.1 MiB, accounts_touched_by_token 27.0 MiB, holdings_by_account 24.4 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 3,444 ASAs. 1,999 of those ASAs were created inside the range, 2 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 846,944 | 45,957 | 56,187 |
| asa:31566704 |  | 83,383 | 605 | 22,131 |
| asa:3145863799 |  | 81,096 | 27,717 | 27,719 |
| asa:127746157 |  | 33,702 | 0 | 1 |
| asa:849191641 |  | 29,207 | 1,447 | 5,572 |
| asa:127745593 |  | 20,568 | 0 | 1 |
| asa:127746786 |  | 10,851 | 0 | 1 |
| asa:3737581431 |  | 4,800 | 24 | 24 |
| asa:1284444444 |  | 4,544 | 30 | 51 |
| asa:2317534335 |  | 3,875 | 217 | 230 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.9 / 1.1 / 1.8 ms; 3,703 req/s, p95 9 ms | 0.8 / 1.0 / 1.7 ms; 3,275 req/s, p95 8 ms |
| account holdings | 1.7 / 3.4 / 5.1 ms; 2,294 req/s, p95 12 ms | 1.8 / 2.1 / 3.7 ms; 1,638 req/s, p95 15 ms |
| balance, latest | 2.5 / 4.9 / 6.2 ms; 1,768 req/s, p95 14 ms | 2.8 / 3.8 / 4.4 ms; 971 req/s, p95 28 ms |
| balance, past round | 2.2 / 2.6 / 3.3 ms; 1,847 req/s, p95 13 ms | 2.2 / 2.9 / 3.5 ms; 1,231 req/s, p95 19 ms |
| history, busiest account | 6.6 / 10.4 / 18.2 ms; 580 req/s, p95 63 ms | 7.2 / 10.3 / 11.5 ms; 536 req/s, p95 58 ms |
| history, typical account | 1.3 / 1.5 / 1.9 ms; 3,628 req/s, p95 8 ms | 1.8 / 2.3 / 2.6 ms; 1,779 req/s, p95 14 ms |
| holders, native, latest | 3.6 / 7.1 / 12.7 ms; 646 req/s, p95 41 ms | 2.5 / 3.4 / 4.4 ms; 989 req/s, p95 23 ms |
| holders, native, past round | 14.9 / 18.9 / 21.5 ms; 126 req/s, p95 160 ms | 8.4 / 9.6 / 14.2 ms; 260 req/s, p95 89 ms |
| holders, busiest ASA, latest | 121.5 / 135.8 / 147.5 ms; 47 req/s, p95 395 ms | 3.5 / 4.8 / 6.3 ms; 623 req/s, p95 36 ms |
| token info | 0.5 / 0.6 / 0.7 ms; 8,614 req/s, p95 3 ms | 0.6 / 0.8 / 0.8 ms; 4,693 req/s, p95 6 ms |

## voi

Measured on 2026-12-15 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,414,933 to 25,514,932) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 1,164 rounds/s | 4,551 rounds/s |
| Effects written | 127,904 (1,489/s) | 127,904 (5,821/s) |
| Time for the range | 85.9 s | 22.0 s |
| Stored size | 5.3 MiB | 66.9 MiB |
| Per round | 0.05 KiB | 0.68 KiB |
| Per effect | 44 bytes | 548 bytes |

Block download is the same for both and not part of the table: 55 rounds/s from the public archival nodes (1,684 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 3.3 MiB, effects_by_token_bucket 1.9 MiB, effect_buckets_by_account_token 0.0 MiB, holdings_by_account 0.0 MiB, holdings_by_token 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 37.7 MiB, effects_by_token_bucket 28.5 MiB, accounts_touched_by_token 0.2 MiB, holdings_by_token 0.2 MiB, holdings_by_account 0.2 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 11 ARC-200 tokens, 3 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 127,336 | 136 | 150 |
| asa:586896 |  | 264 | 1 | 2 |
| arc200:404004 |  | 54 | 12 | 14 |
| arc200:300279 |  | 50 | 10 | 11 |
| arc200:411311 |  | 50 | 10 | 11 |
| arc200:416000 |  | 50 | 10 | 11 |
| arc200:420019 |  | 50 | 10 | 11 |
| arc200:420069 |  | 12 | 1 | 2 |
| asa:302190 |  | 9 | 2 | 4 |
| arc200:390001 |  | 8 | 1 | 3 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.9 / 1.2 / 1.5 ms; 4,128 req/s, p95 8 ms | 0.8 / 0.9 / 1.0 ms; 3,301 req/s, p95 8 ms |
| account holdings | 1.3 / 1.6 / 2.3 ms; 2,275 req/s, p95 13 ms | 1.8 / 2.1 / 2.3 ms; 1,678 req/s, p95 15 ms |
| balance, latest | 2.2 / 2.6 / 2.9 ms; 2,006 req/s, p95 12 ms | 2.8 / 3.8 / 4.2 ms; 1,097 req/s, p95 22 ms |
| balance, past round | 2.2 / 2.5 / 3.0 ms; 2,064 req/s, p95 11 ms | 2.4 / 3.0 / 3.7 ms; 1,163 req/s, p95 20 ms |
| history, busiest account | 6.7 / 8.8 / 10.3 ms; 490 req/s, p95 64 ms | 7.0 / 9.7 / 10.6 ms; 540 req/s, p95 58 ms |
| history, typical account | 1.5 / 2.7 / 3.4 ms; 1,862 req/s, p95 16 ms | 2.1 / 4.0 / 5.3 ms; 1,220 req/s, p95 20 ms |
| holders, native, latest | 3.0 / 4.4 / 5.7 ms; 812 req/s, p95 34 ms | 2.8 / 3.9 / 4.8 ms; 774 req/s, p95 32 ms |
| holders, native, past round | 10.8 / 14.8 / 17.3 ms; 158 req/s, p95 123 ms | 9.0 / 9.8 / 10.9 ms; 251 req/s, p95 93 ms |
| holders, busiest ASA, latest | 1.4 / 1.6 / 1.7 ms; 2,655 req/s, p95 10 ms | 1.6 / 1.7 / 1.9 ms; 2,195 req/s, p95 10 ms |
| holders, busiest ARC-200, latest | 1.6 / 2.1 / 2.7 ms; 1,997 req/s, p95 13 ms | 1.7 / 2.0 / 2.4 ms; 1,762 req/s, p95 13 ms |
| token info | 0.5 / 0.6 / 0.7 ms; 8,004 req/s, p95 4 ms | 0.6 / 0.7 / 0.9 ms; 5,237 req/s, p95 5 ms |

