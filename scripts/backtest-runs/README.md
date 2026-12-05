# Backtest runs

Saved output of the AI ranking backtest (`scripts/backtest.ts`, issue
`.issues/ai-ranking-backtest/issues/01-backtest-harness.md`). Each run is:

- `<ranker>.json` — the `--json` file: `meta` (model, prompt version, window,
  day list), `aggregate`, and one record per day (rank of the Pick, hits,
  too-soon misses, brief checks, flags, full ranking). Diff two runs' files to
  compare prompt versions or models; rerun on the same days with
  `--days=<meta.days>`.
- `<ranker>.log` — the printed report: each day's top 10 with its flags, the
  per-day table, and the aggregate.
- `<ranker>-reasoning/<day>.txt` — Strata's reasoning trace per day
  (`--reasoning`).

The run files are git-ignored: they stay on the machine that made them, and
the run list below records what each one showed.

Compare two runs on the same days with
`npx tsx scripts/backtest-compare.ts <a.json> <b.json>`: aggregates side by
side, the text counts (top-10 rows that give a timing count, and how many
of those with a yardstick beside it; rows with a gap list, a Log date, a
snapshot word, a code, a name written lower case; rows that count the
Option's days while a Tag was had sooner; rows opening with the name or a
stand-in for it, quoting the household, naming a weekday; the same for the
briefs; mean row length; usable-note coverage per run), the Pick's rank per
day, top-N overlap, hit flips, top-5 occupancy per Option, never-eaten
slots, and the Pick's row in each run. The counts are the definitions every
prompt version is read against (issues 14 and 15). The timing count is a
readout, not a fault, from v19 on: the count is wanted with the usual stretch
beside it (`CONTEXT.md`, rhythm claim). The code and lowercase-name counters
are heuristics (a run file carries no codes and no list of the household's
names), and the tag-nearer counter needs the per-row timing facts run files
carry from issue 15 on (older files print n/a); the compare prints their
rows for the eye.

Measure how far repeats of one setup differ with
`npx tsx scripts/backtest-spread.ts <run.json>…`: it groups the files by
model, thinking and prompt version, and reports per day and per arm the #1
agreement, top-3 and top-5 overlap, Kendall tau, the Pick's rank range, and
hits with their range across runs, counted on the days every run has.

The mean rank caps each day's rank at 15 (`RANK_CAP` in
`scripts/backtest.ts`): a Pick ranked past #15, or left unranked, counts as
#15. The tail's order does not matter, so one unlikely Pick ranked deep (West
Coast Cafe on `2026-10-16`, #30 to #32 for Strata and the Score) cannot
outweigh a run's top rows. Hits and the median are uncapped. The means in the
run list below were recorded before the cap and stand as written;
`backtest-compare.ts` recomputes the capped mean for any saved run.

Runs so far, all on the same 20 days (`2026-10-02` … `2026-10-26`, dev DB):

- `ai-search-opus-5-5-pithy` and `-run2` — prompt v9, Opus 5.5, pithy. Two
  identical runs: the noise floor is 1 day at hit@3 and 2 at hit@5.
- `ai-search-sonnet-5-5-pithy` — prompt v9, Sonnet 5.5.
- `strata-v9` — Prepared note prompt v9, with traces.
- `ai-search-v10-opus-5-5-pithy` and `-run2` — prompt v10, Opus 5.5, pithy.
  Two identical runs: they differ by 3 days at hit@3 and 1 at hit@5.
- Prompt v10 runs are named `ai-search-v10-…` and `strata-v10` by default.
- `strata-v10` and `strata-v12` — Prepared note prompt v10 and v12 on Strata,
  with traces, over the first ten days only (`2026-10-02` … `2026-10-14`):
  7/8/8 and 5/6/10. Each stopped after its first half because the prompt
  moved on before the `--resume` half could run.
- `strata-v13` — Prepared note prompt v13 on Strata, with traces, over 18 of
  the 20 days (stopped during `2026-10-25` when v14 landed; `2026-10-25` and
  `2026-10-26` missing): 10/10/16, mean rank 5.8, 44/90 never-eaten top-5
  slots. 138 of its 180 top-10 rows were resolved by name — the rank written
  as the number — which is the shape v14's letter codes refuse.
