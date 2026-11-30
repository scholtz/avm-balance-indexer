# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-11-30 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 67,433,620 to 67,443,619) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 139 rounds/s | 186 rounds/s |
| Effects written | 667,823 (9,252/s) | 667,823 (12,398/s) |
| Time for the range | 72.2 s | 53.9 s |
| Stored size | 113.9 MiB | 450.7 MiB |
| Per round | 11.66 KiB | 46.15 KiB |
| Per effect | 174 bytes | 690 bytes |
| If all 66 M MainNet rounds were like these | 0.7 TiB | 2.8 TiB |

Block download is the same for both and not part of the table: 282 rounds/s from the public archival nodes (187,486 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 56.4 MiB, effects_by_token_bucket 45.2 MiB, effect_buckets_by_account_token 4.6 MiB, holdings_by_token 2.3 MiB, accounts_touched_by_token 2.2 MiB
- PostgreSQL 17.12: effects_by_account_token 239.4 MiB, effects_by_token_bucket 179.5 MiB, accounts_touched_by_token 9.9 MiB, holdings_by_token 9.8 MiB, holdings_by_account 9.1 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 3 ARC-200 tokens, 6,586 ASAs. 4,759 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 461,388 | 5,858 | 16,036 |
| asa:849191641 |  | 63,839 | 4,368 | 11,377 |
| asa:127746157 |  | 34,154 | 0 | 1 |
| asa:31566704 |  | 21,519 | 251 | 3,886 |
| asa:3145862805 |  | 20,811 | 3,059 | 3,060 |
| asa:127745593 |  | 19,641 | 0 | 1 |
| asa:127746786 |  | 10,563 | 0 | 1 |
| asa:1284444444 |  | 5,072 | 11 | 16 |
| asa:3737581431 |  | 4,800 | 24 | 24 |
| asa:2726252423 |  | 1,701 | 21 | 36 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.1 / 2.9 / 5.7 ms; 3,939 req/s, p95 9 ms | 0.6 / 0.8 / 1.2 ms; 4,043 req/s, p95 7 ms |
| account holdings | 1.7 / 3.1 / 4.8 ms; 2,195 req/s, p95 14 ms | 1.5 / 1.9 / 2.5 ms; 1,997 req/s, p95 13 ms |
| balance, latest | 2.5 / 3.9 / 7.8 ms; 1,928 req/s, p95 13 ms | 2.3 / 3.3 / 4.2 ms; 1,384 req/s, p95 17 ms |
| balance, past round | 2.1 / 2.6 / 2.9 ms; 1,993 req/s, p95 12 ms | 1.9 / 2.5 / 3.1 ms; 1,563 req/s, p95 15 ms |
| history, busiest account | 7.2 / 9.8 / 13.7 ms; 519 req/s, p95 68 ms | 6.1 / 8.1 / 8.8 ms; 825 req/s, p95 34 ms |
| history, typical account | 1.3 / 1.5 / 1.9 ms; 3,355 req/s, p95 8 ms | 1.6 / 2.1 / 3.0 ms; 1,832 req/s, p95 14 ms |
| holders, native, latest | 8.4 / 10.5 / 13.0 ms; 456 req/s, p95 47 ms | 2.6 / 3.5 / 4.2 ms; 1,041 req/s, p95 24 ms |
| holders, native, past round | 27.5 / 36.3 / 42.4 ms; 87 req/s, p95 219 ms | 8.3 / 9.1 / 10.1 ms; 296 req/s, p95 80 ms |
| holders, busiest ASA, latest | 9.1 / 10.2 / 12.4 ms; 408 req/s, p95 52 ms | 2.0 / 2.5 / 2.8 ms; 1,150 req/s, p95 20 ms |
| holders, busiest ARC-200, latest | 1.4 / 1.7 / 3.2 ms; 2,491 req/s, p95 11 ms | 1.2 / 1.4 / 1.8 ms; 2,707 req/s, p95 8 ms |
| token info | 0.5 / 0.6 / 0.6 ms; 7,438 req/s, p95 4 ms | 0.5 / 0.6 / 1.1 ms; 5,514 req/s, p95 5 ms |

## voi

Measured on 2026-11-30 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 24,925,315 to 25,025,314) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 2,258 rounds/s | 6,281 rounds/s |
| Effects written | 66,832 (1,509/s) | 66,832 (4,198/s) |
| Time for the range | 44.3 s | 15.9 s |
| Stored size | 3.8 MiB | 38.3 MiB |
| Per round | 0.04 KiB | 0.39 KiB |
| Per effect | 59 bytes | 600 bytes |

