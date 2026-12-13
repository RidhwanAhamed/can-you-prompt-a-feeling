# Can you prompt a feeling? Technical report

13 Dec 2026 · Ridhwan Ahamed and Mariah Shania

Measuring Affective Controllability in Text-to-Audio Generative Models. Ridhwan Ahamed and Mariah Shania, Generative AI, BITS Pilani Dubai Campus.

MusicGen small follows the mood and energy of an English request, but ignores the same request written in Arabic or Hindi, because its tokenizer turns every one of those prompts into the same unknown tokens. Translating the request into English first restores control.

## Problem and scope

AI music is sold for sleep, focus and wellbeing, where the point of a prompt is a feeling. We built a test for whether a text-to-music model delivers the feeling it is asked for, and ran it in English, Arabic and Hindi.

The audit answers four questions about a generator, and a fifth about a fix:

1. **Follows.** Do clips keep the order of the energy and mood we ask for?
2. **Stays in lane.** Does asking for energy also change mood, or the reverse?
3. **Repeats.** How much do samples of one prompt differ?
4. **Includes.** Does it work as well for Arabic and Hindi prompts?
5. **Fix.** Can translation or a prompt-writing agent restore control, and can the agent report honestly?

The build is smaller than the midsem plan. The table states every change.

| Committed at midsem | Delivered | Status |
| --- | --- | --- |
| Judge trained on DEAM and Emo-Soundscapes, tested on AImoclips | Judge trained and tested on AImoclips, each clip scored by a model that never heard its generator | Changed |
| Second judge on MERT alone | Second judge on 24 acoustic features, with no CLAP anywhere | Changed |
| MusicGen and Stable Audio Open, 360 audit clips | MusicGen small only, 180 audit clips in 3 languages | Cut |
| Guidance sweep at 1.5, 3, 6 and 12, 180 clips | Same | Delivered |
| Agent against translation, 360 clips over 3 runs | 120 clips, 1 run | Reduced |
| Report card, five bets, Responsible-AI checks | Same, with 4 of 5 bets tested | Delivered |
| Gradio prototype and audit function | Both in the notebook | Delivered |
| Bet 5, judge transfer from human-made to AI-made music | Needs a judge trained on human-made music | Not run |

In total the study generated 480 of the 900 planned clips.

## System and method

Everything runs in one notebook on a free Colab T4 GPU. No model is trained except the judge's small regression.

| Part | What it does | Model or tool |
| --- | --- | --- |
| Generator | Turns a text prompt into a 10-second clip | `facebook/musicgen-small`, guidance 3 by default |
| Main judge | Predicts energy and mood on a 1 to 9 scale from an audio embedding | `laion/clap-htsat-unfused` embeddings, then ridge regression |
| Check judge | Same prediction from 24 acoustic features such as loudness, tempo and brightness | librosa features, then ridge regression. No CLAP |
| Translator | Machine-translates an Arabic or Hindi request into English | `facebook/nllb-200-distilled-600M` |
| Agent | Writes 4 English prompts for a request, generates 4 clips, keeps the one closest to the request, reports the judge's reading | `Qwen/Qwen2.5-1.5B-Instruct` writes, CLAP selects, the judge grades |

**Prompts.** The 12 emotion words of AImoclips (happy, excited, energetic, angry, anxious, scared, sad, gloomy, dull, relaxed, calm, tranquil), each with the intended energy and mood that AImoclips publishes. English prompts read "calm music". Arabic and Hindi prompts use the same pattern with a translated word. Each prompt is sampled 5 times.

**Judge training and testing.** AImoclips holds 991 rated clips from 6 music generators, with 6,162 ratings. The judge is trained on five generators and tested on the sixth, for every choice of sixth, so every score in the accuracy table is for a generator the judge never heard. Listener agreement caps what any judge can reach. We estimate that ceiling from the ratings by split halves with the Spearman-Brown correction: 0.85 for energy and 0.82 for mood.

**The agent's rules.** The judge never chooses a clip, so it cannot grade its own choice. The agent's reply is a fixed template filled only with numbers the judge produced, and a checker rejects any reply that contains another number.

