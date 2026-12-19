# Annotation Specification — Emotion in IEMOCAP utterance transcripts

**Project:** Human-in-the-loop emotion classification on IEMOCAP (transcribed with Whisper)
**Team:** Dhanashree Khare
**Course:** Human-in-the-Loop Machine Learning, HSBI, 2026 — Project Deliverable 2
**Template:** Annotation Design Canvas (Lab 06): sections 01–11, followed by the final annotator guidelines.

---

## Page 1 — WHAT are we asking people to judge?

### 01 · Application goal & human contribution
- **Goal:** Train and evaluate a text classifier that recognises the emotion expressed in a spoken utterance from its automatic transcript (the 4-class setup used in Deliverable 1: *neutral, happy, sad, angry*).
- **Human contribution:** Annotators read an utterance transcript and judge which emotion the **speaker** expresses. The labels are used to (a) check how far the original IEMOCAP labels can be recovered from *text alone*, (b) find items where text is not enough evidence (these hurt a text-only model), and (c) provide labels for active learning in later steps.

### 02 · Target concept & definition
**Expressed emotion:** the emotion the speaker most plausibly shows *while saying this utterance*, judged from the words of the transcript only.
- It is the emotion of the **speaker**, not of the reader and not of a person mentioned in the sentence.
- It is about the emotion **expressed now**, not the topic (talking about a funeral calmly is *neutral*).

### 03 · Annotation unit
- **One utterance transcript → one emotion label** (single choice), plus optional flags.
- Why: this matches the unit of the classifier from Deliverable 1 (one transcript = one training example).
- No dialogue context is shown in this round. Whether context would change decisions is a question for the pilot (see 11).

### 04 · Response schema
Single-choice label (`label`):

| Label (shown) | Alias (saved) | Meaning |
|---|---|---|
| Neutral | `neutral` | No clear emotion; calm statements, questions, information, small talk. |
| Happy / Excited | `happy` | Joy, enthusiasm, amusement, excitement, affection, relief. |
| Sad | `sad` | Sadness, disappointment, grief, loneliness, resignation, hurt. |
| Angry | `angry` | Anger, irritation, annoyance, hostility, strong frustration aimed at someone/something. |
| Other emotion | `other` | A clear emotion that is none of the above (e.g. fear, surprise, disgust). |
| Cannot determine | `cannot_determine` | The text is too short, garbled or ambiguous to decide. |

Optional multi-choice flags (`flags`):
- `needs_audio` — tone of voice would probably change the label.
- `transcript_problem` — the transcript looks wrong, cut off or nonsensical.

`other` and `cannot_determine` are mapped to "no usable 4-class label" in the analysis; they are kept to measure how often text is insufficient instead of forcing a guess.

### 05 · Difficult & exceptional cases
- **Very short utterances** ("Yeah.", "What?", "No.") — usually *cannot determine* unless the words themselves carry emotion.
- **Frustration** — the original IEMOCAP has a separate *Frustration* class that is not in our 4 classes. Frustration directed at someone → *angry*; tired/defeated frustration → *sad*; if unsure → *other*.
- **Sarcasm/irony** ("Oh, great. Just great.") — label the intended emotion (here *angry*), flag `needs_audio` if unsure.
- **Mixed emotions** ("I'm so happy for you, but I'll miss you") — choose the emotion that dominates the end of the utterance / main message; if truly balanced → *cannot determine*.
- **Emotional topic, calm wording** ("My grandmother passed away last year.") — the speaker may be sad; choose *sad* only if the wording shows it (e.g. "I still can't get over it"), otherwise *neutral*.
- **ASR errors** — judge what you can; if the meaning is lost, choose *cannot determine* and flag `transcript_problem`.

### 06 · Example archetypes
| Type | Example | Label |
|---|---|---|
| Typical | "This is amazing, I can't believe we actually got the apartment!" | happy |
| Typical | "Don't you dare walk away from me while I'm talking to you." | angry |
| Typical | "I just feel like nobody really needs me anymore." | sad |
| Typical | "I'm taking the bus at eight, so I'll be there around nine." | neutral |
| Counterexample (topic ≠ emotion) | "The funeral is on Tuesday at the church on Main Street." | neutral |
| Borderline (sarcasm) | "Oh, wonderful. Another two hours in this line." | angry (+ needs_audio) |
| Borderline (frustration) | "I've filled out this form three times already." | angry or other → apply rule in 05 |
| Insufficient evidence | "Yeah." | cannot determine |