Block download is the same for both and not part of the table: 62 rounds/s from the public archival nodes (5,990 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 2.2 MiB, effects_by_token_bucket 1.4 MiB, effect_buckets_by_account_token 0.0 MiB, holdings_by_account 0.0 MiB, holdings_by_token 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 22.2 MiB, effects_by_token_bucket 15.4 MiB, holdings_by_token 0.2 MiB, accounts_touched_by_token 0.2 MiB, holdings_by_account 0.2 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 15 ARC-200 tokens, 2 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 65,818 | 141 | 208 |
| asa:586896 |  | 310 | 1 | 2 |
| arc200:390001 |  | 120 | 3 | 6 |
| arc200:395614 |  | 96 | 3 | 8 |
| arc200:300279 |  | 66 | 16 | 17 |
| arc200:404004 |  | 66 | 16 | 17 |
| arc200:411311 |  | 66 | 16 | 17 |
| arc200:416000 |  | 66 | 16 | 17 |
| arc200:420019 |  | 66 | 16 | 17 |
| arc200:47138068 |  | 60 | 2 | 5 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.8 / 1.1 / 2.3 ms; 4,183 req/s, p95 7 ms | 0.6 / 0.8 / 1.0 ms; 4,056 req/s, p95 7 ms |
| account holdings | 1.3 / 1.9 / 2.8 ms; 2,524 req/s, p95 11 ms | 1.3 / 1.6 / 2.3 ms; 2,154 req/s, p95 12 ms |
| balance, latest | 2.2 / 2.7 / 3.3 ms; 1,876 req/s, p95 13 ms | 2.1 / 2.6 / 3.3 ms; 1,523 req/s, p95 16 ms |
| balance, past round | 2.3 / 2.9 / 3.3 ms; 1,584 req/s, p95 16 ms | 1.7 / 2.3 / 2.9 ms; 1,635 req/s, p95 15 ms |
| history, busiest account | 7.4 / 9.8 / 11.3 ms; 752 req/s, p95 41 ms | 5.1 / 7.7 / 9.0 ms; 490 req/s, p95 53 ms |
| history, typical account | 1.5 / 2.8 / 3.4 ms; 2,160 req/s, p95 13 ms | 1.4 / 2.5 / 3.6 ms; 1,920 req/s, p95 13 ms |
| holders, native, latest | 3.9 / 5.9 / 9.2 ms; 722 req/s, p95 34 ms | 2.1 / 3.0 / 4.3 ms; 1,275 req/s, p95 18 ms |
| holders, native, past round | 10.1 / 14.4 / 17.1 ms; 152 req/s, p95 135 ms | 7.1 / 7.7 / 8.6 ms; 324 req/s, p95 72 ms |
| holders, busiest ASA, latest | 1.4 / 1.6 / 1.7 ms; 2,701 req/s, p95 9 ms | 1.1 / 1.2 / 1.4 ms; 3,042 req/s, p95 7 ms |
| holders, busiest ARC-200, latest | 1.5 / 1.8 / 2.4 ms; 2,397 req/s, p95 11 ms | 1.2 / 1.4 / 1.8 ms; 2,763 req/s, p95 8 ms |
| token info | 0.5 / 0.8 / 0.9 ms; 7,853 req/s, p95 4 ms | 0.4 / 0.5 / 0.6 ms; 6,327 req/s, p95 4 ms |

