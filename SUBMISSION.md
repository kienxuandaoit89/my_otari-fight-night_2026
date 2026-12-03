# Submission

## 1. Fight card

### Fight card: Otari Fight Night

**column-locked** beat the stock team by **+71.6 points**: net repair 98.8% vs 27.2% on 50 rows (58 messy, 81 problems), preset `medium`. Generated 2026-12-03T03:16:51+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

### Machine

- OS: Linux 7.0.0-44-generic (x86_64)
- CPU: AMD Ryzen 7 8845H w/ Radeon 780M Graphics
- RAM: 30 GB
- GPU: none detected
- Ollama 0.40.19, Otari 0.54.0 at http://localhost:8000

### Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams/stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 27.2% | **98.8%** (+71.6) |
| Problems fixed | 42 / 81 | 80 / 81 |
| Clean cells broken | 20 | 0 |
| Cells exactly right (reference) | 77.3% | 99.6% |
| Duplicates kept | 0 | 0 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 2 | 0 |
| Rows a model lost or garbled (kept as-is) | 16 | 0 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 38 | 45 |
| Request seconds (including failures) | 175.8 | 700.8 |
| Requests | 12 | 105 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 14.1 | 51.2 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 65.0%, vendor 23.5%, amount 84.6%, category 46.4%, note 33.3%

Repair rate per column, yours: date 95.0%, vendor 100.0%, amount 100.0%, category 100.0%, note 100.0%

### Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 105 |
| Errors | 0 | 0 |
| Prompt tokens | 17574 | 65004 |
| Completion tokens | 6481 | 20576 |
| Avg gateway latency (ms) | 14629 | 6653 |
| Cost | $0.00 | $0.00 |

### Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| drop_junk | qwen2.5:3b | 1 | 3 | 4.4 | 0 | 0 |
| amount | qwen2.5:3b | 11 | 55 | 82.3 | 0 | 0 |
| date | qwen2.5:3b | 55 | 55 | 103.1 | 0 | 0 |
| note | qwen2.5:3b | 7 | 55 | 99.4 | 0 | 0 |
| vendor_list | qwen2.5:3b | 11 | 55 | 205.4 | 0 | 0 |
| vendor_case_fix | qwen2.5:3b | 1 | 3 | 5.5 | 0 | 0 |
| category | qwen2.5:3b | 11 | 55 | 87.9 | 0 | 0 |
| category_fix | qwen2.5:3b | 1 | 1 | 2.2 | 0 | 0 |
| dedup | qwen2.5:3b | 7 | 55 | 110.6 | 0 | 0 |

#### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| drop_junk | 192 | 155 | 0.4% | 0.6% | ollama: 1 |
| amount | 6330 | 3198 | 11.1% | 11.7% | ollama: 11 |
| date | 35809 | 3748 | 46.2% | 14.7% | ollama: 55 |
| note | 4432 | 3210 | 8.9% | 14.2% | ollama: 7 |
| vendor_list | 6847 | 3417 | 12.0% | 29.3% | ollama: 11 |
| vendor_case_fix | 313 | 198 | 0.6% | 0.8% | ollama: 1 |
| category | 6746 | 3159 | 11.6% | 12.5% | ollama: 11 |
| category_fix | 382 | 66 | 0.5% | 0.3% | ollama: 1 |
| dedup | 3953 | 3425 | 8.6% | 15.8% | ollama: 7 |