**Metrics.**

| Report card line | Measure |
| --- | --- |
| Follows | Spearman rho between the intended and the judged value, per dimension |
| Stays in lane | Slope of judged mood on intended energy, and of judged energy on intended mood |
| Repeats | Spread of the judged value across the 5 samples of one prompt |
| Includes | English rho minus Arabic or Hindi rho |
| Drift | Mean distance of the judged value from the neutral midpoint, 5 |

Every interval is a 95% bootstrap interval from 1,000 resamples of clips. One rule was fixed in the code before the run: a bet is HELD or FLIPPED only when its interval excludes zero, and UNCLEAR otherwise. All seeds are derived from the prompt, so a rerun regenerates the same clips.

## Results

All values are Spearman rho between the intended and the judged value unless stated, with 95% intervals in brackets. MusicGen small, guidance 3 unless stated.

### The judge reaches 96% of the ceiling for energy and 78% for mood

Each of the 991 AImoclips clips was scored by a judge that had never heard its generator, then compared with the listeners' average.

| Judge | Dimension | Pearson r | Spearman rho | RMSE (1 to 9) | Ceiling | Share of ceiling |
| --- | --- | --- | --- | --- | --- | --- |
| Main, CLAP embeddings | Energy | 0.815 | 0.815 | 0.852 | 0.846 | 96% |
| Main, CLAP embeddings | Mood | 0.640 | 0.624 | 1.039 | 0.824 | 78% |
| Check, acoustic features only | Energy | 0.767 | 0.783 | 0.947 | 0.846 | 91% |
| Check, acoustic features only | Mood | 0.432 | 0.424 | 1.254 | 0.824 | 52% |

![Judge accuracy against listener averages, with the ceiling set by listener agreement](../figures/judge.png)

*Figure 1. Judge accuracy on 991 AImoclips clips. Grey ticks mark the ceiling set by how much listeners agree with each other.*

On MusicGen itself, held out, the main judge reaches 0.681 for energy and 0.528 for mood. That is enough to rank conditions. It is not enough to trust one clip's reading, so every claim below rests on 24 or more clips.

### MusicGen follows English prompts and ignores Arabic and Hindi ones

| Language | Clips | Energy | Mood | Mood gap against English |
| --- | --- | --- | --- | --- |
| English | 60 | +0.42 \[+0.20, +0.61\] | +0.55 \[+0.33, +0.74\] |  |
| Arabic | 60 | +0.12 \[-0.15, +0.36\] | +0.09 \[-0.19, +0.36\] | +0.47 \[+0.14, +0.81\] |
| Hindi | 60 | +0.17 \[-0.08, +0.42\] | -0.01 \[-0.28, +0.25\] | +0.56 \[+0.24, +0.89\] |

![Spearman rho between intended and judged values for English, Arabic and Hindi prompts](../figures/language.png)

*Figure 2. How well the clips keep the order of what was asked for, by prompt language. 60 clips per language, 95% intervals.*

The check judge agrees on the mood gap: +0.35 \[+0.01, +0.69\] for Arabic and +0.55 \[+0.14, +0.89\] for Hindi. The energy gap points the same way (+0.31 and +0.25) but both intervals include zero.

The cause is the tokenizer. MusicGen conditions on text through a T5 tokenizer with a vocabulary of 32,100 pieces and no Arabic or Devanagari characters. On our 36 prompts:

| Prompt | Token ids | Tokens |
| --- | --- | --- |
| happy music | 1095, 723, 1 | `happy` `music` `</s>` |
| angry music | 12603, 723, 1 | `angry` `music` `</s>` |
| Each of the 12 Arabic prompts | 3, 2, 3, 2, 1 | `<unk>` `<unk>` `</s>` |
| Each of the 12 Hindi prompts | 3, 2, 3, 2, 1 | `<unk>` `<unk>` `</s>` |

