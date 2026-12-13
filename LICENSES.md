# Licences of what this project uses

This project is for non-commercial, educational use, because two of the models it runs are licensed that way.

| Component | Role | Licence |
|---|---|---|
| `facebook/musicgen-small` | Generator | CC BY-NC 4.0 |
| `facebook/nllb-200-distilled-600M` | Translator | CC BY-NC 4.0 |
| `laion/clap-htsat-unfused` | Judge embeddings and clip selection | Apache 2.0 |
| `Qwen/Qwen2.5-1.5B-Instruct` | Prompt writer | Apache 2.0 |
| AImoclips (`github.com/HunRotation/AImoclips`) | 991 rated AI-music clips used to train and test the judge | CC BY 4.0 |

Model licences are as stated on each Hugging Face model card. The AImoclips licence is as stated in its repository README.

## What is and is not in this repository

- Included: the notebook, the prompts, per-clip scores, result tables and figures.
- Included from AImoclips, under CC BY 4.0: its two small metadata tables, and CLAP and acoustic features computed from its clips (`cache/`). No AImoclips audio.
- Not included: generated audio, model weights and the AImoclips clips. The notebook downloads the models and AImoclips when it runs and regenerates every clip from fixed seeds.

No licence is granted here for the project's own code beyond viewing it for assessment. Ask the authors before reusing it.