- `strata-v14` — Prepared note prompt v14 on Strata, with traces, over the
  first 11 days (`2026-10-02` … `2026-10-15`; stopped when v15 landed):
  5/6/9, mean / median rank 5.8 / 5, 32/55 never-eaten top-5 slots,
  too-soon days 2 (`2026-10-11`, `2026-10-15`). Every reply used the letter
  codes; none was refused.
- `strata-v15` — Prepared note prompt v15 on Strata, with traces, over the
  first ten days (`2026-10-02` … `2026-10-14`) in two `--resume` parts:
  6/6/6, mean / median rank 6.9 / 2, 30/50 never-eaten top-5 slots. It
  skipped the brief on `2026-10-08`, `2026-10-09` and `2026-10-10`; the rows
  scored anyway. Strata cuts the model's thinking at 75% of `max_tokens`
  (15k of the 20k budget) with "I have thought about this long enough",
  every day of this run hit that cap, and on those three days it landed
  before the brief was planned.
- `strata-v15-xhigh-40k`, `-medium-40k` and `-low-40k` — the same on Strata
  at each `LOCAL_AI_REASONING_EFFORT`, with `LOCAL_AI_MAX_TOKENS=40000` (a 30k
  thinking cap), run a day at a time across the three: the three days that
  lost the brief, then `2026-10-02`, and stopped there. 0/2/4, 1/1/4 and
  2/3/3, mean rank 7.0, 6.8 and 5.5, against `strata-v15`'s 2/2/2 and 7.0
  on the same four days. No run hit the cap or skipped the brief. xhigh,
  the model's default, wrote 24–30k tokens and took ~15 minutes a day;
  medium 7–15k and ~6 minutes; low 8–16k and ~7 minutes.
- `prepared-v13-opus-5-5-low` — the Prepared note prompt v13 sent to Opus 5.5
  instead of Strata (`--claude`, effort low): 10/11/17 against v13 AI
  search Opus's 10/12/16, ~22s and ~2k output tokens a day. Its
  `-reasoning/` files are thinking summaries, on the 11 days it thought. On
  `2026-10-09` and `2026-10-16` it wrote rank positions in the number
  column; every row was resolved by name.
- `prepared-v14-opus-5-5-low` and `-run2` — the same on prompt v14 (letter
  codes), two identical runs: 9/11/16 and 12/13/14, mean / median rank
  6.7 / 4 and 6.5 / 3, too-soon days 3 and 2. They differ by 3 days at hit@3,
  2 at hit@5 and 2 at hit@10, wider than earlier pairs, and the Pick's rank
  swings by 15 or more on single days (`2026-10-18` #18 / #3, `2026-10-19`
  #19 / #2, `2026-10-21` #6 / #21); the #1 is the same on 16 of 20 days.
  Every reply used the letter codes; none was refused. ~21s and ~1.7k output
  tokens a day, thinking on 8 days in each.
- `prepared-v15-opus-5-5-low` and `-run2` — the same on prompt v15 (weekday
  counts out of the snapshot), two identical runs: 11/13/17 and 10/13/14,
  mean / median rank 5.0 / 3 and 9.0 / 3, too-soon days 3 and 1. The mean
  moves on the tail: `2026-10-12` #5 / #20, `2026-10-15` #6 / #22,
  `2026-10-21` #13 / #33. Averaged per pair, v15 (10.5/13/15.5) is level
  with v14 (10.5/12/15). The #1 is the same on 16 of 20 days. ~20s and
  ~1.7k output tokens a day, thinking on 12 and 9 days.
- `ai-search-v16-opus-5-5-pithy` and `ai-search-v17-opus-5-5-pithy` —
  prompts v16 and v17 (the rationale rules as one statement; v17 with the
  elapsed-time and name rules back as a clause each), Opus 5.5, pithy:
  10/13/15 and 10/12/18, mean rank 7.8 and 6.0, against v15's 12/12/17 and
  6.0. The read is on `.issues/ai-ranking-backtest/issues/13`: v16 restated
  the days-since number in 91 of 200 top-10 rows, v17 in 6; v17 ships.
- `prepared-v17-opus-5-5-low` — the Prepared note prompt v17 on Opus 5.5
  (`--claude`, effort low), in two parts (`--resume` for the last two days):
  11/11/16, mean / median rank 6.5 / 2, too-soon days 1 — level with v15.
  Elapsed-time rows 3 of 200 and weekday leads down against both v15 runs;
  rows opening with the name 132 and rows using the snapshot's words (pace,
  rhythm, spacing) 48, both up, the second from the folded-away vocabulary
  bullet. ~22s and ~1.9k output tokens a day, thinking on 16 days.
