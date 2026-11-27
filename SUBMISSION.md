# Submission

Fill this in, commit it to your public repo, and link the repo on DoraHacks. Your email address
goes in the DoraHacks form, not here: this file is public.

## 1. Fight card

Paste your `fight-card.md` here. Its "Requests served locally" row must show 100% for your team, the official
stock sha256 `13571dac3037`, and a clean answer-key check in the Integrity section. Run it on a second seed too if you can; judges like a delta that holds.

## Note
The best run I had is pasted here: runs/20261127T162404954568Z
Following this, I did a run for the video and results were worse.

# Fight card: Otari Fight Night

**small-batches** beat the stock team by **+25.5 points**: net repair 91.5% vs 66.0% on 50 rows (62 messy, 106 problems), preset `medium`. Generated 2026-11-27T16:29:14+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

## Machine

- OS: Linux 6.18.7-76061807-generic (x86_64)
- CPU: AMD Ryzen AI 9 HX 370 w/ Radeon 890M
- RAM: 30 GB
- GPU: NVIDIA GeForce RTX 4050 Laptop GPU (6141 MiB)
- Ollama 0.40.18, Otari 0.54.0 at http://localhost:8000

## Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams/stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5-coder:3b`, `qwen2.5:3b` |
| Net repair | 66.0% | **91.5%** (+25.5) |
| Problems fixed | 75 / 106 | 97 / 106 |
| Clean cells broken | 5 | 0 |
| Cells exactly right (reference) | 85.6% | 96.4% |
| Duplicates kept | 0 | 0 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 0 | 0 |
| Rows a model lost or garbled (kept as-is) | 11 | 1 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 49 | 37 |
| Request seconds (including failures) | 96.6 | 212.5 |
| Requests | 13 | 92 |
| Model weights loaded | 1.93 GB | 3.86 GB |
| Net repair per GB | 34.2 | 23.7 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 71.4%, vendor 40.0%, amount 100.0%, category 60.7%, note 81.8%

Repair rate per column, yours: date 100.0%, vendor 75.0%, amount 92.3%, category 92.9%, note 100.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 13 | 92 |
| Errors | 0 | 0 |
| Prompt tokens | 19067 | 40999 |
| Completion tokens | 7496 | 16605 |
| Avg gateway latency (ms) | 7419 | 2297 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| clean | qwen2.5-coder:3b | 13 | 62 | 51.7 | 0 | 0 |
| fix_case | qwen2.5-coder:3b | 5 | 61 | 52.7 | 0 | 0 |
| category | qwen2.5-coder:3b | 61 | 61 | 58.8 | 0 | 0 |
| check | qwen2.5:3b | 13 | 61 | 49.4 | 1 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| clean | 8759 | 4088 | 22.3% | 24.3% | ollama: 13 |
| fix_case | 3928 | 4165 | 14.0% | 24.8% | ollama: 5 |
| category | 13709 | 4514 | 31.6% | 27.7% | ollama: 61 |
| check | 14603 | 3838 | 32.0% | 23.2% | ollama: 13 |

Most request time: **category** (27.7%). Most tokens: **check** (32.0%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `0cc0cc7`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c, `qwen2.5-coder:3b` f72c60cabf62
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 2540
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=296707 PRESET=medium ROWS=50 make fight`. Messy file sha256 `d40e92a46033`. Team file sha256 `dc481667887d`, stock `13571dac3037`.


## 2. Team

Your `team.yml` and every prompt it uses are in the repo. The team sha256 on your card must match
them. In a few sentences: why did you split the job this way, and which stage made the difference?

- Fixing case in a sepparate step than "clean" did an ehnancement; using it in the clean step (and prompt) did not fix title case in all rows.
- Using qwen-code model also gave a better result; looks like working with a csv went better.
- I tried to triage and route so only non title case rows were sent into "fix_case" step, but that did not work as expected. I think that was the worst run.



## 3. Feedback (the friction log)

Specific beats polite.

**Where did setup or the fight slow you down or break?** Steps to reproduce if you can.

It took some time and turned fans on, but no blockers.
**What did you look for in Otari (dashboard, logs, config) and not find?**
Tokens per api key was super useful
Logs on session are really thorough

**Would you put Otari in front of your own local models after this? Why or why not?**
Yes, I'm working on storing models on k8s and Otari looks like the right gateway.
## 4. Video

Video published at: [https://youtu.be/LsPik-reZYA](https://youtu.be/LsPik-reZYA)

Fight took longer, so I had to cut a part of it.

Link to your screen recording, up to 3 minutes, with your voice: `make fight` running, your fight
card, and what you changed in `team.yml` and why.
