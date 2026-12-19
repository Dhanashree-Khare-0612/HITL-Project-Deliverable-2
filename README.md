# HITL Project — Emotion classification on IEMOCAP transcripts

**Course:** Human-in-the-Loop Machine Learning (HSBI, 2026)
**Team:** Dhanashree Khare
**Dataset:** IEMOCAP, utterances transcribed to text with Whisper; 4 classes: *neutral, happy (happiness + excited), sad, angry*.

---

## Deliverable 2 — Human annotation and quality evaluation

| Item | Link |
|---|---|
| Annotation specification (task definition, guidelines, decision rules, examples; Annotation Design Canvas) | [`annotation/annotation_specification.md`](annotation/annotation_specification.md) |
| Label Studio interface configuration | [`annotation/label_studio_config.xml`](annotation/label_studio_config.xml) |
| Label Studio projects | Run locally (http://localhost:8080); interface configuration and exports are in this repository |
| Data preparation (sampling, control items, worker assignment) | [`06_iemocap_annotation_prepare.ipynb`](06_iemocap_annotation_prepare.ipynb) |
| Exported annotations (Label Studio JSON) | [`Annotator 1`](annotation/export/annotations_annotator_1.json) · [`Annotator 2`](annotation/export/annotations_annotator_2.json) · [`Annotator 3`](annotation/export/annotations_annotator_3.json) · [`Annotator 4`](annotation/export/annotations_annotator_4.json) · [`Annotator 5`](annotation/export/annotations_annotator_5.json) |
| Task files and reference labels | [`annotation/export/`](annotation/export/) |
| **Quality evaluation notebook** (agreement, accuracy, disagreement, quality checks, aggregation, conclusions) | [`07_iemocap_annotation_quality.ipynb`](07_iemocap_annotation_quality.ipynb) |
| Aggregated labels | [`annotation/export/aggregated_labels.csv`](annotation/export/aggregated_labels.csv) |
| Optional (Week 8): hybrid human–ML annotation pipeline (model vs. crowd, confidence-based routing) | [`08_iemocap_hybrid_pipeline.ipynb`](08_iemocap_hybrid_pipeline.ipynb) |

**Setup:** 30 items (27 IEMOCAP utterances from Sessions 1–4, stratified by class, plus 3 control items). **5 independent annotators** each labelled all items in their own Label Studio project (shuffled order, reference hidden) → 150 judgments, 5 per item. Annotators see only the transcript.

**Quality evaluation:** raw pairwise agreement, Krippendorff's α, pairwise Cohen's κ; accuracy against the IEMOCAP reference and confusion matrix; disputed items and crowd-vs-reference cases; quality checks (control items, leave-one-out agreement, speed check, item review queue); aggregation (majority vote, reliability-weighted vote, filtered majority).

**Reproduce:** run `06_iemocap_annotation_prepare.ipynb` (needs `~/data/iemocap/iemocap_transcripts.csv`), label `tasks_annotator_1…5.csv` in Label Studio (one project per annotator) with `annotation/label_studio_config.xml`, export JSON to `annotation/export/`, run `07_iemocap_annotation_quality.ipynb` and `08_iemocap_hybrid_pipeline.ipynb` (also needs the transcripts).

Notebooks 06–08 follow the structure of the Lab 06, Lab 07 and Lab 08 notebooks; code reused: Lab 06 `utils/assignment.py` and `utils/analysis.py` (as `utils/annotation_analysis.py`).

---

**Deliverable 1 (active learning):** https://github.com/Dhanashree-Khare-0612/HITL-Project-Deliverable-1