- `qwen3.8-v13` — Prepared note prompt v13 on Qwen 3.8 dense (27B, Q4_K_M,
  llama.cpp; `.env.backtest.qwen`), with traces, over the first eight days
  (`2026-10-02` … `2026-10-12`): 5/6/7, mean rank 4.8, against Strata v13's
  4/4/6 and 7.3 on the same days. 8–11 minutes a day at ~49 tok/s. It drafts
  the whole ranking in its reasoning, ~20k tokens, so it needs
  `LOCAL_AI_MAX_TOKENS=40000`: at Strata's 20k both days tried were cut off
  before the reply. Stopped when the prompt moved to v14.
- `qwen3.8-v14` — the same on prompt v14 (letter codes), over the first
  eleven days (`2026-10-02` … `2026-10-15`), in three `--resume` parts:
  6/7/8, mean rank 6.7, median 2, against Strata v14's 5/6/9 and 5.8 on the
  same days. Its misses are deliberate in the traces, not misread codes: on
  `2026-10-09` it read "back late" with an old "jen not here, save it"
  Rejection and put Mazra at #19. 6–11 minutes a day. Stopped when the
  prompt moved to v15.
- `qwen3.8-v15` — the same on prompt v15, on all 20 days in four
  `--resume` parts, at the server's default reasoning effort (`xhigh`):
  6/8/14, mean rank 9.6, median 7, against v15 Prepared Opus's 11/13/17 and
  10/13/14; behind its own v14 on the eleven days both ran (4/5/8 and 9.2
  against 6/7/8 and 6.7). Mazra is its standing miss, #19 on `2026-10-22`
  in the middle of its usual gap. `2026-10-08` came back unavailable once,
  at 25k tokens with a well-formed draft in the trace, and scored on the
  `--resume` retry (#7). 6–12 minutes a day.
- `qwen3.8-v17-low`, `-medium` and `-xhigh` — the same on prompt v17 at each
  `LOCAL_AI_REASONING_EFFORT`, on all 20 days, run a day at a time across
  the three: 11/14/17, 7/8/15 and 9/11/13, mean / median rank 6.8 / 3,
  9.1 / 7 and 9.6 / 5, against v17 Prepared Opus's 11/11/16 and 6.5. Low is
  level with Opus at hit@3 and ahead at 5 and 10; xhigh, the default, is
  ahead of its v15 run (6/8/14). Mazra is no longer the miss: #1–#3 on
  `2026-10-09` and `2026-10-22` at every effort. The too-soon days are the
  shared misses (Ninja Sushi `2026-10-18`, Leftovers `2026-10-21`, out of
  every top 10). No day unavailable or briefless. Low 2.5–4.5 minutes a
  day, medium 3–5, xhigh 6–10.

- `strata-v17-low-40k`, `-medium-40k` and `-xhigh-40k` — Prepared note
  prompt v17 on Strata at each effort with a 40k budget, with traces: low
  11/11/13, mean / median rank 7.8 / 2 on all 20 days; medium and xhigh
  stopped short of the 20 (xhigh at 14). Read in issue 14 and re-counted
  in issue 15.
- `strata-v18-low-40k` and `-medium-40k` — the same on prompt v18: low
  7/9/11, mean / median rank 9.9 / 6 on all 20 days, behind its v17 at
  every hit level; medium 2/4/11 and 7.5 / 8 over 13 days. `qwen3.8-v18-low`
  — Qwen 3.8 dense on v18 at low: 7/7/12, 8.2 / 6, two days unusable.
  `prepared-v18-opus-5-5-low` — v18 on Opus 5.5 low: 12/13/16, 6.6 / 3.
  `ai-search-v18-opus-5-5-pithy` — AI search v18 on Opus pithy: 9/11/15,
  6.7 / 4. The text counts of all of them against v17, with the issue 15
  counters, are the baseline table in `plans/old/prompt-tweaks-v19.md`: v18 cut
  the leaks (gap lists, Log dates, tag syntax, codes, lowercase names) and
  halved the quotes, with every row shorter.
- `strata-v19-low-40k` — Prepared note prompt v19 (the count and the usual
  stretch, issue 15) on Strata at low with a 40k budget, with traces, on the
  same 20 days: stopped during its first day, before approval. Rerun with
  `--resume` once approved.
- `prepared-v19-opus-5-5-low` and `ai-search-v19-opus-5-5-pithy` — v19 on
  Opus 5.5, Prepared at low and AI search pithy, on the same 20 days:
  11/12/18, mean / median rank 5.5 / 3, and 11/11/15, 7.7 / 2. The read is
  issue 15's comment: the count-and-stretch line is the norm (144 and 115
  timing lines of 200, 85 and 56 with a yardstick), leaks at zero, rows
  longer, ranking within noise of v18.
