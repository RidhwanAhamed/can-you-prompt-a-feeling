# Can you prompt a feeling?

**Measuring Affective Controllability in Text-to-Audio Generative Models**

Generative AI course project, BITS Pilani Dubai Campus, December 2026.
Ridhwan Ahamed and Mariah Shania.

AI music is sold for sleep, focus and wellbeing, where the point of a prompt is a feeling. This project tests whether a text-to-music model delivers the feeling it is asked for, in English, Arabic and Hindi, and whether translation or a prompt-writing agent can fix what the test finds.

## Headline

MusicGen small follows the mood and energy of an English request. It ignores the same request written in Arabic or Hindi, because its tokenizer turns every one of those prompts into the same unknown tokens. Translating the request into English first restores control.

| Question | Result |
|---|---|
| Is the automatic judge any good? | Energy r 0.815 (96% of the listener ceiling), mood r 0.640 (78%), on 991 rated clips, always scored on a generator the judge never heard |
| Does MusicGen follow the request? | English: rho 0.42 for energy, 0.55 for mood. Arabic: 0.12 and 0.09. Hindi: 0.17 and -0.01 |
| Why? | All 24 Arabic and Hindi prompts tokenize to `<unk> <unk>`. The model cannot read them |
| Does translating first help? | Yes: rho 0.64 for energy and 0.48 for mood on the same requests |
| Does the agent beat translation? | No measurable difference with 24 requests per route |
| Does stronger guidance help? | Mood rho rises from 0.29 to 0.72 and samples become more alike. Energy flattens toward neutral |
| Is the agent's reply honest? | A checker caught 479 of 500 planted false numbers. 11 of 24 replies told the user the clip missed |

Full tables with 95% intervals are in `results/` and in the two reports.

## What is here

| Path | What it is |
|---|---|
| `prompt_a_feeling_endsem.ipynb` | The whole build in one Colab notebook, saved with the outputs of the full run on 13 Dec 2026 |
| `results/` | Result tables as CSV, per-clip scores, the 24 prompts the agent kept, and `results.json`. See `results/README.md` |
| `figures/` | The four charts: judge accuracy, language, routes, guidance |
| `reports/` | Technical report and Responsible-AI evaluation report, as Markdown and PDF |
| `demo_quickstart.ipynb` | The app only, ready in about 8 minutes |
| `cache/` | Cached AImoclips features and metadata that the quick start loads. No audio |
| `LICENSES.md` | Licences of every model and dataset used |

Generated audio is not in the repository. Every clip is regenerated from a fixed seed when the notebook runs.

## How it works

| Part | What it does | Model |
|---|---|---|
| Generator | Text prompt to a 10-second clip | `facebook/musicgen-small` |
| Main judge | Predicts energy and mood (1 to 9) from an audio embedding | `laion/clap-htsat-unfused` + ridge regression |
| Check judge | Same prediction from 24 acoustic features, no CLAP | librosa + ridge regression |
| Translator | Arabic or Hindi request to English | `facebook/nllb-200-distilled-600M` |
| Agent | Writes 4 English prompts, generates 4 clips, keeps the closest, reports the judge's reading | `Qwen/Qwen2.5-1.5B-Instruct`, CLAP, the judge |

The judge is trained and tested on [AImoclips](https://github.com/HunRotation/AImoclips) (991 rated clips from 6 music generators), leaving one generator out each time. The judge never chooses a clip, so it never grades its own choice. The agent's reply is a template filled only with numbers the judge produced, and a checker rejects any other number.

## Try the app in 6 minutes

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RidhwanAhamed/can-you-prompt-a-feeling/blob/main/demo_quickstart.ipynb)

`demo_quickstart.ipynb` starts only the app. It loads cached features and scores from this repository, fits the same judge with the same code, and prints a public link. Choose a T4 GPU, then Run all.

## Run the full build

1. Open `prompt_a_feeling_endsem.ipynb` in Google Colab.
2. Runtime, Change runtime type, **T4 GPU**.
3. Runtime, Run all. A cold run takes about 60 minutes. If you allow the Google Drive prompt in step 0, clips and features are cached and later runs take about 25 minutes.
4. The cell titled "12 · Gradio demo" prints a public link. Type a request in Arabic, Hindi or English. Each request takes about 30 seconds.

| Notebook step | Output |
|---|---|
| 0 to 2 | Setup, config, MusicGen and CLAP |
| 3 | Judge accuracy against listeners, per generator |
| 4 | 180 audit clips (3 languages) and 180 guidance-sweep clips |
| 5 | Report card: follows, stays in lane, repeats, includes |
| 6 to 7 | Translator and prompt writer, then the translated and agent routes |
| 8 | Agent replies, number checker, planted-number test |
| 9 to 10 | Five bets, charts, `results.json` |
| 11 | Audit kit: score any folder of clips |
| 12 | Gradio demo |
| 13 | Tokenizer check: how MusicGen reads each prompt |

## Audit your own clips

After steps 0 to 3 have run:

```python
audit_folder("/content/my_clips", out_csv="my_scores.csv")
```

Any folder of `.wav` files in, mood and energy from both judges out.

## Status of the evidence

| Result | Runs behind it | Agreement |
|---|---|---|
| Judge accuracy, overall and per generator | 8, 10 and 13 Dec 2026 | Identical to every printed digit |
| Language and guidance tables, intervals included | 8, 10 and 13 Dec | Identical to every printed digit |
| Routes, five bets, reply checker | 8 and 13 Dec | Identical to every printed digit |
| Tokenizer check (notebook step 13) | 10 and 13 Dec | `T5Tokenizer`, vocabulary 32,100. Every Arabic and Hindi prompt gives ids `[3, 2, 3, 2, 1]`. `happy music` gives `[1095, 723, 1]` |

The 13 Dec run was a full run from an empty Colab disk, 480 clips, about 60 minutes on a T4. The notebook fixes its seeds, so matching reruns show the pipeline is reproducible. They are not extra samples: the route results still rest on 24 requests per route.

The app ran end to end on real weights on 13 Dec 2026, on a free Colab T4, from `demo_quickstart.ipynb`. It was up about 6 minutes after Run all. Four requests typed into the public link each returned a clip, the four prompts and a checked reply in 20 to 26 seconds. The record is `results/live_demo_13dec.json`.

## Limits

- One generator. The language result is shown for MusicGen small and its T5 tokenizer.
- One agent run of 24 requests per route, so the route intervals are wide.
- The agent's clip selector and the main judge both use CLAP. The check judge does not confirm a gain from selection.
- The judge is trained on AI-made music only, and its readings are compressed toward the middle of the scale.
- The Arabic and Hindi wording has not been reviewed by a native speaker.
- The app matches a free-text request to the nearest of 12 test feelings to decide the last sentence of its reply. That match is crude. In the live test it read an Arabic workout request as "anxious", and the note in that reply was wrong. The judge's readings are unaffected, and so is every experiment.

## Licences

MusicGen and NLLB weights are CC BY-NC 4.0, so this project is non-commercial. See `LICENSES.md`.
