# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-08 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 67,681,899 to 67,691,898) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 99 rounds/s | 178 rounds/s |
| Effects written | 1,062,078 (10,471/s) | 1,062,078 (18,906/s) |
| Time for the range | 101.4 s | 56.2 s |
| Stored size | 194.4 MiB | 731.3 MiB |
| Per round | 19.91 KiB | 74.88 KiB |
| Per effect | 187 bytes | 702 bytes |
| If all 66 M MainNet rounds were like these | 1.2 TiB | 4.6 TiB |

Block download is the same for both and not part of the table: 293 rounds/s from the public archival nodes (272,980 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 96.6 MiB, effects_by_token_bucket 72.6 MiB, effect_buckets_by_account_token 10.1 MiB, holdings_by_token 4.8 MiB, accounts_touched_by_token 4.7 MiB
- PostgreSQL 17.12: effects_by_account_token 379.4 MiB, effects_by_token_bucket 286.9 MiB, holdings_by_token 20.9 MiB, accounts_touched_by_token 20.8 MiB, holdings_by_account 19.2 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 9,616 ASAs. 7,168 of those ASAs were created inside the range, 1 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 716,056 | 12,881 | 33,871 |
| asa:849191641 |  | 86,855 | 4,615 | 12,769 |
| asa:31566704 |  | 66,807 | 336 | 17,405 |
| asa:127746157 |  | 34,508 | 0 | 1 |
| asa:3145862805 |  | 25,505 | 3,846 | 3,847 |
| asa:127745593 |  | 19,278 | 0 | 1 |
| asa:127746786 |  | 11,545 | 0 | 1 |
| asa:3006211886 |  | 10,438 | 919 | 8,235 |
| asa:3737581431 |  | 4,796 | 24 | 24 |
| asa:3203964481 |  | 4,546 | 16 | 93 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.0 / 2.4 / 3.7 ms; 3,365 req/s, p95 10 ms | 0.6 / 0.8 / 2.3 ms; 4,166 req/s, p95 7 ms |
| account holdings | 1.5 / 2.6 / 3.6 ms; 2,062 req/s, p95 14 ms | 1.6 / 2.0 / 2.9 ms; 2,102 req/s, p95 11 ms |
| balance, latest | 2.5 / 4.1 / 6.3 ms; 1,739 req/s, p95 15 ms | 2.3 / 3.1 / 3.4 ms; 1,444 req/s, p95 17 ms |
| balance, past round | 2.2 / 2.7 / 3.5 ms; 1,823 req/s, p95 13 ms | 1.8 / 3.0 / 3.8 ms; 1,570 req/s, p95 16 ms |
| history, busiest account | 6.7 / 10.0 / 12.8 ms; 515 req/s, p95 68 ms | 5.5 / 7.7 / 8.5 ms; 596 req/s, p95 49 ms |
| history, typical account | 1.3 / 1.6 / 2.1 ms; 3,834 req/s, p95 6 ms | 1.5 / 2.1 / 2.9 ms; 2,142 req/s, p95 11 ms |
| holders, native, latest | 10.4 / 14.4 / 18.5 ms; 393 req/s, p95 52 ms | 2.3 / 3.2 / 4.0 ms; 1,132 req/s, p95 21 ms |
| holders, native, past round | 28.8 / 36.2 / 41.8 ms; 78 req/s, p95 244 ms | 8.6 / 10.8 / 13.5 ms; 289 req/s, p95 82 ms |
| holders, busiest ASA, latest | 9.8 / 11.2 / 14.3 ms; 377 req/s, p95 54 ms | 2.0 / 2.5 / 3.0 ms; 1,210 req/s, p95 18 ms |
| token info | 0.5 / 0.7 / 0.7 ms; 7,873 req/s, p95 4 ms | 0.5 / 0.9 / 1.5 ms; 6,154 req/s, p95 4 ms |

## voi

Measured on 2026-12-08 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,182,412 to 25,282,411) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 2,683 rounds/s | 8,083 rounds/s |
| Effects written | 58,074 (1,558/s) | 58,074 (4,694/s) |
| Time for the range | 37.3 s | 12.4 s |
| Stored size | 3.7 MiB | 34.1 MiB |
| Per round | 0.04 KiB | 0.35 KiB |
| Per effect | 66 bytes | 613 bytes |

Block download is the same for both and not part of the table: 62 rounds/s from the public archival nodes (4,119 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 2.1 MiB, effects_by_token_bucket 1.4 MiB, effect_buckets_by_account_token 0.1 MiB, holdings_by_account 0.0 MiB, holdings_by_token 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 19.8 MiB, effects_by_token_bucket 13.5 MiB, holdings_by_token 0.2 MiB, accounts_touched_by_token 0.2 MiB, holdings_by_account 0.2 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 32 ARC-200 tokens, 5 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 53,501 | 148 | 226 |
| asa:586896 |  | 1,016 | 1 | 2 |
| arc200:390001 |  | 952 | 20 | 26 |
| arc200:300279 |  | 374 | 18 | 32 |
| arc200:47138068 |  | 343 | 20 | 25 |
| arc200:395614 |  | 296 | 4 | 12 |
| arc200:40153155 |  | 264 | 11 | 14 |
| arc200:410811 |  | 166 | 4 | 13 |
| arc200:412682 |  | 122 | 5 | 12 |
| arc200:420069 |  | 120 | 12 | 21 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.9 / 2.7 / 4.1 ms; 4,113 req/s, p95 7 ms | 0.6 / 0.8 / 0.8 ms; 4,239 req/s, p95 6 ms |
| account holdings | 1.4 / 1.6 / 2.5 ms; 2,357 req/s, p95 12 ms | 1.4 / 1.7 / 2.3 ms; 2,135 req/s, p95 12 ms |
| balance, latest | 2.3 / 2.7 / 3.9 ms; 1,890 req/s, p95 14 ms | 2.2 / 2.6 / 3.0 ms; 1,526 req/s, p95 15 ms |
| balance, past round | 2.2 / 2.5 / 3.1 ms; 1,879 req/s, p95 13 ms | 1.8 / 2.6 / 3.6 ms; 1,576 req/s, p95 15 ms |
| history, busiest account | 7.0 / 11.5 / 13.1 ms; 489 req/s, p95 66 ms | 6.3 / 8.7 / 9.4 ms; 851 req/s, p95 30 ms |
| history, typical account | 1.4 / 2.4 / 3.1 ms; 2,472 req/s, p95 11 ms | 1.5 / 2.7 / 3.3 ms; 1,621 req/s, p95 15 ms |
| holders, native, latest | 5.0 / 6.6 / 9.1 ms; 593 req/s, p95 39 ms | 2.2 / 3.1 / 3.8 ms; 1,246 req/s, p95 19 ms |
| holders, native, past round | 14.2 / 20.1 / 23.4 ms; 122 req/s, p95 160 ms | 7.7 / 9.0 / 9.5 ms; 303 req/s, p95 81 ms |
| holders, busiest ASA, latest | 1.7 / 2.9 / 4.8 ms; 2,344 req/s, p95 11 ms | 1.1 / 1.3 / 1.4 ms; 2,899 req/s, p95 8 ms |
| holders, busiest ARC-200, latest | 1.8 / 2.5 / 3.0 ms; 1,587 req/s, p95 17 ms | 1.4 / 1.9 / 2.0 ms; 2,223 req/s, p95 10 ms |
| token info | 0.5 / 0.6 / 0.7 ms; 8,578 req/s, p95 3 ms | 0.4 / 0.5 / 0.5 ms; 6,727 req/s, p95 4 ms |