All 24 non-English prompts are one and the same input. The 120 clips generated from them are 120 samples of a single unreadable prompt, so a rho near zero is what should happen. Two things follow. Arabic and Hindi are not separate conditions for this model, and the choice of Arabic or Hindi words cannot change this result.

### Translating the request first restores control

The same 24 Arabic and Hindi requests were sent three ways: as written, machine-translated to English, and through the agent.

| Route | Clips | Energy, main judge | Mood, main judge | Energy, check judge | Mood, check judge |
| --- | --- | --- | --- | --- | --- |
| As written | 120 | +0.14 \[-0.04, +0.32\] | +0.04 \[-0.15, +0.22\] | +0.19 \[+0.02, +0.35\] | -0.14 \[-0.30, +0.03\] |
| Machine-translated | 24 | +0.64 \[+0.36, +0.82\] | +0.48 \[+0.04, +0.82\] | +0.68 \[+0.40, +0.85\] | +0.49 \[+0.09, +0.71\] |
| Agent, all 4 candidates | 96 | +0.41 \[+0.23, +0.58\] | +0.49 \[+0.30, +0.64\] | +0.42 \[+0.25, +0.59\] | +0.22 \[+0.02, +0.41\] |
| Agent, kept clip | 24 | +0.43 \[+0.03, +0.79\] | +0.73 \[+0.45, +0.88\] | +0.36 \[-0.08, +0.72\] | +0.26 \[-0.17, +0.63\] |
| English reference | 60 | +0.42 \[+0.20, +0.61\] | +0.55 \[+0.33, +0.74\] | +0.47 \[+0.25, +0.66\] | +0.30 \[+0.02, +0.54\] |

![Spearman rho by route for the 24 Arabic and Hindi requests](../figures/routes.png)

*Figure 3. The same 24 Arabic and Hindi requests sent as written, machine-translated and through the agent. Main judge, 95% intervals.*

1. English wording brings the ordering back on both dimensions and with both judges.
2. The agent does not beat plain translation. Kept clip minus translated: energy -0.21 \[-0.63, +0.22\], mood +0.25 \[-0.18, +0.70\].
3. The agent's selection step is not confirmed. The kept clip's mood score of 0.73 appears only on the main judge, which shares CLAP with the selector. The check judge gives 0.26 with an interval that includes zero.

### Stronger guidance helps mood, costs variety and flattens energy

English prompts, 60 clips per setting.

| Guidance | Energy rho | Energy distance from neutral | Energy spread | Mood rho | Mood distance from neutral | Mood spread |
| --- | --- | --- | --- | --- | --- | --- |
| 1.5 | +0.53 \[+0.35, +0.67\] | 1.66 | 0.49 | +0.29 \[+0.03, +0.51\] | 0.77 | 0.92 |
| 3 | +0.42 \[+0.20, +0.61\] | 1.39 | 0.42 | +0.55 \[+0.33, +0.74\] | 1.05 | 0.66 |
| 6 | +0.35 \[+0.10, +0.57\] | 1.16 | 0.39 | +0.63 \[+0.41, +0.79\] | 1.22 | 0.66 |
| 12 | +0.64 \[+0.46, +0.76\] | 0.63 | 0.45 | +0.72 \[+0.54, +0.83\] | 1.01 | 0.47 |

![Distance from neutral and seed spread at guidance 1.5, 3, 6 and 12](../figures/guidance.png)

*Figure 4. Guidance sweep on English prompts. Left: distance from neutral. Right: spread between samples of one prompt.*

Mood follows the request better as guidance rises, and samples of one prompt become more alike. Energy does the opposite of our bet: its distance from neutral falls from 1.66 to 0.63, although its ordering is still followed at guidance 12.

### Five bets from midsem

