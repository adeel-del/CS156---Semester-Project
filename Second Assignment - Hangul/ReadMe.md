# Reading My Own Handwriting: OCR and Decoding for My Private Hangul Code

**CS156 Machine Learning, Pipeline Assignment 2.** Adeel

I journal in Urdu and English, but I write it phonetically in the Korean Hangul alphabet, so almost nobody around me can read it. The downside is that I can't read it back quickly either. This project tries to build a machine that reads it for me, and measures how far that gets.

The problem has two halves:

1. **Seeing:** a photo of a journal page → Hangul letters (jamo). This is OCR.
2. **Understanding:** Hangul letters → the Urdu and English I meant. This is decoding.

## What's in this repository

| File | What it is |
|:---|:---|
| `ML Pipeline 2 - Adeel.ipynb` | The full notebook, with all outputs and figures saved. Start here. |
| `requirements.txt` | The Python packages the notebook uses |
| `figures/pipeline_diagram.png` | A diagram of the whole pipeline |

The notebook opens with an abstract, a visual guide that links to every figure, and a table of contents. It has five parts: data, decoder models, OCR models, the end-to-end pipeline on real journal pages, and extensions.

## How it works

**Data.**
- My WhatsApp chat with a close friend: about 4,000 of my words and 3,000 of hers, used with her permission.
- 7 alphabet sheets I filled in by hand: 1,077 letter images of 27 letters.
- 13 journal sentences that I labeled myself.
- A personal dictionary of 151 words.
- 11 photographed journal pages.

**Generating training data.** I had very little real writing in my code, so I turned the chat into my Hangul code with a generator. An EM algorithm, written from scratch, learns my letter-substitution habits from the labeled sentences.

**Decoders.** Five decoders, one section each:
- a lookup table;
- logistic regression (written from scratch);
- an RBF-kernel SVM (kernel written from scratch);
- a 1D CNN;
- a bidirectional LSTM.

**Letter recognizers.** Four models, one section each:
- logistic regression on pixels;
- PCA (written from scratch) + an RBF SVM;
- an autoencoder;
- a CNN.

**Extensions.**
- A word language model with beam search.
- A CRNN trained with CTC loss on synthetic word images.
- A small pretrained LLM (Qwen2.5-0.5B) for translation.

Wherever I wrote a method myself, the notebook runs the scikit-learn version on the same data and checks that the two agree.

## Main findings

- **My code is ambiguous almost everywhere.** 28 of the 31 jamo I use have no single reading that is right 95% of the time.
- **Context fixes most of that ambiguity.** On held-out chat messages, a lookup table gets 73.5% of jamo right. The RBF SVM reaches 87.7%, statistically tied with the CNN.
- **Single letters are mostly solved.** The CNN reads 95.1% of my handwritten letters correctly.
- **Finding the letters on a real page is not.** The decoding character error rate (CER) is 0.24 when I type the jamo myself. It rises to 0.82 when my page reader works from the photo, and to 0.58 when EasyOCR does. The bottleneck is *where* the letters are, not *what* they are.
- **The extensions:**
  - The word language model fixes most of the decoder's non-words.
  - The CRNN only ties my rule-based page reader.
  - The LLM translates fluently but makes things up.

## Data and privacy

**None of the data is in this repository.** That covers the raw chat, my journal photos, the alphabet sheets, the labeled sentences and the trained models. All of it is personal, and this repository is public.

Before the notebook uses the chat, it removes names, emails, phone numbers, addresses and passwords, and then checks that nothing private is left. The list of names to hide is a private file and is never printed. The notebook only shows my own messages, never my friend's.

The data lives in a private Google Drive folder. If you need it to rerun the notebook, contact me and I can share it individually.

## Running it

The notebook is meant for Google Colab. It mounts Google Drive and expects the project folder at `MyDrive/ML Whatsapp/`, laid out like this:

```
ML Whatsapp/
├── raw/              ← private, never committed
│   ├── chat/         ← WhatsApp export
│   ├── labeled/      ← labeled sentences, dictionary, journal transcriptions
│   ├── sheets/       ← alphabet-sheet photos + sheet_layout.json
│   ├── journal/      ← journal page photos
│   └── private/      ← names_to_hide.txt
└── processed/        ← everything the notebook creates
```

To run it locally, set the `HANGUL_PROJECT_DIR` environment variable to that folder and install the requirements:

```
pip install -r requirements.txt
```

The notebook will not run without the data. All the outputs are saved in it, though, so you can read the results without running anything.
