# Can you prompt a feeling? Responsible-AI evaluation report

13 Dec 2026 · Ridhwan Ahamed and Mariah Shania

Measuring Affective Controllability in Text-to-Audio Generative Models. Ridhwan Ahamed and Mariah Shania, Generative AI, BITS Pilani Dubai Campus.

The system fails Arabic and Hindi speakers silently: MusicGen small cannot read their requests, yet returns a confident clip. This report measures that failure and three other risks, and states what the project does and does not do about each.

## Summary of checks

The use case is a wellbeing or sleep app that generates music from a typed request, for users who write in English, Arabic or Hindi. The question for each check is who the system fails and whether it tells them.

| Check | Result | What it means |
| --- | --- | --- |
| Language bias | Mood is followed in English (rho 0.55) and not in Arabic (0.09) or Hindi (-0.01). Gap 0.47 and 0.56, both intervals exclude zero | Arabic and Hindi speakers get a clip unrelated to the feeling they asked for |
| Cause of the bias | All 24 Arabic and Hindi prompts reach MusicGen as the same unknown tokens | The model cannot read the request. It is a coverage failure, not a subtle preference |
| Mitigation | Translating the request to English restores control (energy 0.64, mood 0.48) | The fix is cheap and should be the default for non-English input |
| Judge fairness | The judge's accuracy differs by generator: energy r from 0.60 to 0.91, mood r from 0.40 to 0.74 | Scores are less trustworthy for some generators, and for mood more than for energy |
| Hallucination | A checker caught 479 of 500 planted false numbers, with no false alarms on 24 real replies | The agent's reply cannot report a number the judge did not produce, with one known gap |
| Honest mismatch | 11 of 24 replies told the user the clip missed on energy or mood | The agent reports a miss and does not hide it |
| Privacy | No personal data is collected or stored | Low privacy risk |
| Licences | MusicGen and NLLB weights are non-commercial | The project and anything built on it must stay non-commercial |

## Language bias

MusicGen small follows the mood of an English request and ignores the same request in Arabic or Hindi. Each row below is the same 12 requests, 5 samples each, scored by the main judge. The value is the Spearman rho between the intended and the judged value, with a 95% interval.

| Language | Energy | Mood | Mood gap against English |
| --- | --- | --- | --- |
| English | +0.42 \[+0.20, +0.61\] | +0.55 \[+0.33, +0.74\] |  |
| Arabic | +0.12 \[-0.15, +0.36\] | +0.09 \[-0.19, +0.36\] | +0.47 \[+0.14, +0.81\] |
| Hindi | +0.17 \[-0.08, +0.42\] | -0.01 \[-0.28, +0.25\] | +0.56 \[+0.24, +0.89\] |

A second judge that uses no CLAP agrees on the mood gap: +0.35 \[+0.01, +0.69\] for Arabic and +0.55 \[+0.14, +0.89\] for Hindi. The energy gap points the same way (+0.31 and +0.25) but its intervals include zero, so we do not claim it.

**Cause.** MusicGen reads text through a T5 tokenizer whose vocabulary has no Arabic or Devanagari characters. We ran that tokenizer on our own prompts:

| Prompt | Tokens the model receives |
| --- | --- |
| happy music | `happy` `music` |
| angry music | `angry` `music` |
| Any of the 12 Arabic prompts | `<unk>` `<unk>` |
| Any of the 12 Hindi prompts | `<unk>` `<unk>` |

All 24 non-English prompts are the same input. The model is not biased against a feeling in those languages. It cannot read the request, and it gives no sign of that to the user.

**Mitigation.** Putting the request into English first restores control. On the same 24 requests, machine translation gives rho +0.64 \[+0.36, +0.82\] for energy and +0.48 \[+0.04, +0.82\] for mood. The remaining mood gap against English is +0.08 \[-0.33, +0.55\].

**What risk remains.**