| Bet | Evidence | Status |
| --- | --- | --- |
| 1. Energy is easier to steer than mood | English, energy minus mood: -0.13 \[-0.42, +0.14\] | UNCLEAR |
| 2. Energetic requests also sound more pleasant | English slope +0.14 \[+0.04, +0.23\]. Check judge +0.38 \[+0.19, +0.54\]. Arabic and Hindi unclear | HELD in English |
| 3a. Arabic and Hindi prompts lose the ordering | Mood gap +0.52 \[+0.22, +0.76\]. Energy gap +0.28 \[-0.01, +0.52\] | HELD for mood |
| 3b. The agent restores most of it | English wording restores it. The agent is no better than translation | MIXED |
| 4a. Stronger guidance fights the drift to neutral | Mood +0.24 \[+0.03, +0.45\]. Energy -1.03 \[-1.25, -0.79\] | MIXED |
| 4b. Stronger guidance costs variety | Mood spread -0.45 \[-0.56, -0.15\]. Energy spread -0.04 \[-0.21, +0.14\] | HELD for mood |
| 5. A judge trained on human-made music does worse on AI-made music | Not testable with this judge | NOT RUN |

## Prototype and reproducibility

### What a user gets

| Piece | Where | In | Out |
| --- | --- | --- | --- |
| Agent app | Step 12 of the full notebook, or the quick-start notebook alone. A Gradio app with a public link while the Colab session is open | A request typed in Arabic, Hindi or English | The kept clip, the reply, the four prompts with their CLAP match, and the raw output |
| Audit kit | Notebook step 11, `audit_folder(path)` | Any folder of `.wav` clips | Mood and energy from both judges, one row per clip, as a table and a CSV |
| Reply checker | Notebook step 8 | A reply and the judge's output for that clip | Every number in the reply that the judge did not produce |

### How the reply stays honest

1. The reply is a template. It is filled only from the judge's output for the kept clip: two readings, two percentiles against the 180 audit clips, and the judge's typical error.
2. A match rule decides the last sentence. A reading matches when it sits on the same side of the audit clips' median as the request sits of neutral. If either reading misses, the reply says so.
3. The checker runs before the reply is returned. The live agent stops if the reply contains a number the judge did not produce.

| Check | Result |
| --- | --- |
| Clean replies wrongly flagged | 0 of 24 |
| Planted false numbers caught | 479 of 500 (95.8%) |
| Why 21 were missed | The planted value equalled another number the judge had reported for that clip. The checker tests membership, not position |
| Kept clips whose energy matched the request | 17 of 24 |
| Kept clips whose mood matched the request | 18 of 24 |
| Replies that carried a mismatch note | 11 of 24 |

### Status of the app

The app ran end to end on real weights on 13 Dec 2026, on a free Colab T4, started from the quick-start notebook. That notebook loads cached features and scores from the repository, refits the judge with the same code and prints the same accuracy (energy r 0.815, mood r 0.640). The app was up about 6 minutes after Run all.

Four requests were typed into the public link. Each returned a clip, the four prompts and a checked reply. The full record is `results/live_demo_13dec.json`.

| Request | Read as | Kept prompt | Judge: energy, mood | Reply ends with | Seconds |
| --- | --- | --- | --- | --- | --- |
| Arabic, calm and relaxing music | calm | peaceful, soothing music, slow tempo, acoustic guitar and soft vocals | 2.8, 4.6 | Both readings match | 25.9 |
| Hindi, tense and scary music | angry | intense, anxious music, fast tempo, harp and distorted guitar chords | 4.3, 3.9 | Both readings match | 20.3 |
| Arabic, angry music | angry | angry, aggressive music, fast tempo, distorted guitar and heavy bass | 7.0, 5.1 | Mood does not match | 20.3 |
| Arabic, exciting music for exercise | anxious | energetic, upbeat music, moderate tempo, electric guitar and high-pitched percussion | 5.2, 5.4 | Mood does not match | 20.0 |

The third reply is the app working as designed: the clip was energetic, the judge read it as pleasant, and the reply said the mood missed. The fourth reply is a fault. The app matched the workout request to the test feeling “anxious”, so its note said the mood missed when the clip was what the user asked for. The readings were right and the note was wrong. The cause is the step that matches a free-text request to the nearest of the 12 test feelings with CLAP text embeddings. The experiments never use that step, because every experimental request is one of the 12 words.

### Reproducing the results

