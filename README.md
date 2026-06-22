# TakeMeter — Music Discourse Quality Classifier

A fine-tuned text classifier that distinguishes between three modes of discourse on r/LetsTalkMusic: structured arguments, bare opinions, and first-listen reactions. Built for CodePath AI201 Project 3.

---

## Community Choice and Reasoning

**Community:** r/LetsTalkMusic (supplemented by r/indieheads and r/music)

r/LetsTalkMusic is a music-focused subreddit where discourse ranges from deeply technical production breakdowns to one-line dismissals to late-night first-listen confessions. What makes it ideal for a classification task is that the same subject — an album, an artist, a song — produces fundamentally different *types* of posts, and those types reflect real differences in what the poster is doing: reasoning, asserting, or experiencing.

The community genuinely cares about the distinction between substantive argument and hot-take opinion. A post that says "Loveless is overrated" lands differently than a post that explains why the guitar tuning and tremolo technique on Loveless creates a specific perceptual effect. These aren't just stylistic differences — they reflect different epistemic commitments, and community members police the line. That's what makes the classification task meaningful rather than arbitrary.

---

## Label Taxonomy

### `argument`
**Definition:** A post that makes a specific, evidence-backed claim about a piece of music — citing production details, structural features, recording techniques, or verifiable comparisons. The evidence does real work; removing it would weaken or invalidate the claim.

**Example 1:**
> "Kid A works because Radiohead replaced guitar hooks with texture. The Ondes Martenot on 'How to Disappear Completely' and the chopped vocals on 'Everything in Its Right Place' make you listen to timbre instead of melody, which mirrors the alienation in the lyrics."

**Example 2:**
> "Steely Dan's perfectionism actually serves the songs. On 'Peg' they cut seven different guitar solos before Jay Graydon's take because every other one resolved too cleanly, and the slight tension in the kept solo is what gives the chorus its lift."

---

### `opinion`
**Definition:** A bold, confident assertion about an artist, album, or genre stated without substantial supporting evidence. The post takes a position but doesn't argue for it — it asserts rather than reasons.

**Example 1:**
> "OK Computer is the most overrated album of the 90s and it's not close."

**Example 2:**
> "Aphex Twin is just noise that pretentious people pretend to enjoy."

---

### `reaction`
**Definition:** An immediate, emotionally-driven response to a recent or first listen. The post is about the experience of hearing something rather than a judgment or argument about it.

**Example 1:**
> "Just heard 'Pyramids' for the first time on good headphones and I got chills at the beat switch, what is this song."

**Example 2:**
> "Been crying to Sufjan all night, this album absolutely wrecked me."

---

## Data Collection

**Source:** Posts and top-level comments from r/LetsTalkMusic, r/indieheads, and r/music, collected manually.

**Labeling process:** A subset of examples was pre-labeled using a large language model (Claude) provided with the label definitions from `planning.md`. Every pre-labeled example was then reviewed and corrected manually. The `notes` column in the CSV flags which examples were pre-labeled. Final labels were assigned by hand after review.

**Label distribution (full dataset, n=209):**

| Label    | Count |
|----------|-------|
| argument | 69    |
| opinion  | 70    |
| reaction | 70    |
| **Total**| **209** |

**Three difficult-to-label examples:**

1. *"The reason DAMN. rewards the reverse tracklist is structural: played backwards it ends on 'DUCKWORTH', so the album closes on the origin story instead of the death it opens with. The sequencing is the argument."*
   — Borderline `opinion` vs `argument`. Decided **`argument`**: the sequencing claim is specific and verifiable — you can listen both ways and confirm the narrative arc changes. The framing is interpretive but the evidence is real.

2. *"Frank Ocean is overrated — his lyrics are just vague enough that people project depth onto them."*
   — Sounds like it includes a mechanism (vagueness → projected depth). Decided **`opinion`**: "vague lyrics" is not an independently verifiable technical claim; it's the dismissal restated as reason. No production detail, technique, or structural feature is cited.

3. *"First time hearing Grouper and I can't believe how good this is — the reverb makes everything feel like memory."*
   — Includes a structural observation (reverb) but is primarily a first-listen experience. Decided **`reaction`**: the experiential framing is primary and the reverb note is incidental, not the point of the post.