Most request time: **vendor_list** (29.3%). Most tokens: **date** (46.2%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

### Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 5425
- Answer-key check: no dataset ids or golden rows found in prompts

### Reproduce

`TEAM=team.yml SEED=12345 PRESET=medium ROWS=50 make fight`. Messy file sha256 `4dfac1d1a095`. Team file sha256 `c9743280b337`, stock `13571dac3037`.

## 2. Team

`team.yml` is a column-locked pipeline: every row passes every stage, and each stage changes one column only. The stock team's single clean stage fixed dates but lost vendor and category and broke amounts; splitting the job stops a 3B model from touching a column it was not asked about.

I built this entry with a coding agent. We started from the kit's stock prompt and the public build logs on DoraHacks, then split the cleaning into column-locked stages. I kept the entry inside the jam's constraints (local only, one 3B model, 16 GB), reviewed every fight card, and will rerun the team; the agent wrote the prompts and ran the iterations.

- `route_junk` is plain code: rows with an empty id go to `drop_junk`, so the model never decides whether a row with data is junk.
- `amount`, `date`, `note` each own one column. `date` runs at batch 1 because `qwen2.5:3b` confuses dates across rows; the extra prefill is cheaper than a wrong date.
- `vendor_list` fixes the name against the 31-name list and its case in one pass. `route_allcaps` sends rows that are still ALL CAPS to `vendor_case_fix`, because a 3B model leaves ALL CAPS values alone in a mixed batch.
- `category` uses a per-vendor table. `route_blank_category` sends only blanks to `category_fix`, so a valid category never hits a model twice.
- `dedup` marks every row and lets the referee decide. The referee keeps one copy of each id and refuses to drop a row with a unique id. Counting ids in a 50-row batch is the one task this model cannot do; asking the referee is deterministic.

### Which stages earn their place

Every row below is a real `make fight` on this machine, same seed `12345`, `ROWS=50`, `PRESET=medium`, one stage deleted from the previous team and nothing else changed.

| Team | Stages | Net repair | Fixed | Dup kept | Requests | Request seconds |
|---|---|---|---|---|---|---|
| baseline | 13 | 98.8% | 80/81 | 0 | 114 | 668.7 |
| without `dedup` | 12 | **86.4%** | 70/81 | **5** | 107 | 578.6 |
| without `route_allcaps` + `vendor_case_fix` | 11 | 98.8% | 80/81 | 0 | 114 | 723.0 |
| without `vendor_case` | 12 | **100.0%** | 81/81 | 0 | 104 | 635.2 |
| without all three | 10 | 97.5% | 79/81 | 0 | 103 | 630.4 |

What the table says:

- `dedup` is the stage that made the difference: without it five duplicate rows survive and net repair drops 12.4 points. The referee, not the model, does the counting.
- `route_allcaps` costs nothing when `vendor_list` still runs the case pass: deleting both stages changes the score by zero.
- `vendor_case` was a second case pass in front of `vendor_list` and never earned its place: deleting it raised the score to 100.0% and cut ten requests.
- Deleting all three at once is worse than deleting `vendor_case` alone (97.5%, vendor 88.2%): the all-caps second pass only matters once the general case pass is gone. That is why the shipped team keeps `route_allcaps` and `vendor_case_fix` and drops only `vendor_case`.

The shipped `team.yml` is that 12-stage set — same stages, same prompts, comments kept — with sha256 `c9743280b337`. The three seeds in the next table were run on it.

Measured results, `qwen2.5:3b`, 1.93 GB, 100% local, three seeds on the same machine:

| Seed | Net repair | Stock | Delta | Broken | Dup kept | Junk kept | Requests | Request seconds | Repair/GB |
|---|---|---|---|---|---|---|---|---|---|
| 12345 | **98.8%** (80/81) | 27.2% | +71.6 | 0 | 0 | 0 | 105 | 700.8 | 51.2 |
| 20261120 | 94.3% (83/88) | 35.2% | +59.1 | 0 | 0 | 0 | 112 | 750.6 | 48.9 |
| 424242 | 94.3% (83/88) | 55.7% | +38.6 | 0 | 0 | 0 | 112 | 749.7 | 48.9 |

The stock team's own score moves between runs of the same seed (17% to 59% here), so the delta is the honest number and the team score is the stable one: 94% to 99% across three seeds, with no clean cell broken and no duplicate or junk row kept on any of them. Earlier runs of this team on seed 12345 fixed all 81 cells (the previous commit's card is one of them); the run in this commit is one date cell short. One cell is the noise level of a 3B model at temperature 0.1, so I submit the latest run rather than the best one.

## 3. Feedback (the friction log)

I built this entry with a coding agent; the answers below are my observations from reviewing the cards and logs.

**Where did setup or the fight slow you down or break?**

CPU-only machine (i5-12400, no GPU). A 50-row fight takes 40-50 minutes, and the stock team always runs first. The starter's `check` stage spent about half of the request time and still broke amount cells; removing it and using column-locked stages was faster and more accurate. I raised `TIMEOUT_SECONDS` to 300 and kept batches between 1 and 8; larger batches time out or make the model confuse rows.

`make` is not installed on this Linux box, so I ran the three commands from the README directly: `uv run fight.py init-env`, `docker compose up -d`, `uv run fight.py`. That is fine, but the README's "No make?" note is Windows-only.

Ollama was running in Docker at 0.34.4, older than the 0.40.2 the kit was tested with. The kit only reports the version and does not check it. I upgraded the image to 0.40.19; the models stayed in the named volume and the digest was unchanged. A version check in preflight would make this visible before a fight.

I also reran the same team on a second machine, a Ryzen 7 8845H laptop with a Radeon 780M iGPU (Vulkan). Same Ollama version, same model digest, and the fight drops from 40-50 minutes to 13-16: the gateway and the referee are identical, only the box is faster. Two things to know if you try it: `ollama ps` is the only place that shows the model is really on the GPU (the card's machine section reports `none detected` because it only looks for `nvidia-smi`), and the compose file needs `COMPOSE_PROJECT_NAME` if you keep two copies of the kit side by side, or the second `up` takes over the first one's container.

The first fight with the shipped team lost to stock by 8.6 points on 20 rows: the `check` stage was changing amounts it should have left alone. The card's stage table showed the time split, which is how I found it.

**What did you look for in Otari (dashboard, logs, config) and not find?**

The per-key usage API and the request log are good; the card's "where the work went" table came from the referee, not the dashboard. In the dashboard I wanted a per-stage cost view and a side-by-side diff of two runs on the same seed, and a way to open one request and see its prompt and response. I used `uv run fight.py compare` for the diff instead.

**Would you put Otari in front of your own local models after this? Why or why not?**

Yes. One endpoint for local Ollama and a hosted fallback, per-key budgets, and a usage record that proves which provider served each request is exactly what I want in front of a local model. The caveats are the Docker-to-host Ollama networking (`host.docker.internal`) and the latency of a CPU-only box; neither is Otari's fault.

## 4. Video

Link: https://youtu.be/qZnBfv2oXGY (Unlisted; the same file is committed as `video.mp4` in this repo)