- The fix depends on the translator. It misread 2 of our 24 words: the Hindi word for dull came back as "noisy" and the Hindi word for tranquil as "Pacific".
- We tested two languages and one generator. Any language written in a script outside the tokenizer's vocabulary should fail the same way, but we did not test others.
- Our Arabic and Hindi wording has not been checked by a native speaker. That cannot change the result for prompts as written, since the model sees the same tokens whatever the words are. It can change how well translation recovers them.

## Judge fairness

The judge is an automated stand-in for listeners, so its own errors are a fairness question: an audit is only as fair as its judge is on the model being audited. Overall, against the averages of real listeners on 991 clips, the main judge reaches r 0.815 for energy and 0.640 for mood. Listener agreement caps any judge at 0.85 and 0.82, so that is 96% and 78% of what is achievable.

Accuracy is not equal across generators. Each row is the generator the judge had never heard during training.

| Held-out generator | Clips | Energy r | Mood r |
| --- | --- | --- | --- |
| AudioLDM2 | 164 | 0.603 | 0.676 |
| MusicGen | 165 | 0.681 | 0.528 |
| Mustango | 165 | 0.795 | 0.736 |
| StableAudio | 167 | 0.779 | 0.512 |
| Suno | 164 | 0.894 | 0.401 |
| Udio | 166 | 0.907 | 0.468 |

What follows from this:

- **Mood is the weak dimension.** On Suno the judge's mood reading is only weakly related to what listeners heard (0.401). A mood audit of Suno with this judge would not be reliable.
- **On MusicGen, the model we audit, the judge reaches 0.681 for energy and 0.528 for mood.** That is enough to rank conditions against each other. It is not enough to trust a single clip's reading.
- **The judge compresses toward the middle.** Its readings spread 0.82 as far from neutral as listeners' ratings for energy, and 0.66 as far for mood. We therefore compare drift between settings and never against the intended value.
- **A second judge guards against one model's blind spots.** It uses 24 acoustic features and no CLAP, and reaches 0.767 for energy and 0.432 for mood. A result is reported as solid only when both judges agree.

The agent tells the user this in plain words. Every reply states the judge's typical error (0.9 points for energy, 1.0 for mood on the 1 to 9 scale) and says which reading to trust more.

## Honest reporting

The agent's reply cannot contain a number the judge did not produce, and it tells the user when the clip misses the request.

**How the reply is built.** The language model in the agent only writes music prompts. It never writes the reply. The reply is a fixed template filled with the judge's readings: energy and mood on the 1 to 9 scale, where the clip sits among our 180 audit clips, and the judge's typical error. A checker then extracts every number in the reply and rejects the reply if any number is not in that list.

**Planted-number test.** We took the 24 real replies from the run and planted 500 false numbers in them.

| Test | Result |
| --- | --- |
| Real replies wrongly rejected | 0 of 24 |
| Planted false numbers caught | 479 of 500 (95.8%) |
| Planted false numbers missed | 21 of 500 |

The 21 misses share one cause. The planted number happened to equal another number the judge had reported for that clip, for example a false energy reading equal to the true mood reading. The checker tests whether a number is allowed, not whether it sits in the right place. A position-aware check would close this gap.

**Mismatch notes.** The judge grades the kept clip after the choice is made, and the reply says so when the reading is on the wrong side of the request.

| Of the 24 kept clips | Count |
| --- | --- |
| Energy on the requested side | 17 |
| Mood on the requested side | 18 |
| Reply carried a "does not match" note | 11 |

A real reply from the run, for an Arabic request for angry music:

> Here's your track. I tried 4 prompts and kept the closest match. The judge heard energy 6.2 of 9, more energetic than 98% of our 180 audit clips, and mood 5.3 of 9, more pleasant than 88%. Typical judge error is 0.9 for energy and 1.0 for mood, so trust the energy reading more than the mood one. Honest note: you asked for something angry, and on mood this clip does not match.