---

## Fine-Tuning Approach

**Base model:** `distilbert-base-uncased` (HuggingFace)

**Training setup:**
- Framework: HuggingFace `Trainer` API
- Train/val/test split: 70% / 15% / 15% (stratified)
- GPU: Google Colab T4

**Hyperparameters:**

| Parameter | Value | Reasoning |
|---|---|---|
| Epochs | 3 | Standard starting point for small datasets; more risks overfitting on 209 examples |
| Learning rate | 2e-5 | Default for BERT-family fine-tuning; stable on small datasets |
| Batch size (train) | 16 | Fits T4 GPU comfortably |
| Weight decay | 0.01 | Light regularization to reduce overfitting |
| Warmup steps | 50 | ~10% of total steps, reduces large early gradient updates |

**Key hyperparameter decision:** Kept epochs at 3 (default) rather than increasing to 5. With only ~146 training examples, training for more epochs would likely cause the model to memorize annotation artifacts rather than learn generalizable distinctions between the labels — especially the `argument`/`opinion` boundary, which is already the hardest to learn.

---

## Baseline Description

**Model:** `llama-3.3-70b-versatile` via Groq API (zero-shot, no fine-tuning)

**Prompt strategy:** The system prompt named the community, defined each label in a complete sentence, gave one example post per label, and instructed the model to output only the label name. Temperature was set to 0 for determinism. The model was given the same test set as the fine-tuned model.

**Prompt used:**

```
You are classifying posts from r/LetsTalkMusic, a music discussion community.
Assign each post to exactly one of the following three categories.

argument: A post that makes a specific, evidence-backed claim about a piece of music — citing
production details, structural features, recording techniques, or verifiable comparisons to support
its point. The evidence does real work; removing it would weaken the claim.
Example: "Kid A works because Radiohead replaced guitar hooks with texture..."

opinion: A bold, confident assertion about an artist, album, or genre stated without substantial
supporting evidence. The post takes a position but doesn't argue for it.
Example: "OK Computer is the most overrated album of the 90s and it's not close."

reaction: An immediate, emotionally-driven response to a recent or first listen.
Example: "Just heard 'Pyramids' for the first time on good headphones and I got chills..."

Respond with ONLY the label name — one of: argument, opinion, reaction
```

---

## Evaluation Report

### Overall Accuracy

| Model | Accuracy |
|---|---|
| Zero-shot baseline (Groq llama-3.3-70b-versatile) | [FILL: `bl_accuracy` from Section 5] |
| Fine-tuned DistilBERT | [FILL: `ft_accuracy` from Section 4] |
| Improvement | [FILL: delta] |

### Per-Class Metrics — Fine-Tuned Model

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| argument | [FILL] | [FILL] | [FILL] | ~10 |
| opinion  | [FILL] | [FILL] | [FILL] | ~10 |
| reaction | [FILL] | [FILL] | [FILL] | ~10 |

### Per-Class Metrics — Zero-Shot Baseline

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| argument | [FILL] | [FILL] | [FILL] | ~10 |
| opinion  | [FILL] | [FILL] | [FILL] | ~10 |
| reaction | [FILL] | [FILL] | [FILL] | ~10 |

### Confusion Matrix — Fine-Tuned Model

> Replace this table with values from `confusion_matrix.png` after running Section 4.

|              | pred: argument | pred: opinion | pred: reaction |
|--------------|:--------------:|:-------------:|:--------------:|
| **true: argument** | [FILL] | [FILL] | [FILL] |
| **true: opinion**  | [FILL] | [FILL] | [FILL] |
| **true: reaction** | [FILL] | [FILL] | [FILL] |

*(See `confusion_matrix.png` for the visual version.)*

---

### Error Analysis — 3 Wrong Predictions

> After running Section 4, pick 3 wrong predictions from the printed list and fill in below. Use the guiding questions from the spec.

**Wrong Prediction #1**

- **Text:** [FILL — paste the post text]
- **True label:** [FILL]
- **Predicted label:** [FILL] (confidence: [FILL])
- **Analysis:** [FILL — which labels are confused, why the boundary is hard here, whether this is a labeling or data problem]