1. Open the notebook in Google Colab and choose a T4 GPU.
2. Run all. A cold run takes about 60 minutes: 11 minutes for AImoclips features, 20 for the 360 audit and sweep clips, 4 for scoring, 12 for the two routes, and the rest for setup and model downloads.
3. If the Google Drive prompt in step 0 is allowed, clips and features are cached and a rerun resumes where it stopped.

Every clip's seed is derived from the name of its condition, so the same clips are generated each time.

To try only the app, open `demo_quickstart.ipynb` from the repository in Colab, choose a T4 GPU and run all. It skips the experiments and takes about 6 minutes.

| Table | Runs that produced it | Agreement |
| --- | --- | --- |
| Judge accuracy, overall and per generator | 8, 10 and 13 Dec | Identical to every printed digit |
| Language and guidance, intervals included | 8, 10 and 13 Dec | Identical to every printed digit |
| Routes, five bets, reply checker | 8 and 13 Dec | Identical to every printed digit |

The 13 Dec run was a full run from an empty Colab disk: 480 clips in about 60 minutes on a T4. Matching reruns show the pipeline is reproducible. They are not extra samples, because the seeds are fixed: the route results still rest on 24 requests per route.

### Code and data

Repository: [github.com/RidhwanAhamed/can-you-prompt-a-feeling](https://github.com/RidhwanAhamed/can-you-prompt-a-feeling)

| In the repository | Not in the repository |
| --- | --- |
| The notebook with the outputs of the full 13 Dec run | Generated audio |
| Per-clip scores for all 480 clips, and the agent's 24 replies | Model weights |
| Every result table as CSV, and the 24 kept prompts with their readings | The AImoclips clips, which the notebook downloads |
| The four figures, both reports, the quick-start notebook with its cache, and the record of the live test | Outputs of the 8 and 10 Dec runs, which matched this one |

## Limitations and next steps

The headline holds on two judges and one generator. These limits say how far it reaches.

| Limitation | Effect on the claims | Next step |
| --- | --- | --- |
| One generator, MusicGen small | The language result is shown for one model with a T5 tokenizer. Other models may tokenize differently | Audit a second generator, checking its tokenizer first |
| One agent run of 24 requests per route | Route intervals are wide. Translation and the agent cannot be separated | Three runs, as committed |
| The agent's selector and the main judge both use CLAP | The kept clip's mood score may be inflated on the main judge | Trust the second judge for that row, or select with another model |
| Judge trained on AI-made music only | Bet 5 is untested | Train a judge on DEAM and test it on AImoclips |
| Ridge regression compresses readings toward the middle | Drift can be compared between settings but not against the intended value | Calibrate the judge's spread against listener ratings |
| Guidance 12 may be outside the judge's experience | The energy drop at guidance 12 may be partly a judge artefact | A listening check at guidance 12 |
| Wording not checked by a native speaker | Does not affect prompts as written. May affect the two English routes | Native-speaker review of the 24 words |
| The app matches a free-text request to the nearest of 12 test feelings | The last sentence of a reply can be wrong for requests that are not plainly one feeling. In the live test, 1 of 4 was. The judge's readings are unaffected, and so is every experiment | Show the matched feeling and let the user correct it, or have the prompt writer name the feeling |

## Models and data used

| Name | Role | Licence |
| --- | --- | --- |
| `facebook/musicgen-small` | Generator | CC BY-NC 4.0 |
| `laion/clap-htsat-unfused` | Judge embeddings and clip selection | Apache 2.0 |
| `facebook/nllb-200-distilled-600M` | Translator | CC BY-NC 4.0 |
| `Qwen/Qwen2.5-1.5B-Instruct` | Prompt writer | Apache 2.0 |
| AImoclips (`github.com/HunRotation/AImoclips`) | 991 rated AI-music clips, 6,162 ratings, 6 generators | CC BY 4.0 |

Because two of the models are licensed for non-commercial use, the project is non-commercial. One practical note for anyone rerunning it: `laion/larger_clap_music` loads without error on transformers 5.24 but returns the same embedding for every text. The notebook tests for this and falls back before anything else runs.
