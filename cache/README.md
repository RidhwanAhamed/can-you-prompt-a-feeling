# Cache for the demo quick start

These three files let `demo_quickstart.ipynb` fit the judge in seconds instead of downloading 2 GB of audio and spending 11 minutes on feature extraction.

| File | What it holds | Source |
|---|---|---|
| `aimoclips_features.npz` | For each of the 991 AImoclips clips: a 512-number CLAP audio embedding (`laion/clap-htsat-unfused`) and 24 acoustic features. No audio | Computed by step 3 of the full notebook on 10 Dec 2026 |
| `clips_metadata.csv` | Clip list with listener-average mood and energy | Copied unchanged from AImoclips |
| `emotion_intents_metadata.csv` | The 12 emotion words with their intended mood and energy | Copied unchanged from AImoclips |

AImoclips: https://github.com/HunRotation/AImoclips, licensed CC BY 4.0 according to its README. The features are derived from its audio.
