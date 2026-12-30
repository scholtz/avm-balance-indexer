# Latest nightly benchmark

PostgreSQL against Cassandra on the newest MainNet and Voi rounds. Updated every night by the workflow `Nightly benchmark`; older results are in `history/`. How it is measured: docs/benchmarks.md on the main branch.

## algorand-mainnet

Measured on 2026-12-30 at commit `ee61ce36`: the 10,000 newest rounds of algorand-mainnet (chain rounds 68,352,146 to 68,362,145) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 15 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 142 rounds/s | 368 rounds/s |
| Effects written | 863,457 (12,255/s) | 863,457 (31,735/s) |
| Time for the range | 70.5 s | 27.2 s |
| Stored size | 147.7 MiB | 585.5 MiB |
| Per round | 15.13 KiB | 59.96 KiB |
| Per effect | 175 bytes | 695 bytes |
| If all 66 M MainNet rounds were like these | 0.9 TiB | 3.7 TiB |

Block download is the same for both and not part of the table: 260 rounds/s from the public archival nodes (225,700 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 74.4 MiB, effects_by_token_bucket 57.4 MiB, effect_buckets_by_account_token 6.1 MiB, holdings_by_token 3.1 MiB, accounts_touched_by_token 3.0 MiB
- PostgreSQL 17.12: effects_by_account_token 309.9 MiB, effects_by_token_bucket 232.1 MiB, holdings_by_token 13.5 MiB, accounts_touched_by_token 13.4 MiB, holdings_by_account 12.4 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 11,389 ASAs. 4,812 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | ALGO | 597,070 | 5,828 | 19,778 |
| asa:31566704 |  | 71,446 | 662 | 9,295 |
| asa:849191641 |  | 43,672 | 2,823 | 8,430 |
| asa:127746157 |  | 30,533 | 0 | 1 |
| asa:127745593 |  | 23,362 | 0 | 1 |
| asa:127746786 |  | 11,625 | 0 | 1 |
| asa:3737581431 |  | 4,800 | 24 | 24 |
| asa:1284444444 |  | 4,434 | 23 | 42 |
| asa:971384592 |  | 3,321 | 32 | 56 |
| asa:2726252423 |  | 2,665 | 45 | 81 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 1.1 / 2.3 / 2.9 ms; 4,621 req/s, p95 8 ms | 0.6 / 0.8 / 1.2 ms; 4,670 req/s, p95 7 ms |
| account holdings | 1.6 / 2.8 / 4.3 ms; 2,447 req/s, p95 11 ms | 1.3 / 1.5 / 2.3 ms; 2,452 req/s, p95 10 ms |
| balance, latest | 2.4 / 3.2 / 4.0 ms; 1,742 req/s, p95 16 ms | 1.8 / 2.8 / 4.2 ms; 1,813 req/s, p95 14 ms |
| balance, past round | 2.2 / 2.5 / 2.9 ms; 2,078 req/s, p95 12 ms | 1.6 / 1.9 / 2.1 ms; 1,844 req/s, p95 13 ms |
| history, busiest account | 5.9 / 7.9 / 9.9 ms; 705 req/s, p95 51 ms | 3.8 / 4.8 / 5.2 ms; 489 req/s, p95 53 ms |
| history, typical account | 1.3 / 1.6 / 1.9 ms; 4,445 req/s, p95 6 ms | 1.4 / 1.8 / 2.0 ms; 2,463 req/s, p95 10 ms |
| holders, native, latest | 9.7 / 12.3 / 13.5 ms; 452 req/s, p95 45 ms | 2.1 / 3.1 / 4.5 ms; 1,401 req/s, p95 17 ms |
| holders, native, past round | 19.5 / 22.8 / 25.7 ms; 108 req/s, p95 175 ms | 5.8 / 6.4 / 7.6 ms; 453 req/s, p95 51 ms |
| holders, busiest ASA, latest | 37.7 / 41.7 / 47.1 ms; 146 req/s, p95 126 ms | 2.1 / 2.5 / 3.1 ms; 1,141 req/s, p95 20 ms |
| token info | 0.5 / 0.7 / 0.7 ms; 10,156 req/s, p95 3 ms | 0.5 / 0.6 / 0.6 ms; 7,502 req/s, p95 3 ms |

## voi

Measured on 2026-12-30 at commit `ee61ce36`: the 100,000 newest rounds of voi (chain rounds 25,871,443 to 25,971,442) were indexed from an empty database by the production indexer. Both databases indexed exactly this range, each running alone next to the API on Ubuntu 26.04.1 LTS, 4 cores, 15 GiB.

#### Indexing and storage

| | Cassandra 5.0.9 | PostgreSQL 17.12 |
|---|---:|---:|
| Indexing speed | 1,274 rounds/s | 6,940 rounds/s |
| Effects written | 200,226 (2,551/s) | 200,226 (13,896/s) |
| Time for the range | 78.5 s | 14.4 s |
| Stored size | 15.3 MiB | 116.3 MiB |
| Per round | 0.16 KiB | 1.19 KiB |
| Per effect | 80 bytes | 608 bytes |

Block download is the same for both and not part of the table: 56 rounds/s from the public archival nodes (20,865 transactions).

#### Largest tables

- Cassandra 5.0.9: effects_by_account_token_bucket 8.8 MiB, effects_by_token_bucket 6.3 MiB, effect_buckets_by_account_token 0.1 MiB, holdings_by_token 0.0 MiB, holdings_by_account 0.0 MiB
- PostgreSQL 17.12: effects_by_account_token 67.4 MiB, effects_by_token_bucket 47.7 MiB, holdings_by_token 0.3 MiB, accounts_touched_by_token 0.3 MiB, holdings_by_account 0.3 MiB

#### What the range contains

Tokens with at least one effect in the range: 1 native, 36 ARC-200 tokens, 8 ASAs. 0 of those ASAs were created inside the range, 0 of them ARC-20 Smart ASAs.

Holders are counted among the accounts that had an effect in the range (plus the starting balances the replay needed); a token with a long history has more holders on the real chain than shown here. Names exist only for tokens created inside the range.

| Token | Name | Effects | Holders (non-zero) | Opted in (incl. zero) |
|---|---|---:|---:|---:|
| algo:0 | VOI | 171,828 | 176 | 212 |
| arc200:390001 |  | 10,880 | 21 | 26 |
| arc200:410811 |  | 5,746 | 5 | 13 |
| arc200:410111 |  | 5,584 | 3 | 24 |
| asa:586896 |  | 1,960 | 1 | 2 |
| arc200:51438816 |  | 1,066 | 19 | 20 |
| arc200:47138068 |  | 402 | 9 | 12 |
| arc200:420069 |  | 350 | 16 | 18 |
| arc200:395614 |  | 252 | 6 | 9 |
| arc200:40153155 |  | 196 | 7 | 15 |

#### API latency

One request at a time (p50 / p95 / p99), then 16 requests at a time (throughput and p95). The API runs as its own process on the same machine, so network time is not included.

| Request | cassandra | postgres |
|---|---:|---:|
| status | 0.9 / 1.1 / 1.2 ms; 4,603 req/s, p95 7 ms | 0.7 / 0.9 / 1.0 ms; 4,525 req/s, p95 7 ms |
| account holdings | 1.4 / 1.7 / 2.2 ms; 2,495 req/s, p95 12 ms | 1.2 / 1.5 / 2.0 ms; 2,577 req/s, p95 10 ms |
| balance, latest | 2.2 / 2.6 / 3.0 ms; 1,940 req/s, p95 13 ms | 1.8 / 2.2 / 2.5 ms; 1,835 req/s, p95 13 ms |
| balance, past round | 2.3 / 2.7 / 3.0 ms; 1,946 req/s, p95 13 ms | 1.6 / 1.9 / 2.2 ms; 1,890 req/s, p95 12 ms |
| history, busiest account | 6.5 / 8.1 / 9.0 ms; 909 req/s, p95 35 ms | 4.2 / 5.2 / 5.7 ms; 506 req/s, p95 51 ms |
| history, typical account | 1.7 / 3.0 / 3.6 ms; 1,901 req/s, p95 16 ms | 1.9 / 4.3 / 5.3 ms; 1,794 req/s, p95 15 ms |
| holders, native, latest | 2.8 / 3.9 / 4.9 ms; 930 req/s, p95 28 ms | 1.8 / 2.4 / 2.9 ms; 1,447 req/s, p95 16 ms |
| holders, native, past round | 10.4 / 12.7 / 14.5 ms; 143 req/s, p95 136 ms | 5.9 / 6.6 / 7.2 ms; 445 req/s, p95 54 ms |
| holders, busiest ASA, latest | 1.3 / 1.5 / 1.7 ms; 2,981 req/s, p95 8 ms | 1.0 / 1.1 / 1.2 ms; 3,801 req/s, p95 6 ms |
| holders, busiest ARC-200, latest | 1.6 / 2.1 / 2.7 ms; 1,938 req/s, p95 13 ms | 1.2 / 1.4 / 1.6 ms; 2,741 req/s, p95 8 ms |
| token info | 0.5 / 0.6 / 0.7 ms; 8,683 req/s, p95 3 ms | 0.4 / 0.5 / 0.5 ms; 8,982 req/s, p95 3 ms |

