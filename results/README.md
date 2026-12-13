# Results

All numbers are from MusicGen small on a free Colab T4. Energy is arousal and mood is valence, both on a 1 to 9 scale. Intervals are 95% bootstrap intervals, 1,000 resamples by clip.

| File | What it holds | From the run on |
|---|---|---|
| `judge_accuracy.csv` | Both judges against listener averages on 991 AImoclips clips, leave one generator out | 8 Dec (same on 10 and 13 Dec) |
| `judge_per_model.csv` | The same, per held-out generator | 8 Dec (same on 10 and 13 Dec) |
| `report_language.csv` | English, Arabic and Hindi prompts, main judge | 8 Dec (same on 10 and 13 Dec) |
| `report_language_check_judge.csv` | The same table from the check judge, which never uses CLAP | 8 Dec (same on 13 Dec) |
| `report_guidance.csv` | Guidance 1.5, 3, 6 and 12 on English prompts | 8 Dec (same on 10 and 13 Dec) |
| `report_routes.csv` | As written, machine-translated and agent routes, main judge | 8 Dec (same on 13 Dec) |
| `report_routes_check_judge.csv` | The same table from the check judge | 8 Dec (same on 13 Dec) |
| `five_bets.csv` | Each bet, its test, the estimate and its status | 8 Dec (same on 13 Dec) |
| `agent_kept_clips.csv` | The 24 prompts the agent kept, with CLAP match and the judge's readings | 8 Dec (same on 13 Dec) |
| `agent_replies.csv` | The 24 replies the agent wrote, one per Arabic or Hindi request | 13 Dec |
| `translations.csv` | What the translator made of each of the 24 Arabic and Hindi requests | 8 Dec (same on 13 Dec) |
| `checks.json` | Number checker, mismatch counts, judge error, ceilings, clip counts | 8 Dec (same on 13 Dec) |
| `results.json` | The notebook's own results file, the source for the charts | 8 Dec (same on 13 Dec) |
| `live_demo_13dec.json` | Four requests typed into the running app: the prompts it wrote, the CLAP matches, both judges' readings, the reply and the seconds it took | 13 Dec |
| `scores.csv` | One row per clip for all 480 clips (360 audit and guidance-sweep, 24 translated, 96 agent): prompt, intended values, readings from both judges, CLAP match and whether the agent kept the clip | 13 Dec (the 360 rows also saved on 10 Dec are identical) |

"Same" means the rerun printed the same text, digit for digit. The notebook fixes its seeds, so a rerun repeats the same clips. That shows the pipeline is reproducible. It is not a second sample: the route results still rest on 24 requests per route.

Column names in `scores.csv`: `gt_valence` and `gt_arousal` are the intended values from AImoclips. `valence` and `arousal` are the main judge. `valence_check` and `arousal_check` are the check judge. `route` is `native`, `translated` or `agent`. `clap_match` and `selected` are filled for agent clips only.
