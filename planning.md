# TakeMeter — Project Planning

## 1. Community

**r/LetsTalkMusic** — a subreddit dedicated to substantive discussion of music: albums, artists, production craft, and listening experiences. The community attracts a wide range of participants, from casual fans sharing visceral reactions to veteran listeners who can break down microphone placement or chord function. This makes it an ideal site for a classification task: the same general topic (music) surfaces wildly different modes of discourse within a single thread, from "this album ruined me" to "the reason this album works is because of X specific technical decision." The variation is real and consistent enough that a classifier can learn to distinguish modes rather than just topics.

---

## 2. Label Taxonomy

### `argument`
**Definition:** A post that makes a specific, evidence-backed claim about a piece of music — citing production details, structural features, recording techniques, or verifiable comparisons to support its point. The evidence does real work; removing it would weaken the claim.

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

## 3. Hard Edge Cases

**The ambiguous post type:** An opinion that includes one piece of evidence — enough to sound reasoned but not enough to constitute a real argument.

**Example:**
> "Frank Ocean is overrated — his lyrics are just vague enough that people project depth onto them."

This could be `opinion` (it's a bold dismissive claim) or `argument` (it names a mechanism: strategic vagueness → projected depth).

**Decision rule:** If the evidence named is specific and *verifiable* — something that could be independently confirmed (a technique, a structural feature, a production choice) — label it `argument`. If the evidence is itself a subjective interpretation ("his lyrics are vague") and couldn't be verified independently, label it `opinion`. The Frank Ocean example above is `opinion`: "vague lyrics" is not a verifiable technical claim — it's the assertion itself restated as reason.

**Additional edge case: reactions with evaluative language**

> "First time hearing Grouper and I can't believe how good this is — the reverb makes everything feel like memory."

This is primarily a first-listen experience (`reaction`), but it includes a structural observation. Decision rule: if the primary framing is experiential ("first time hearing," "I had to stop," "I can't believe") and the observation is incidental rather than the point of the post, label it `reaction`. The structural note doesn't constitute an argument.

**Documented difficult annotation cases (from the dataset):**

1. *"The reason DAMN. rewards the reverse tracklist is structural: played backwards it ends on 'DUCKWORTH', so the album closes on the origin story instead of the death it opens with. The sequencing is the argument."*
   — Could be `opinion` (it's interpretive) or `argument` (it names a structural feature). Decided `argument`: the structural claim about sequencing is specific and verifiable — you can listen both ways and confirm the arc changes.

2. *"Grouper is one of the most underrated artists of the past 20 years and most people have no idea she exists."*
   — Sounds like `opinion`, but it also makes a claim about obscurity. Decided `opinion`: "underrated" is a value judgment, and the obscurity claim is vague. No specific musical evidence given.

3. *"I've had 'Motion Picture Soundtrack' on repeat since I woke up, I keep starting it over before it ends."*
   — Could be `reaction` (first/repeated listen experience) or something else. Decided `reaction`: the post is entirely about the listening experience, not about the music itself.

---

## 4. Data Collection Plan

**Source:** r/LetsTalkMusic, supplemented by r/indieheads and r/music.

**Collection method:** Posts and top-level comments were scraped manually and reviewed by hand. The target was at least 70 examples per label to ensure balance.

**Target distribution:** ~70 per label (3 labels × 70 = 210 examples).

**If a label is underrepresented:** If any label falls below 60 examples after initial collection, the plan was to seek out posts that were likely to produce that label. For `argument`, this meant seeking thread starters framed as "why X works"; for `reaction`, first-listen threads; for `opinion`, hot-take threads.

**Pre-labeling:** A subset of the examples was pre-labeled using a large language model (see AI Tool Plan), then reviewed and corrected manually before being added to the dataset. All pre-labeled examples were human-verified before the final dataset was committed.

**Final distribution:** 209 examples — argument: 69, opinion: 70, reaction: 70.

---

## 5. Evaluation Metrics

**Why accuracy alone is insufficient:** This is a three-class classification task with near-balanced labels. On a balanced dataset accuracy is reasonable, but it doesn't tell you *which* classes the model is failing on. A model that gets 80% accuracy by being perfect on `reaction` and terrible on `argument`/`opinion` would still show 80% accuracy but wouldn't be deployable for the use case.

**Metrics I will use:**

- **Overall accuracy** (both models): essential for the side-by-side comparison.
- **Per-class F1** (both models): the harmonic mean of precision and recall per label. This is the right metric here because:
  - Precision tells me whether the model over-applies a label.
  - Recall tells me whether the model misses true examples of a label.
  - F1 captures both in a single number per class.
- **Confusion matrix** (fine-tuned model): tells me the direction of errors. I specifically expect the model to confuse `argument` ↔ `opinion`, since both involve a claim — the distinction is whether evidence is present. The confusion matrix will confirm or disconfirm this.
- **Per-class precision and recall** where F1 is low: if F1 for a class is below 0.60, I'll inspect both precision and recall to determine whether the model is over-predicting (low precision) or under-predicting (low recall) that class.

---

## 6. Definition of Success

**Minimum bar for the classifier to be genuinely useful:**
- Fine-tuned model overall accuracy ≥ 0.72 on the test set.
- No per-class F1 below 0.60 — if even one class is below this, the classifier isn't reliably useful as a moderation or curation tool.
- Fine-tuned model meaningfully outperforms the zero-shot baseline (≥ 5 percentage points on overall accuracy).

**Rationale:** r/LetsTalkMusic moderators or recommendation systems could realistically use a classifier with >72% accuracy to surface high-quality `argument` posts or filter out low-effort `opinion` posts. Below that threshold, the false positive rate would be high enough to degrade trust. A 60% F1 floor per class is the minimum for a class to be actionable.

**What I'd accept as "good enough for deployment":** >75% overall accuracy, all classes F1 ≥ 0.65, and the fine-tuned model beating the zero-shot baseline by at least 8 points. This would give me confidence that fine-tuning captured something the general-purpose model wasn't getting.

---

## AI Tool Plan

### Label stress-testing
Before finalizing the taxonomy, I provided Claude with the three label definitions and the boundary decision rules, and asked it to generate 10 posts that sit at the boundary between `argument` and `opinion`. The generated posts helped surface the "evidence that's actually just an assertion restated" failure mode, which led to the specific decision rule in Section 3 about verifiability as the distinguishing criterion.

### Annotation assistance
A subset of examples was pre-labeled using a large language model (provided with the label definitions from this document and a batch of unlabeled posts). Every pre-labeled example was then reviewed and corrected manually before being accepted into the dataset. Cases where the pre-label was wrong are noted in the `notes` column of the CSV as "reviewed by hand" with the original assignment retained.

### Failure analysis
After running the fine-tuned model, I will paste the list of misclassified examples into an LLM and ask it to identify systematic patterns — shared features among wrong predictions, such as post length, sarcasm, presence of a single evidence item, or label pairs that are consistently confused. I will then verify those patterns by manually re-reading the examples. Any patterns I confirm will form the basis of my error analysis in the README. Patterns I cannot confirm will be discarded.

---

*Last updated: Milestones 1–2 complete. Data collection complete (209 examples). Planning.md updated before stretch features if applicable.*