**Wrong Prediction #2**

- **Text:** [FILL]
- **True label:** [FILL]
- **Predicted label:** [FILL] (confidence: [FILL])
- **Analysis:** [FILL]

**Wrong Prediction #3**

- **Text:** [FILL]
- **True label:** [FILL]
- **Predicted label:** [FILL] (confidence: [FILL])
- **Analysis:** [FILL]

---

### Sample Classifications — Fine-Tuned Model

> After running the model, run 3–5 additional posts through it and record predicted label + confidence. Include at least one correct prediction with an explanation.

| Post (truncated) | Predicted Label | Confidence | Notes |
|---|---|---|---|
| [FILL] | [FILL] | [FILL] | [FILL — for one correct prediction, explain why the prediction is reasonable] |
| [FILL] | [FILL] | [FILL] | |
| [FILL] | [FILL] | [FILL] | |

---

### Reflection: What the Model Learned vs. What I Intended

> Fill in after reviewing the confusion matrix and wrong predictions.

[FILL — a higher-level observation about the gap between your label definitions and what the model's decision boundary actually captures. Consider: Did the model overfit to surface features like question marks or exclamation points for `reaction`? Did it conflate the presence of *any* named artist as evidence of `argument`? What would you need to fix — more diverse training examples, a tighter label definition, or more examples of the hard boundary case?]

**Hypothesis (written before training):** The hardest boundary will be `argument` vs. `opinion`, because both express a position about music — the only distinction is whether the evidence named is specific and verifiable. The model may learn to associate certain vocabulary (production terms, instrument names) with `argument` without truly learning the distinction between evidence and assertion. `Reaction` should be the easiest class, because first-listen language ("just heard," "first time," "chills") is distinctive.

---

## Spec Reflection

**One way the spec helped:** The spec's insistence on writing the decision rule for the hardest edge case *before* annotating 200 examples was genuinely valuable. The `argument` vs. `opinion` boundary was fuzzy in my initial label definitions. Working through the "opinion with one piece of evidence" edge case in `planning.md` before annotation forced me to define verifiability as the distinguishing criterion — which made the 200-example labeling process much more consistent and faster than it would have been otherwise.

**One way implementation diverged:** The spec suggested collecting data and labeling as two separate phases (collect 200 posts, then label). In practice, I used LLM pre-labeling as a first pass and then reviewed by hand, which blurred the phases. This was faster than pure manual labeling, but it introduced a risk: the pre-labels may have anchored my review in ways that made me less likely to catch borderline cases. I disclosed the pre-labeling in the `notes` column of the CSV and in the AI usage section.

---

## AI Usage

**Instance 1 — Label stress-testing:**
I provided Claude with the three label definitions and asked it to generate 10 posts that sit at the boundary between `argument` and `opinion`. It produced several posts with a single piece of evidence alongside an assertive framing. This helped me identify the "evidence that's actually just an assertion restated" failure mode before I started annotating. I revised the `argument` definition to add the verifiability criterion as a result. Claude's generated borderline examples were *not* included in the dataset.

**Instance 2 — Pre-labeling:**
I used a large language model to pre-label a batch of examples before reviewing them myself. I provided it the label definitions from `planning.md` and a set of unlabeled posts, and asked it to assign one label per post. I reviewed every pre-label. Approximately [FILL: X]% of pre-labels were changed during review, primarily on the `argument`/`opinion` boundary. All examples in the dataset carry my reviewed label, not the raw pre-label.

**Instance 3 (planned) — Failure analysis:**
After running the fine-tuned model, I will paste the wrong predictions into an LLM and ask it to identify patterns before writing up the error analysis section. I will verify any patterns it names by re-reading the examples manually.

---

## Repository Contents

```
takemeter/
├── README.md                          ← this file
├── planning.md                        ← design doc (labels, data plan, AI tool plan)
├── takemeter_dataset.csv              ← 209 labeled examples
├── ai201_project3_takemeter_starter_clean.py  ← Colab notebook (filled in)
├── evaluation_results.json            ← [add after running Colab Section 6]
└── confusion_matrix.png               ← [add after running Colab Section 4]
```
