# Reading my own journal

I write my journal in Urdu and English, spelled phonetically in Korean Hangul letters (jamo), and I can't read it back quickly. This project teaches a machine to read it (OCR and decoders), then uses what it learned to help me read it myself.

## What's here

| File | What it is |
|:---|:---|
| `OCR_and_Companion_Reading_Garden.ipynb` | **The final.** Pipeline 2 plus everything new: the seq2seq model with attention, ByT5 and an LLM as decoders; iPad handwriting, fonts, a VAE, a GAN and a diffusion model for the OCR; the companion; and the Reading Garden's results (Section 46). Run once top to bottom on a Colab GPU, Dec 18. |
| `Decoder notebook - Adeel.ipynb` | The decoder half on its own (Parts I–II and the handoff to the OCR notebook). |
| `companion/Companion - Adeel.ipynb` | The companion I journal with: it answers in my code, learns my spellings from my corrections and saves every session to my Drive. |
| `companion/hangul_companion.py` | The code the companion notebook loads (my generator, decoder and speller, rebuilt from the main notebook's export). |
| `reading-garden/` | The Reading Garden web app (FastAPI on Azure): my own messages drawn in my handwriting, timed and scored, with a plant for every good day. See its own README and `DEPLOY.md`. |

## What isn't here, on purpose

My chat, my journal pages, my handwriting data, the garden's sentences and letters, its log (`garden.json`) and my companion sessions are private. They live in `raw/private/` on my Google Drive and are never committed. The notebooks read them from there, so they won't run without that folder; the outputs saved in the notebooks are from my own run.

## Running it

- **Main notebook:** Google Colab with a GPU, and my project folder at `MyDrive/ML Whatsapp`. The three diagrams load from `MyDrive/ML Whatsapp/diagrams/`.
- **Companion:** Colab with a GPU; it needs the export from the main notebook (`companion_data.pkl`, `decoder_weights.pt`) and `hangul_companion.py` in `MyDrive/ML Whatsapp/companion/`.
- **Reading Garden:** see `reading-garden/DEPLOY.md`. To try it without my data, `reading-garden/tools/make_demo_assets.py` makes stand-in assets from a printed font and made-up sentences.

Training on a GPU isn't exactly reproducible, so a rerun gives slightly different numbers (Section 47.8 says which conclusions that affects).


<img width="1118" height="877" alt="image" src="https://github.com/user-attachments/assets/c12d5540-1584-4605-ab41-756571e5ae55" />


<img width="1260" height="786" alt="image" src="https://github.com/user-attachments/assets/7fd5af67-46fd-481a-860c-0d3163d16f79" />

