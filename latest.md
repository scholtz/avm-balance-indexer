# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-17 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 67,951,479 to 67,961,478) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 116 rounds/s | 196 rounds/s |
| Effects written | 868,194 (10,110/s) | 868,194 (17,045/s) |
| Time for the range | 85.9 s | 50.9 s |
| Stored size | 150.3 MiB | 593.1 MiB |
| Per round | 15.39 KiB | 60.73 KiB |
| Per effect | 177 bytes | 700 bytes |
| If all 66 M MainNet rounds were like these | 0.9 TiB | 3.7 TiB |

Block download is the same for both and not part of the table: 319 rounds/s from the public archival nodes (231,941 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 75.2 MiB, effects_by_token_bucket 58.1 MiB, effect_buckets_by_account_token 6.7 MiB, holdings_by_token 3.2 MiB, accounts_touched_by_token 3.2 MiB
- PostgreSQL 17.12: effects_by_account_token 311.0 MiB, effects_by_token_bucket 233.2 MiB, holdings_by_token 15.3 MiB, accounts_touched_by_token 15.2 MiB, holdings_by_account 13.9 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 13,466 ASAs. 3,559 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 597,766 | 6,224 | 21,194 |
| asa:849191641 |  | 57,140 | 3,192 | 8,997 |
| asa:31566704 |  | 51,802 | 444 | 9,396 |
| asa:127746157 |  | 34,629 | 0 | 1 |
| asa:127745593 |  | 19,821 | 0 | 1 |
| asa:3145863799 |  | 14,941 | 4,194 | 4,196 |
| asa:127746786 |  | 10,585 | 0 | 1 |
| asa:3203964481 |  | 6,041 | 25 | 100 |
| asa:3737581431 |  | 4,800 | 24 | 24 |
| asa:1134696561 |  | 4,610 | 27 | 55 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.0 / 2.0 / 3.3 ms; 4,274 req/s, p95 8 ms | 0.8 / 1.2 / 2.1 ms; 3,223 req/s, p95 10 ms |
| account holdings | 1.5 / 2.4 / 2.9 ms; 2,207 req/s, p95 14 ms | 1.8 / 2.2 / 3.0 ms; 1,615 req/s, p95 16 ms |
| balance, latest | 2.4 / 4.4 / 6.0 ms; 1,553 req/s, p95 18 ms | 2.9 / 3.6 / 4.4 ms; 1,099 req/s, p95 23 ms |
| balance, past round | 2.2 / 2.6 / 3.2 ms; 1,978 req/s, p95 13 ms | 2.3 / 3.0 / 3.6 ms; 1,129 req/s, p95 23 ms |
| history, busiest account | 6.4 / 10.4 / 15.2 ms; 540 req/s, p95 63 ms | 7.5 / 13.5 / 17.6 ms; 468 req/s, p95 65 ms |
| history, typical account | 1.3 / 1.7 / 2.5 ms; 3,889 req/s, p95 6 ms | 2.0 / 2.6 / 3.2 ms; 1,577 req/s, p95 15 ms |
| holders, native, latest | 11.5 / 14.1 / 16.0 ms; 361 req/s, p95 61 ms | 3.3 / 4.7 / 7.4 ms; 848 req/s, p95 28 ms |
| holders, native, past round | 24.5 / 28.2 / 34.6 ms; 98 req/s, p95 199 ms | 9.9 / 11.4 / 13.0 ms; 242 req/s, p95 95 ms |
| holders, busiest ASA, latest | 8.9 / 9.8 / 14.0 ms; 431 req/s, p95 52 ms | 2.7 / 3.8 / 5.1 ms; 891 req/s, p95 26 ms |
| token info | 0.5 / 0.7 / 0.8 ms; 8,367 req/s, p95 3 ms | 0.6 / 0.8 / 0.8 ms; 4,603 req/s, p95 6 ms |

## voi

Measured on 2026-12-17 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,460,677 to 25,560,676) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 1,095 rounds/s | 4,433 rounds/s |
| Effects written | 152,548 (1,671/s) | 152,548 (6,762/s) |
| Time for the range | 91.3 s | 22.6 s |
| Stored size | 8.4 MiB | 81.9 MiB |
| Per round | 0.09 KiB | 0.84 KiB |
| Per effect | 58 bytes | 562 bytes |

Block download is the same for both and not part of the table: 54 rounds/s from the public archival nodes (9,859 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 4.9 MiB, effects_by_token_bucket 3.4 MiB, effect_buckets_by_account_token 0.0 MiB, holdings_by_account 0.0 MiB, holdings_by_token 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 46.2 MiB, effects_by_token_bucket 34.9 MiB, holdings_by_token 0.2 MiB, accounts_touched_by_token 0.2 MiB, holdings_by_account 0.2 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 25 ARC-200 tokens, 5 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 151,222 | 139 | 167 |
| arc200:390001 |  | 316 | 2 | 19 |
| asa:586896 |  | 216 | 1 | 2 |
| arc200:47138068 |  | 168 | 12 | 14 |
| arc200:300279 |  | 88 | 16 | 21 |
| arc200:404004 |  | 58 | 11 | 12 |
| arc200:411311 |  | 58 | 11 | 12 |
| arc200:416000 |  | 58 | 11 | 12 |
| arc200:420019 |  | 58 | 11 | 12 |
| arc200:395614 |  | 48 | 8 | 11 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.8 / 1.1 / 1.6 ms; 4,415 req/s, p95 7 ms | 0.8 / 1.1 / 1.9 ms; 3,356 req/s, p95 8 ms |
| account holdings | 1.4 / 1.8 / 2.7 ms; 2,184 req/s, p95 13 ms | 1.8 / 2.2 / 3.2 ms; 1,719 req/s, p95 14 ms |
| balance, latest | 2.2 / 2.6 / 3.1 ms; 1,980 req/s, p95 12 ms | 2.8 / 3.5 / 4.1 ms; 1,170 req/s, p95 21 ms |
| balance, past round | 2.1 / 2.5 / 2.9 ms; 2,104 req/s, p95 12 ms | 2.3 / 3.1 / 3.8 ms; 1,289 req/s, p95 18 ms |
| history, busiest account | 4.5 / 5.7 / 6.5 ms; 835 req/s, p95 35 ms | 7.0 / 10.4 / 11.2 ms; 462 req/s, p95 65 ms |
| history, typical account | 1.6 / 2.9 / 3.6 ms; 1,585 req/s, p95 19 ms | 2.0 / 3.5 / 4.5 ms; 1,348 req/s, p95 18 ms |
| holders, native, latest | 3.9 / 5.1 / 5.7 ms; 722 req/s, p95 36 ms | 2.7 / 3.7 / 4.8 ms; 962 req/s, p95 24 ms |
| holders, native, past round | 10.2 / 12.7 / 15.8 ms; 155 req/s, p95 127 ms | 9.9 / 26.8 / 29.2 ms; 243 req/s, p95 97 ms |
| holders, busiest ASA, latest | 1.4 / 1.7 / 1.9 ms; 2,707 req/s, p95 9 ms | 1.4 / 1.5 / 1.7 ms; 1,315 req/s, p95 25 ms |
| holders, busiest ARC-200, latest | 1.6 / 1.9 / 2.2 ms; 2,367 req/s, p95 10 ms | 1.7 / 1.9 / 2.8 ms; 1,822 req/s, p95 13 ms |
| token info | 0.5 / 0.6 / 0.7 ms; 7,430 req/s, p95 4 ms | 0.6 / 0.8 / 0.9 ms; 4,656 req/s, p95 6 ms |

