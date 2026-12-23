# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-23 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 68,135,593 to 68,145,592) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 119 rounds/s | 225 rounds/s |
| Effects written | 818,752 (9,748/s) | 818,752 (18,401/s) |
| Time for the range | 84.0 s | 44.5 s |
| Stored size | 141.4 MiB | 555.2 MiB |
| Per round | 14.48 KiB | 56.85 KiB |
| Per effect | 177 bytes | 694 bytes |
| If all 66 M MainNet rounds were like these | 0.9 TiB | 3.5 TiB |

Block download is the same for both and not part of the table: 266 rounds/s from the public archival nodes (222,065 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 70.9 MiB, effects_by_token_bucket 55.6 MiB, effect_buckets_by_account_token 5.7 MiB, holdings_by_token 2.8 MiB, accounts_touched_by_token 2.8 MiB
- PostgreSQL 17.12: effects_by_account_token 293.8 MiB, effects_by_token_bucket 220.2 MiB, holdings_by_token 12.8 MiB, accounts_touched_by_token 12.8 MiB, holdings_by_account 11.6 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 10,652 ASAs. 3,796 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 546,366 | 5,677 | 18,213 |
| asa:849191641 |  | 46,167 | 3,144 | 8,687 |
| asa:31566704 |  | 41,998 | 423 | 7,121 |
| asa:127746157 |  | 28,907 | 0 | 1 |
| asa:127745593 |  | 27,255 | 0 | 1 |
| asa:793124631 |  | 19,586 | 12 | 27 |
| asa:3145863799 |  | 11,086 | 4,120 | 4,158 |
| asa:127746786 |  | 9,414 | 0 | 1 |
| asa:3148132803 |  | 8,672 | 8 | 194 |
| asa:2317534335 |  | 5,668 | 10 | 282 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.1 / 2.3 / 3.4 ms; 3,773 req/s, p95 9 ms | 0.6 / 0.8 / 0.9 ms; 4,040 req/s, p95 7 ms |
| account holdings | 1.6 / 2.7 / 3.9 ms; 1,793 req/s, p95 18 ms | 1.5 / 2.0 / 2.9 ms; 1,991 req/s, p95 12 ms |
| balance, latest | 2.5 / 4.4 / 6.0 ms; 1,762 req/s, p95 14 ms | 2.5 / 3.0 / 3.7 ms; 1,299 req/s, p95 19 ms |
| balance, past round | 2.2 / 2.6 / 2.9 ms; 1,985 req/s, p95 13 ms | 1.9 / 2.5 / 3.0 ms; 1,495 req/s, p95 16 ms |
| history, busiest account | 7.0 / 11.3 / 14.1 ms; 654 req/s, p95 56 ms | 4.5 / 7.3 / 8.4 ms; 827 req/s, p95 30 ms |
| history, typical account | 1.3 / 1.5 / 1.9 ms; 3,590 req/s, p95 8 ms | 1.7 / 2.2 / 2.6 ms; 1,905 req/s, p95 13 ms |
| holders, native, latest | 10.0 / 12.4 / 15.8 ms; 370 req/s, p95 64 ms | 2.9 / 3.9 / 5.4 ms; 1,076 req/s, p95 22 ms |
| holders, native, past round | 20.2 / 25.3 / 30.4 ms; 101 req/s, p95 193 ms | 8.2 / 9.1 / 10.0 ms; 303 req/s, p95 75 ms |
| holders, busiest ASA, latest | 9.8 / 11.0 / 14.0 ms; 376 req/s, p95 62 ms | 2.2 / 2.7 / 3.2 ms; 1,134 req/s, p95 21 ms |
| token info | 0.5 / 0.6 / 0.7 ms; 7,330 req/s, p95 4 ms | 0.5 / 0.6 / 0.6 ms; 5,528 req/s, p95 5 ms |

## voi

Measured on 2026-12-23 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,650,331 to 25,750,330) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 16 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 1,126 rounds/s | 5,157 rounds/s |
| Effects written | 136,599 (1,538/s) | 136,599 (7,044/s) |
| Time for the range | 88.8 s | 19.4 s |
| Stored size | 6.5 MiB | 74.9 MiB |
| Per round | 0.07 KiB | 0.77 KiB |
| Per effect | 50 bytes | 574 bytes |

Block download is the same for both and not part of the table: 54 rounds/s from the public archival nodes (4,175 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 3.9 MiB, effects_by_token_bucket 2.5 MiB, effect_buckets_by_account_token 0.0 MiB, holdings_by_account 0.0 MiB, holdings_by_token 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 43.3 MiB, effects_by_token_bucket 30.8 MiB, holdings_by_token 0.2 MiB, accounts_touched_by_token 0.2 MiB, holdings_by_account 0.2 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 25 ARC-200 tokens, 2 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 135,316 | 142 | 168 |
| asa:586896 |  | 246 | 1 | 2 |
| arc200:390001 |  | 240 | 8 | 14 |
| arc200:51438816 |  | 146 | 8 | 8 |
| arc200:798968 |  | 140 | 3 | 16 |
| arc200:40153155 |  | 112 | 2 | 8 |
| arc200:420024 |  | 70 | 3 | 9 |
| arc200:300279 |  | 54 | 8 | 16 |
| asa:40152679 |  | 52 | 1 | 2 |
| arc200:404004 |  | 32 | 3 | 6 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.8 / 1.0 / 1.6 ms; 3,832 req/s, p95 9 ms | 0.6 / 0.9 / 1.3 ms; 3,980 req/s, p95 7 ms |
| account holdings | 1.3 / 1.6 / 2.2 ms; 2,370 req/s, p95 13 ms | 1.3 / 1.6 / 1.7 ms; 2,224 req/s, p95 12 ms |
| balance, latest | 2.2 / 2.6 / 3.0 ms; 1,956 req/s, p95 13 ms | 2.1 / 2.7 / 3.3 ms; 1,450 req/s, p95 16 ms |
| balance, past round | 2.2 / 2.6 / 3.0 ms; 1,982 req/s, p95 12 ms | 1.9 / 2.5 / 3.2 ms; 1,563 req/s, p95 15 ms |
| history, busiest account | 6.8 / 8.8 / 10.2 ms; 660 req/s, p95 54 ms | 5.7 / 8.6 / 9.5 ms; 500 req/s, p95 53 ms |
| history, typical account | 1.6 / 2.9 / 3.5 ms; 1,687 req/s, p95 17 ms | 1.9 / 3.3 / 4.5 ms; 1,471 req/s, p95 16 ms |
| holders, native, latest | 3.4 / 6.5 / 11.6 ms; 821 req/s, p95 34 ms | 2.2 / 3.2 / 4.5 ms; 1,191 req/s, p95 19 ms |
| holders, native, past round | 11.6 / 14.8 / 17.1 ms; 136 req/s, p95 146 ms | 7.6 / 8.7 / 9.3 ms; 303 req/s, p95 77 ms |
| holders, busiest ASA, latest | 1.5 / 1.7 / 1.8 ms; 2,529 req/s, p95 10 ms | 1.2 / 1.3 / 1.5 ms; 2,914 req/s, p95 7 ms |
| holders, busiest ARC-200, latest | 1.6 / 2.2 / 3.3 ms; 1,995 req/s, p95 13 ms | 1.4 / 1.6 / 2.0 ms; 2,357 req/s, p95 10 ms |
| token info | 0.5 / 0.6 / 0.6 ms; 7,483 req/s, p95 4 ms | 0.5 / 0.5 / 0.6 ms; 6,443 req/s, p95 4 ms |