- `prepared-v21-qwen3.8-low-r1` … `-r5` — Prepared note prompt v21 on Qwen
  3.8 dense at low, five repeats (`--repeat=5`), ~230s and ~9.5k tokens a
  day. Read with `backtest-spread.ts`: 7.8 / 10.0 / 16.0 (runs 7–9, 9–12,
  15–17), capped mean rank 6.2 (5.5–6.6); run pairs agree on the #1 on 7.0
  of 20 days, share 3.0 of their top 5, tau 0.57. That spread is the noise
  floor: a prompt change has to move more than about 2 hits, or a place of
  mean rank, to show on one run.
- `rank-v21-qwen3.8-low-r1` … `-r5`, `rank-v21-qwen3.8-off-r1` … `-r5`,
  `rank-v21-qwen3.8-off-t0-r1` and `-r2` — the rank-only ranker (prompt v21
  with the brief and rationales taken out, codes alone), since removed
  (`plans/old/remove-rank-only.md`). At low: ~220s and ~9.1k tokens a day,
  no cheaper, since reasoning is the cost; 8.4 / 10.6 / 14.2, mean rank 6.6,
  #1 agreement 7.9, top-5 3.1, tau 0.54, so no steadier or better than with
  text. Thinking off: ~40s a day but 6.0 / 8.0 / 13.0, 8.0, tau 0.40.
  Thinking off at temperature 0: steady (#1 on 19 of 20, tau 0.98) and worst,
  5.5 / 8.0 / 10.0, 9.0, so the spread is not just sampling. The `-day22`
  and `-probe` files, and five Opus 5.5 rank-only repeats of `2026-10-22`
  (2–3s, 91 tokens), were single-day probes. All are in `removed-setups/`.

Fireworks models, through its Anthropic-compatible endpoint, on the same 20
days: `ANTHROPIC_BASE_URL=https://api.fireworks.ai/inference`, a Fireworks key
as `ANTHROPIC_API_KEY`, the model as `AI_MODEL`, and a long `AI_TIMEOUT_MS`.
Thinking there is on or off and nothing between: `output_config.effort`,
`budget_tokens` and `reasoning_effort` are accepted but did not shorten
DeepSeek's or GLM's thinking. Hits are hit@3/5/10 out of 20.

- `ai-search-v11-deepseek-v4p1-flash-pithy` — prompt v11, DeepSeek V4.1
  Flash, thinking off: 7/9/14 against v11 Opus's 10/13/17. Taqueria Mi
  Durango in its top 5 on all 20 days, eaten on one.
- `ai-search-v11-deepseek-v4p1-flash-low-pithy` — the same with thinking on,
  stopped after 2 days: ~17k tokens and ~2 minutes a day.
- `ai-search-v12-kimi-k3-off-pithy` — prompt v12, Kimi K3, thinking off:
  11/11/16 against v12 Opus's 13/13/17. On `2026-10-25` it spent the whole
  10k `max_tokens` and wrote no ranking.
- `ai-search-v12-kimi-k3-low-pithy` — Kimi K3, thinking on (`AI_EFFORT=low`,
  32k `max_tokens`): 13/15/18, 32s a day (70s at most) against Opus's 13s.
- `ai-search-v12-glm-5p3-low-pithy` — GLM 5.3, thinking-only (Fireworks
  rejects `disabled`): 9/10/16, 19s a day. Left the Pick out of its ranking
  on `2026-10-09`.
- `prepared-v22-<model>-low` — Prepared note prompt v22 on four Fireworks
  models through the `LOCAL_AI_*` path (`LOCAL_AI_BASE_URL` the
  OpenAI-compatible `https://api.fireworks.ai/inference/v1`,
  `LOCAL_AI_REASONING_EFFORT=low`, `LOCAL_AI_MAX_TOKENS=40000`), on the
  same 20 days. `glm-5p3-flash` 7/7/11, mean / median rank 7.8 / 7, 17s
  and ~2.2k tokens a day; `deepseek-v4p1-flash-1017` 12/13/15, 5.3 / 2,
  68s and ~15.5k; `qwen3p8-2p4t-a95b` 11/13/17, 5.0 / 3, 43s and ~7.4k;
  `qwen3p8-max` 10/12/18, 5.3 / 3, 43s and ~6.5k. Against v21 Qwen 3.8
  dense low (7.8 / 10.0 / 16.0 over five repeats) the three larger models
  sit at or above its range at hit@3, inside it at hit@10. Fireworks cuts
  the Qwen 3.8 thinking short ("I have to give the solution based on the
  reasoning directly now") on 16 of 20 days in each run; three days (Max `2026-10-09`
  and `2026-10-11`, 2.4T `2026-10-18`) came back unavailable and scored on
  the `--resume` retry.
- `prepared-v22-qwen3.8-low` — the same prompt on local Qwen 3.8 dense at
  low (`.env.backtest.qwen`), one run: 8/9/14, mean / median rank 7.0 / 6,
  58/100 never-eaten top-5 slots, ~270s and ~9.6k tokens a day. Against
  its v21 repeats (7–9 / 9–12 / 15–17, mean rank 5.5–6.6, 42–51
  never-eaten slots) it is inside the range at hit@3 and hit@5, below it at
  hit@10, mean rank and never-eaten slots. v22's fix (a condition read at
  its newest word) is a case these 20 days do not exercise, so the run
  checks nothing broke; the Fireworks gains above are the models.
