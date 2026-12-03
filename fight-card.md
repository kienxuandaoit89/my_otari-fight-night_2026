# Fight card: Otari Fight Night

**column-locked** beat the stock team by **+79.0 points**: net repair 100.0% vs 21.0% on 50 rows (58 messy, 81 problems), preset `medium`. Generated 2026-12-02T10:38:15+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

## Machine

- OS: Linux 7.0.0-44-generic (x86_64)
- CPU: AMD Ryzen 7 8845H w/ Radeon 780M Graphics
- RAM: 30 GB
- GPU: none detected
- Ollama 0.40.19, Otari 0.54.0 at http://localhost:8002

## Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams/stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 21.0% | **100.0%** (+79.0) |
| Problems fixed | 40 / 81 | 81 / 81 |
| Clean cells broken | 23 | 0 |
| Cells exactly right (reference) | 75.8% | 100.0% |
| Duplicates kept | 0 | 0 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 3 | 0 |
| Rows a model lost or garbled (kept as-is) | 10 | 0 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 42 | 45 |
| Request seconds (including failures) | 178.8 | 725.0 |
| Requests | 12 | 105 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 10.9 | 51.8 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 70.0%, vendor 17.6%, amount 92.3%, category 35.7%, note 33.3%

Repair rate per column, yours: date 100.0%, vendor 100.0%, amount 100.0%, category 100.0%, note 100.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 105 |
| Errors | 0 | 0 |
| Prompt tokens | 17566 | 65004 |
| Completion tokens | 6430 | 20362 |
| Avg gateway latency (ms) | 14883 | 6874 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| drop_junk | qwen2.5:3b | 1 | 3 | 3.5 | 0 | 0 |
| amount | qwen2.5:3b | 11 | 55 | 95.0 | 0 | 0 |
| date | qwen2.5:3b | 55 | 55 | 114.4 | 0 | 0 |
| note | qwen2.5:3b | 7 | 55 | 153.3 | 0 | 0 |
| vendor_list | qwen2.5:3b | 11 | 55 | 91.9 | 0 | 0 |
| vendor_case_fix | qwen2.5:3b | 1 | 3 | 5.5 | 0 | 0 |
| category | qwen2.5:3b | 11 | 55 | 93.4 | 0 | 0 |
| category_fix | qwen2.5:3b | 1 | 1 | 2.1 | 0 | 0 |
| dedup | qwen2.5:3b | 7 | 55 | 165.9 | 0 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| drop_junk | 192 | 125 | 0.4% | 0.5% | ollama: 1 |
| amount | 6330 | 3198 | 11.2% | 13.1% | ollama: 11 |
| date | 35809 | 3666 | 46.2% | 15.8% | ollama: 55 |
| note | 4432 | 3209 | 9.0% | 21.1% | ollama: 7 |
| vendor_list | 6847 | 3316 | 11.9% | 12.7% | ollama: 11 |
| vendor_case_fix | 313 | 198 | 0.6% | 0.8% | ollama: 1 |
| category | 6746 | 3159 | 11.6% | 12.9% | ollama: 11 |
| category_fix | 382 | 66 | 0.5% | 0.3% | ollama: 1 |
| dedup | 3953 | 3425 | 8.6% | 22.9% | ollama: 7 |

Most request time: **dedup** (22.9%). Most tokens: **date** (46.2%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 5425
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=12345 PRESET=medium ROWS=50 make fight`. Messy file sha256 `4dfac1d1a095`. Team file sha256 `c9743280b337`, stock `13571dac3037`.