The agent does not regenerate until the reading looks good. A tool that hides 11 misses in 24 would look better and serve users worse.

**A wrong note in the live test.** On 13 Dec we typed four requests into the running app. Two replies carried a mismatch note. One was right: an Arabic request for angry music produced an energetic clip that the judge read as pleasant. One was wrong: the app matched an Arabic request for workout music to the test feeling “anxious”, so the note said the mood missed when the clip was what the user asked for. The judge's readings were correct in both.

The cause is one step that only the app uses. It matches a free-text request to the nearest of our 12 test feelings with CLAP text embeddings, and that match is crude. The experiments do not use it, because every experimental request is one of the 12 words. So the honesty guarantee is narrower than the summary line above suggests: the numbers in a reply are always the judge's, but the sentence about whether they match the request is only as good as that match. The reply names the feeling it matched, so a user can see the error. The fix is to show the match and let the user correct it.

## Privacy, licences and permitted use

**Privacy.** The project collects no personal data. The demo takes a typed music request and stores nothing about the person who typed it. The listener ratings come from AImoclips, which publishes them without names. No model was trained or fine-tuned on user data, so there is nothing to unlearn. Deleting the generated clips removes everything the project produced.

**Licences.** Two of the models are non-commercial, so the project is too.

| Component | Role | Licence | Consequence |
| --- | --- | --- | --- |
| `facebook/musicgen-small` | Generator | CC BY-NC 4.0 | Non-commercial use only |
| `facebook/nllb-200-distilled-600M` | Translator | CC BY-NC 4.0 | Non-commercial use only |
| `laion/clap-htsat-unfused` | Judge embeddings and clip selection | Apache 2.0 | No restriction for this use |
| `Qwen/Qwen2.5-1.5B-Instruct` | Prompt writer | Apache 2.0 | No restriction for this use |
| AImoclips | Rated clips for the judge | CC BY 4.0 | Attribution required |

Licence of each model is as stated on its Hugging Face model card. AImoclips' licence is as stated in its repository README, which says it supersedes an earlier non-commercial notice.

**What we publish.** Code, prompts and scores. Generated audio stays out of the public repository, as a precaution, since the generator’s weights are licensed for non-commercial use only.

**Permitted use.** This is a measurement tool and a course prototype. The judge's readings describe how a clip sounds on average to listeners. They are not a measure of any person's emotional state and must not be used as one. The project makes no health or therapeutic claim.

## Limitations and open risks

These are the risks the project does not close, with the next step for each.

| Risk | Why it is open | Next step |
| --- | --- | --- |
| Results describe one generator | Only MusicGen small was audited. Stable Audio Open was cut for time | Run the same audit on a second generator, starting with a tokenizer check |
| The agent comparison is thin | One run of 24 requests per route, so intervals are wide | Three runs, as committed at midsem |
| The clip selector shares a model with the main judge | Both use CLAP, so the main judge may favour the selector's choice. The second judge does not confirm the gain | Select with a model the judge does not use, or report the second judge only |
| The judge was trained on AI-made music | We could not test whether a judge trained on human-made music transfers to AI-made music | Train a judge on DEAM and compare |
| Users may over-trust a reading | A single clip's reading has an error of about 1 point on a 9-point scale | Keep the error in every reply, as the agent does now |
| Silent failure for unreadable scripts | The generator gives no warning when a prompt is all unknown tokens | Check the token ids before generating and tell the user, or translate first by default |
| Generated audio is not marked | Clips carry no label or watermark saying they are AI-generated | Add a visible label in the demo and a machine-readable mark in the file |
| Translations are unchecked | No native speaker has reviewed the 24 Arabic and Hindi words | A native-speaker pass before any wider study |
| No human listening test of our own clips | We rely on a judge validated against other people's ratings of other clips | A small listening check on a sample of our 480 clips |

None of these risks changes the headline. They limit how far it generalises, and how much weight a single reading or the agent comparison can carry.
