# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-29 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 68,321,844 to 68,331,843) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 129 rounds/s | 229 rounds/s |
| Effects written | 617,233 (7,949/s) | 617,233 (14,120/s) |
| Time for the range | 77.7 s | 43.7 s |
| Stored size | 114.1 MiB | 430.6 MiB |
| Per round | 11.68 KiB | 44.09 KiB |
| Per effect | 188 bytes | 709 bytes |
| If all 66 M MainNet rounds were like these | 0.7 TiB | 2.7 TiB |

Block download is the same for both and not part of the table: 280 rounds/s from the public archival nodes (149,575 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 57.0 MiB, effects_by_token_bucket 41.6 MiB, effect_buckets_by_account_token 5.9 MiB, holdings_by_token 3.0 MiB, accounts_touched_by_token 3.0 MiB
- PostgreSQL 17.12: effects_by_account_token 223.4 MiB, effects_by_token_bucket 166.5 MiB, holdings_by_token 12.6 MiB, accounts_touched_by_token 12.5 MiB, holdings_by_account 11.5 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 10,472 ASAs. 5,747 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 419,136 | 6,457 | 18,797 |
| asa:31566704 |  | 67,509 | 590 | 8,349 |
| asa:849191641 |  | 49,195 | 3,164 | 9,025 |
| asa:3737581431 |  | 4,800 | 24 | 24 |
| asa:1284444444 |  | 4,402 | 23 | 37 |
| asa:971384592 |  | 3,150 | 37 | 67 |
| asa:2726252423 |  | 2,717 | 46 | 81 |
| asa:1134696561 |  | 2,426 | 27 | 64 |
| asa:3203964481 |  | 2,154 | 33 | 85 |
| asa:452399768 |  | 1,910 | 64 | 94 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.4 / 3.0 / 4.8 ms; 2,776 req/s, p95 12 ms | 0.9 / 1.1 / 1.3 ms; 3,558 req/s, p95 8 ms |
| account holdings | 1.9 / 3.2 / 4.5 ms; 1,810 req/s, p95 15 ms | 1.8 / 2.3 / 3.2 ms; 1,761 req/s, p95 15 ms |
| balance, latest | 3.1 / 5.5 / 5.9 ms; 1,580 req/s, p95 15 ms | 2.6 / 3.4 / 4.1 ms; 1,223 req/s, p95 20 ms |
| balance, past round | 2.6 / 3.3 / 4.4 ms; 1,527 req/s, p95 16 ms | 2.3 / 3.3 / 4.0 ms; 1,323 req/s, p95 19 ms |
| history, busiest account | 7.5 / 10.8 / 13.0 ms; 719 req/s, p95 45 ms | 6.2 / 8.6 / 10.0 ms; 793 req/s, p95 31 ms |
| history, typical account | 1.5 / 1.8 / 2.5 ms; 3,316 req/s, p95 8 ms | 1.7 / 2.1 / 2.5 ms; 1,763 req/s, p95 14 ms |
| holders, native, latest | 10.4 / 13.2 / 17.0 ms; 378 req/s, p95 55 ms | 2.8 / 3.7 / 4.9 ms; 1,076 req/s, p95 22 ms |
| holders, native, past round | 23.6 / 27.4 / 34.0 ms; 89 req/s, p95 225 ms | 7.4 / 8.1 / 8.9 ms; 331 req/s, p95 74 ms |
| holders, busiest ASA, latest | 50.7 / 56.2 / 61.2 ms; 100 req/s, p95 183 ms | 2.8 / 3.3 / 5.2 ms; 874 req/s, p95 25 ms |
| token info | 0.6 / 0.7 / 0.8 ms; 7,759 req/s, p95 4 ms | 0.6 / 0.7 / 0.7 ms; 5,466 req/s, p95 5 ms |

## voi

Measured on 2026-12-29 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,840,194 to 25,940,193) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 1,087 rounds/s | 4,797 rounds/s |
| Effects written | 180,852 (1,966/s) | 180,852 (8,676/s) |
| Time for the range | 92.0 s | 20.8 s |
| Stored size | 12.7 MiB | 102.1 MiB |
| Per round | 0.13 KiB | 1.05 KiB |
| Per effect | 74 bytes | 592 bytes |

Block download is the same for both and not part of the table: 64 rounds/s from the public archival nodes (15,820 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 7.4 MiB, effects_by_token_bucket 5.2 MiB, effect_buckets_by_account_token 0.1 MiB, holdings_by_token 0.0 MiB, holdings_by_account 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 58.8 MiB, effects_by_token_bucket 42.6 MiB, holdings_by_token 0.2 MiB, accounts_touched_by_token 0.2 MiB, holdings_by_account 0.2 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 35 ARC-200 tokens, 9 ASAs. 1 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 160,856 | 179 | 216 |
| arc200:390001 |  | 7,684 | 20 | 26 |
| arc200:410811 |  | 4,134 | 4 | 13 |
| arc200:410111 |  | 3,902 | 3 | 24 |
| asa:586896 |  | 1,286 | 1 | 2 |
| arc200:420069 |  | 458 | 21 | 23 |
| arc200:51438816 |  | 446 | 17 | 18 |
| arc200:47138068 |  | 254 | 7 | 11 |
| arc200:395614 |  | 164 | 6 | 10 |
| arc200:40153155 |  | 160 | 7 | 15 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.1 / 1.6 / 2.5 ms; 3,554 req/s, p95 9 ms | 0.8 / 1.1 / 1.5 ms; 3,554 req/s, p95 8 ms |
| account holdings | 1.7 / 1.9 / 2.6 ms; 1,985 req/s, p95 15 ms | 1.7 / 2.2 / 3.1 ms; 1,925 req/s, p95 13 ms |
| balance, latest | 2.6 / 3.1 / 4.0 ms; 1,721 req/s, p95 15 ms | 2.4 / 3.0 / 3.7 ms; 1,357 req/s, p95 18 ms |
| balance, past round | 2.5 / 3.0 / 3.4 ms; 1,780 req/s, p95 13 ms | 2.1 / 2.7 / 3.6 ms; 1,474 req/s, p95 16 ms |
| history, busiest account | 8.3 / 11.8 / 15.2 ms; 534 req/s, p95 65 ms | 6.3 / 9.5 / 9.8 ms; 464 req/s, p95 61 ms |
| history, typical account | 1.7 / 3.0 / 3.7 ms; 1,828 req/s, p95 15 ms | 1.9 / 3.2 / 3.8 ms; 1,579 req/s, p95 15 ms |
| holders, native, latest | 3.5 / 4.9 / 6.9 ms; 741 req/s, p95 34 ms | 2.4 / 3.2 / 3.7 ms; 1,058 req/s, p95 22 ms |
| holders, native, past round | 11.9 / 14.9 / 18.3 ms; 129 req/s, p95 153 ms | 7.5 / 8.1 / 8.4 ms; 322 req/s, p95 74 ms |
| holders, busiest ASA, latest | 1.7 / 2.4 / 2.9 ms; 2,339 req/s, p95 12 ms | 1.3 / 1.4 / 1.6 ms; 2,787 req/s, p95 8 ms |
| holders, busiest ARC-200, latest | 2.0 / 2.5 / 3.0 ms; 1,641 req/s, p95 16 ms | 1.5 / 2.0 / 2.4 ms; 2,053 req/s, p95 11 ms |
| token info | 0.6 / 0.7 / 0.7 ms; 7,286 req/s, p95 4 ms | 0.5 / 0.6 / 0.6 ms; 5,761 req/s, p95 5 ms |