- `prepared-v22-qwen3.8-abliterated-low` — the same again on the model the
  llama.cpp box served on 2026-11-17 (`qwen3.8`, loading
  Huihui-Qwen3.8-27B-abliterated UD-DW-Q4_K_M), at low with a 40k budget,
  with traces, in two `--resume` parts: 8/11/15, mean / median rank
  6.5 / 5, 57/100 never-eaten top-5 slots, too-soon days 1 (Thai Nakorn #5
  on `2026-10-20`), ~275s and ~9.6k tokens a day (200–560s). Level with
  `prepared-v22-qwen3.8-low` at hit@3, ahead by 2 at hit@5 and 1 at hit@10,
  half a place better on mean rank. Hits and mean rank sit inside the v21
  repeats' range, so the model swap is within noise; never-eaten slots stay
  above it (42–51), as in the earlier v22 run. No day unavailable or
  briefless. The deep misses are long
  gaps (Mollie Stone's #24, Local Kitchens #26, West Coast Cafe #12) and two
  Picks early in their rhythm (Ninja Sushi `2026-10-18`, Leftovers
  `2026-10-21`, both #16).
- `prepared-v22-qwen4-35b-low` — the same on the model the box served from
  2026-12-04, `qwen4-35b` (unsloth Qwen4-35B-A3B UD-Q4_K_M, MoE, 65k
  context), at low with a 40k budget, with traces, in four `--resume`
  parts (`.log`, `.part2` … `.part4.log`; three server restarts cut a day
  each, retried): 11/13/16, mean / median rank 5.0 / 2, 50/100 never-eaten
  top-5 slots, too-soon days 1 (Quiche #1 on `2026-10-11`, Rejected that
  day as too soon). Above the v21 Qwen 3.8 repeats at hit@3 (7–9) and hit@5
  (9–12), inside at hit@10 and never-eaten slots, better on mean rank
  (5.5–6.6); level with the Fireworks Qwen 3.8 2.4T and Max runs above.
  Two days came back in catalog order, the Options listed alphabetically
  (`2026-10-12` #19, `2026-10-13` #35), scored as misses; no Qwen 3.8 run
  did that. ~12.3k tokens a day; ~90 tok/s, 1.5–3 minutes a day, on a
  healthy server. The llama.cpp server slowed to 16–40 tok/s after four or
  five long requests and stayed slow until restarted; relaunched with
  `--cache-ram 0 --ctx-checkpoints 0` it held ~90 tok/s for the last eight
  days.
- `prepared-v23-qwen4-35b-low` — prompt v23 (rows in the model's own order,
  not the checklist's; the app now refuses a catalog-order reply) on the
  same model and setup, one run on the relaunched server: 10/12/14, mean /
  median rank 6.2 / 2, 45/100 never-eaten top-5 slots, too-soon days 1
  (Thai Nakorn #4 on `2026-10-20`), catalog-order days 0 against v22's 2.
  `2026-10-13`, catalog order and #35 under v22, has Thai Nakorn #2. Against
  v22 it is one hit down at 3 and 5, two at 10, and 1.2 places behind on
  mean rank, at about the edge of one run's noise: the deep misses moved
  (`2026-10-10` #2 → #21, `2026-10-16` #13 → #31). ~10.3k tokens and ~2
  minutes a day at ~85 tok/s; the server held its speed for all 20.
- `prepared-v23-qwen4-35b-low-run2` — a repeat of it: 9/10/13, mean /
  median rank 7.2 / 5, 57/100 never-eaten slots, catalog-order days 0.
  The two v23 runs (`backtest-spread.ts`): 9.5 / 11.0 / 13.5, mean rank
  6.7 (6.2–7.2), same #1 on 7 of 20 days, tau 0.45. Both sit below the
  one v22 run at every hit level and on mean rank, by more than they
  differ from each other; both put `2026-10-10` (#2 under v22) at #20–21
  and `2026-10-11` (#4) at #15.
- `prepared-v22-qwen4-35b-low-run2` — a repeat of the v22 run, from the
  code before v23 (`c12b797`): 11/12/16, mean / median rank 5.4 / 2,
  46/100 never-eaten slots, catalog-order days 0 (the first run had 2).
  The v22 pair: 11.0 / 12.5 / 16.0, mean rank 5.2 (5.0–5.4), same #1 on 8
  of 20, tau 0.44; the v23 pair: 9.5 / 11.0 / 13.5, 6.7 (6.2–7.2). The
  ranges do not overlap at hit@3, hit@10 or mean rank, so v23's wording
  costs ranking; `2026-10-10` is #2 and #4 under v22, #20 and #21 under
  v23. Under v22 the catalog-order slip came on 2 of 40 days.
- `prepared-v22-qwen4-35b-low-run3` and `prepared-v23-qwen4-35b-low-run3`
  — a third run of each (2026-12-05, ~89 tok/s throughout): v22 11/14/14,
  mean / median rank 5.8 / 2, too-soon days 3, catalog-order days 0; v23
  9/9/11, 8.3 / 8, too-soon days 2, catalog-order days 0. The three of
  each (`backtest-spread.ts`): v22 11.0 / 13.0 / 15.3, mean rank 5.4
  (5.0–5.8), same #1 on 8 of 20, tau 0.45; v23 9.3 / 10.3 / 12.7, 7.2
  (6.2–8.3), same #1 on 7, tau 0.41. The ranges stay apart at hit@3
  (11–11 against 9–10) and mean rank, and touch at hit@5 (12) and hit@10
  (14): v23's wording costs about two hits at each level and two places of
  mean rank. Taking the two catalog-order days out of every run widens the
  gap. Under v22 the slip came on 2 of 60 days. Prompt v24 restores v22's
  wording and keeps the app's refusal of a catalog-order reply.
- `.part1.log` / `.part2.log` — a run made in two halves, the second with
  `--resume`.

Three of the hits above are artefacts. Through prompt v13 the snapshot
numbered Options `1..N`, so a model that wrote its rank position where the
number belonged produced a valid row, and a ranking written that way read as
the Catalog in alphabetical order; the Pick scored a hit whenever it sat early
in the alphabet. `strata-v9` on `2026-10-02`, `strata-v12` on `2026-10-08`
(every row `rank|number|name|rationale`) and
`ai-search-v12-glm-5p3-low-pithy` on `2026-10-08` are such days, each counted
as hit@5; GLM's `2026-10-10` and `strata-v9`'s `2026-10-14` were the same
shape without the hit. From v14 Options carry letter codes, so a rank written
as a code resolves to nothing and the reply is refused instead (ADR-0013,
`.issues/ai-ranking-backtest/issues/05`). The `catalogOrder` flag stays as
the sentinel.