*(Examples are written for the guidelines and are not taken from the dataset.)*

---

## Page 2 — WHO annotates, and HOW?

### 07 · Who should annotate?
- Fellow students / peers with fluent English. No expert knowledge needed; emotion recognition from language is an everyday skill.
- Short training: read these guidelines and the examples in the Label Studio panel (≈5 min).
- Setup: **5 independent annotators**, each labelling all items in their own Label Studio project, with a different random item order and reference labels hidden → 5 judgments per item.

### 08 · Instructions & decision path
1. Read the whole transcript.
2. Ask: *does the speaker show an emotion with these words?* If no → **Neutral**.
3. If yes, which one? Happy / Sad / Angry. If it is a clear emotion outside these → **Other emotion**.
4. If you can't decide because the text is too short, garbled or truly ambiguous → **Cannot determine** (don't guess).
5. Tick **Tone of voice needed** if you think hearing the audio would likely change your answer; tick **Transcript problem** if the text looks wrong.
6. Work alone; don't discuss items with other annotators, and don't look at the reference labels.

### 09 · Context, bias & responsibility
- **Shown:** the transcript only.
- **Hidden:** original IEMOCAP labels, model predictions, speaker identity/gender, session, other annotators' answers.
- **Bias risks:** annotators may read emotion into topics; gender stereotypes (hence gender hidden); text-only judgment systematically loses prosody — we measure this with the `needs_audio` flag rather than treating it as annotator error.
- **Data:** IEMOCAP is a licensed research corpus of *acted* dialogues; transcripts are not personal data of real events, but the data stays on the course Label Studio instance and is not redistributed.

### 10 · Annotator interface
Implemented in Label Studio (`annotation/label_studio_config.xml`):
- Top: short always-visible instruction.
- Collapsible panels: decision rules, label definitions, examples and difficult cases (so the transcript stays the focus).
- Centre: the transcript in a highlighted box.
- Below: the 6 single-choice labels (with hover hints) and the 2 optional flags.
- Skipping is allowed but annotators are asked to use *Cannot determine* instead.

### 11 · Pilot plan & what to test
- **Pilot:** 1 classmate × 8 items not in the main sample, think-aloud. Questions: Is the neutral/sad boundary clear? Do people use *Cannot determine* or guess? Is "Frustration" covered?
- **Main collection:** 30 items (27 IEMOCAP utterances, stratified ≈7 per class from Sessions 1–4, plus **3 control items** with an obvious emotion used as a quality check), 5 annotators × 30 items = 150 judgments.
- **What we measure (notebook 07):** coverage, raw pairwise agreement, Krippendorff's α and mean pairwise Cohen's κ, accuracy against the IEMOCAP reference, confusion between classes, use of *cannot determine* / flags, control-item accuracy, aggregation (majority vote, reliability-weighted vote, filtered majority).

### Pilot findings & refinements
Because of time constraints, no separate pilot round was run, and the guidelines were not changed between annotators (all 5 used the same version). The main-round results (notebook 07) act as the pilot for the next iteration and point to these refinements:

| Observation in the annotation round | Proposed change |
|---|---|
| Many emotional utterances labelled *neutral* (44 % of judgments vs. 26 % in the sample) | Clearer neutral vs. sad/angry rule with more borderline examples; calibration round |
| Judgments flagged *Tone of voice needed* match the reference only 15 % of the time | Offer the audio clip for flagged items |
| Very short replies ("Yeah", "Okay", "So let's go.") cannot be interpreted alone | Show the previous utterance as context |
| Long utterances often mix emotions (20 % *cannot determine*) | Add an explicit rule/example for mixed utterances |

---

## Final annotator guidelines (as shown in Label Studio)

> **Task.** Read one short line from a conversation (an automatic transcript of speech). Choose the emotion the **speaker** expresses with these words.
>
> **Labels.** Neutral · Happy/Excited · Sad · Angry · Other emotion · Cannot determine.
>
> **Rules.**
> 1. Judge the speaker's emotion, not the topic and not your own reaction.
> 2. No clear emotion → Neutral.
> 3. Frustration at someone/something → Angry; defeated, tired frustration → Sad.
> 4. Sarcasm → the intended emotion (usually Angry); tick *Tone of voice needed* if unsure.
> 5. Mixed → the dominant emotion; if balanced → Cannot determine.
> 6. Too short, garbled or ambiguous → Cannot determine. Don't guess.
> 7. Optional flags: *Tone of voice needed*, *Transcript problem*.
> 8. Work independently.
