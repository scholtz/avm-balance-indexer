# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-11-29 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 67,400,886 to 67,410,885) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 180 rounds/s | 313 rounds/s |
| Effects written | 673,187 (12,099/s) | 673,187 (21,097/s) |
| Time for the range | 55.6 s | 31.9 s |
| Stored size | 119.8 MiB | 460.3 MiB |
| Per round | 12.27 KiB | 47.13 KiB |
| Per effect | 182 bytes | 699 bytes |
| If all 66 M MainNet rounds were like these | 0.8 TiB | 2.9 TiB |

Block download is the same for both and not part of the table: 250 rounds/s from the public archival nodes (188,171 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 58.2 MiB, effects_by_token_bucket 46.0 MiB, effect_buckets_by_account_token 5.7 MiB, holdings_by_token 2.9 MiB, accounts_touched_by_token 2.9 MiB
- PostgreSQL 17.12: effects_by_account_token 240.8 MiB, effects_by_token_bucket 180.7 MiB, holdings_by_token 11.6 MiB, accounts_touched_by_token 11.5 MiB, holdings_by_account 10.5 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 12,758 ASAs. 8,618 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 468,890 | 7,980 | 18,643 |
| asa:849191641 |  | 55,875 | 3,632 | 10,560 |
| asa:127746157 |  | 33,441 | 0 | 1 |
| asa:127745593 |  | 20,346 | 0 | 1 |
| asa:31566704 |  | 20,092 | 262 | 7,156 |
| asa:3145862805 |  | 18,143 | 2,351 | 2,352 |
| asa:127746786 |  | 10,662 | 0 | 1 |
| asa:3737581431 |  | 4,800 | 24 | 24 |
| asa:1284444444 |  | 4,240 | 13 | 22 |
| asa:3203964481 |  | 2,115 | 10 | 77 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.9 / 2.0 / 2.9 ms; 5,184 req/s, p95 7 ms | 0.5 / 0.7 / 0.9 ms; 5,561 req/s, p95 5 ms |
| account holdings | 1.3 / 2.3 / 3.3 ms; 2,762 req/s, p95 11 ms | 1.3 / 1.7 / 2.3 ms; 2,501 req/s, p95 10 ms |
| balance, latest | 2.0 / 3.5 / 5.0 ms; 2,275 req/s, p95 12 ms | 1.9 / 2.5 / 2.7 ms; 1,744 req/s, p95 14 ms |
| balance, past round | 1.9 / 2.4 / 2.9 ms; 2,047 req/s, p95 14 ms | 1.6 / 2.3 / 2.8 ms; 1,846 req/s, p95 13 ms |
| history, busiest account | 4.1 / 5.7 / 7.0 ms; 497 req/s, p95 64 ms | 4.8 / 6.6 / 7.7 ms; 1,000 req/s, p95 26 ms |
| history, typical account | 1.3 / 1.7 / 2.7 ms; 3,530 req/s, p95 9 ms | 1.4 / 1.8 / 2.4 ms; 2,371 req/s, p95 11 ms |
| holders, native, latest | 6.2 / 8.6 / 13.1 ms; 564 req/s, p95 39 ms | 2.2 / 3.4 / 4.5 ms; 1,352 req/s, p95 19 ms |
| holders, native, past round | 19.1 / 25.8 / 36.7 ms; 132 req/s, p95 152 ms | 6.3 / 7.2 / 8.4 ms; 364 req/s, p95 65 ms |
| holders, busiest ASA, latest | 5.4 / 6.1 / 8.4 ms; 577 req/s, p95 41 ms | 1.6 / 2.1 / 3.4 ms; 1,413 req/s, p95 18 ms |
| token info | 0.4 / 0.8 / 1.4 ms; 10,142 req/s, p95 3 ms | 0.5 / 0.6 / 0.7 ms; 6,839 req/s, p95 4 ms |

## voi

Measured on 2026-11-29 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 24,891,909 to 24,991,908) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 4,388 rounds/s | 12,170 rounds/s |
| Effects written | 48,161 (2,113/s) | 48,161 (5,861/s) |
| Time for the range | 22.8 s | 8.2 s |
| Stored size | 3.4 MiB | 29.5 MiB |
| Per round | 0.04 KiB | 0.30 KiB |
| Per effect | 74 bytes | 641 bytes |

Block download is the same for both and not part of the table: 57 rounds/s from the public archival nodes (7,062 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 2.0 MiB, effects_by_token_bucket 1.3 MiB, effect_buckets_by_account_token 0.0 MiB, holdings_by_token 0.0 MiB, holdings_by_account 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 17.4 MiB, effects_by_token_bucket 11.4 MiB, holdings_by_token 0.2 MiB, accounts_touched_by_token 0.2 MiB, holdings_by_account 0.1 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 27 ARC-200 tokens, 5 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 44,268 | 103 | 127 |
| arc200:390001 |  | 1,050 | 18 | 26 |
| arc200:395614 |  | 568 | 11 | 14 |
| arc200:47138068 |  | 440 | 6 | 13 |
| arc200:300279 |  | 350 | 22 | 33 |
| arc200:420069 |  | 270 | 8 | 14 |
| asa:586896 |  | 236 | 1 | 2 |
| asa:302190 |  | 178 | 5 | 9 |
| arc200:412682 |  | 88 | 4 | 9 |
| arc200:404004 |  | 76 | 18 | 21 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.8 / 1.9 / 4.8 ms; 5,786 req/s, p95 6 ms | 0.6 / 0.8 / 1.3 ms; 5,249 req/s, p95 5 ms |
| account holdings | 1.2 / 1.6 / 2.4 ms; 2,665 req/s, p95 11 ms | 1.2 / 1.8 / 2.2 ms; 2,414 req/s, p95 11 ms |
| balance, latest | 1.9 / 2.6 / 3.7 ms; 2,097 req/s, p95 13 ms | 1.9 / 2.5 / 2.7 ms; 1,623 req/s, p95 15 ms |
| balance, past round | 1.8 / 2.4 / 3.4 ms; 2,258 req/s, p95 12 ms | 1.6 / 2.2 / 2.5 ms; 1,923 req/s, p95 12 ms |
| history, busiest account | 4.7 / 6.4 / 7.7 ms; 469 req/s, p95 66 ms | 3.8 / 4.9 / 5.4 ms; 566 req/s, p95 46 ms |
| history, typical account | 1.7 / 4.0 / 5.1 ms; 2,204 req/s, p95 14 ms | 1.7 / 4.1 / 4.8 ms; 1,892 req/s, p95 13 ms |
| holders, native, latest | 2.5 / 3.6 / 4.9 ms; 961 req/s, p95 28 ms | 1.9 / 2.9 / 3.5 ms; 1,492 req/s, p95 15 ms |
| holders, native, past round | 7.2 / 10.3 / 13.1 ms; 228 req/s, p95 92 ms | 5.7 / 6.6 / 7.0 ms; 393 req/s, p95 60 ms |
| holders, busiest ASA, latest | 1.0 / 1.3 / 1.3 ms; 3,735 req/s, p95 7 ms | 1.0 / 1.1 / 1.3 ms; 3,744 req/s, p95 6 ms |
| holders, busiest ARC-200, latest | 1.2 / 1.7 / 2.3 ms; 2,393 req/s, p95 12 ms | 1.2 / 1.6 / 1.8 ms; 2,765 req/s, p95 8 ms |
| token info | 0.5 / 0.9 / 1.0 ms; 10,614 req/s, p95 3 ms | 0.4 / 0.5 / 0.6 ms; 7,122 req/s, p95 4 ms |

