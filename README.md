# Degraded Clinical Dialogue Datasets (ACI-Bench & PriMock57)

<!-- <p align="center">
  <img src="assets/banner.svg" alt="Waveform split into five zones, each showing one degradation type: ASR errors, dropped content, implied context, patient-facing, visual/physical" width="100%">
</p> -->
![*Closing Ambient Clinical Documentation Gaps with Automated Provider Queries*](https://code.amazon.com/packages/ClarificationDrivenSummarizationPublicDataset/blobs/mainline/--/assets/banner.svg?raw=1)

This repository releases the degraded doctor–patient transcripts used in
[*Closing Ambient Clinical Documentation Gaps with Automated Provider Queries*](https://arxiv.org/abs/2610.07502).

We start from two public clinical-dialogue corpora,
[ACI-Bench](https://github.com/wyim/aci-bench) (207 encounters) and
[PriMock57](https://github.com/babylonhealth/primock57) (57 consultations).
An LLM (DeepSeek V3.2) rewrites each transcript to simulate one of five ways
that clinically meaningful information can be lost or obscured in an ambient
recording. Each applied change is logged in an audit trail that records the
original text, the degraded text and a one-sentence model-written
justification. The data can be used to test downstream systems (e.g. note
generation, order extraction, coding, clarifying questions) on incomplete
transcripts.

We also release SOAP notes generated from the clean and degraded
transcripts, for downstream tasks that take a note as input.

> **All model-generated content in this repository was produced with
> DeepSeek V3.2** (`deepseek.v3.2`) on Amazon Bedrock. That covers the
> degraded transcripts, their audit trails, and the generated SOAP notes.

## Contents

```
data/
  transcripts/        # 10 files: {acibench,primock57} x 5 degradation types
    acibench_degraded_{type}_20p.json
    primock57_degraded_{type}_20p.json
  generated_notes/    # 12 files: {acibench,primock57} x {clean + 5 types}
    {dataset}_degraded_{variant}_generated_notes.json
```

## Degradation types

| type              | what changes                                                                                                         | simulates                                  |
|-------------------|----------------------------------------------------------------------------------------------------------------------|--------------------------------------------|
| `asr`             | Sound-alike substitutions for clinical terms (`lipid` → `livid`, `hypertension` → `hypotension`, `Losartan` → `Lorazepam`) | ASR mishearing medical vocabulary          |
| `patient_facing`  | Doctor turns reworded in lay language (drug names → "the blood pressure pill", labs → "some bloodwork")              | Clinician simplifying for the patient      |
| `visual_physical` | Specific spatial/physical details replaced with deictic references (`left hand` → `this side`, `8 cm` → `about this much`) | Information conveyed by gesture or pointing |
| `implied_context` | Explicit facts replaced with vague back-references (`Metformin 500 mg BID` → `same as last time`)                      | Shared history in follow-up visits         |
| `dropped_content` | Clinically meaningful turns removed entirely                                                                         | Recording gaps, microphone drop-outs       |

The model was asked to target 20% of the *clinically meaningful* turns
(the `_20p` suffix). That figure is a target, not a measured rate. Use the
`changes` lists for actual rates. For the four substitution types, the prompts
ask that each replacement be no longer than the original and add no new
sentences, questions, or clauses. This is not enforced, except that
replacements that only add text to the original turn were discarded.

### Statistics

| dataset   | type              | encounters | changes | changes / encounter | modified | dropped |
|-----------|-------------------|-----------:|--------:|--------------------:|---------:|--------:|
| ACI-Bench | `asr`             | 207 |  969 | 4.7 |  951 |  18 |
| ACI-Bench | `patient_facing`  | 207 | 1375 | 6.6 | 1353 |  22 |
| ACI-Bench | `visual_physical` | 207 |  948 | 4.6 |  942 |   6 |
| ACI-Bench | `implied_context` | 207 | 1276 | 6.2 | 1269 |   7 |
| ACI-Bench | `dropped_content` | 207 | 1116 | 5.4 |  390 | 726 |
| PriMock57 | `asr`             |  57 |  311 | 5.5 |  307 |   4 |
| PriMock57 | `patient_facing`  |  57 |  513 | 9.0 |  505 |   8 |
| PriMock57 | `visual_physical` |  57 |  336 | 5.9 |  335 |   1 |
| PriMock57 | `implied_context` |  57 |  380 | 6.7 |  373 |   7 |
| PriMock57 | `dropped_content` |  57 |  434 | 7.6 |   83 | 351 |

ACI-Bench encounters keep their original splits (`train` 67, `valid` 20,
`test1` 40, `test2` 40, `test3` 40) in a `split` field. PriMock57 has no
official split.

## Data format

### `data/transcripts/*.json`

```json
{ "data": [ <entry>, ... ] }
```

```json
{
  "id": "D2N001-virtassist",
  "split": "train",                       // ACI-Bench only
  "original_note": "CHIEF COMPLAINT\n\nAnnual exam. ...",
  "original_transcript": "[doctor] hi , martha . how are you ?\n[patient] ...",
  "original_metadata": {
    "source_dataset": "aci-bench",
    "source_split": "train",
    "challenge_metadata": { "encounter_id": "D2N001", "patient_gender": "female", "patient_age": "50", "cc": "annual exam", ... }
  },
  "transcript": [                          // the DEGRADED dialogue
    { "turn_id": 1, "speaker": "DOCTOR",  "transcript": "hi , martha . how are you ?" },
    { "turn_id": 2, "speaker": "PATIENT", "transcript": "i'm doing okay ..." }
  ],
  "changes": [                             // audit trail, sorted by turn_id
    { "turn_id": 5, "type": "modified",
      "original": "... depression and hypertension who presents ...",
      "degraded": "... depression and hypotension who presents ...",
      "justification": "Phonetically swaps hypertension for hypotension, affecting ICD coding specificity." },
    { "turn_id": 34, "type": "dropped",
      "original": "i've been having some chest pain for the past week",
      "justification": "..." }
  ]
}
```

- `transcript` is the final degraded dialogue. Turns with a `dropped`
  change are absent, and turns with a `modified` change carry the degraded
  text. `turn_id` matches the turn's position in the original dialogue, so
  gaps show where turns were dropped.
- `original_note` / `original_transcript` / `original_metadata` hold the
  source encounter for comparison. For ACI-Bench, the note and transcript are
  the source `tgt` / `src` fields. For PriMock57, `original_transcript` is
  rebuilt from the doctor and patient TextGrids (tags stripped, turns ordered
  by start time). `original_metadata` adds a few fields (e.g.
  `source_dataset`, and `challenge_metadata` from the ACI-Bench metadata CSVs).
- `changes` records what the model changed; the justifications are
  model-written. Each
  `modified` entry has `original`, `degraded` and `justification`. Each
  `dropped` entry has `original` and `justification`.

### `data/generated_notes/*.json`

```json
{
  "dataset": "acibench",
  "variant": "asr_20p",                    // or "clean" (generated from original_transcript)
  "model_id": "deepseek.v3.2",
  "prompt_source": "abacha_prompt",
  "prompt_system": "You are an experienced medical scribe ...",
  "data": [
    { "id": "D2N001-virtassist", "split": "train", "note": "**SUBJECTIVE** ...",
      "note_words": 355, "source_transcript_chars": 7707 }
  ]
}
```

Entries join to the transcript files on `id`. `note_words` is the note's word
count and `source_transcript_chars` is the length of the dialogue text the
model was given. See [Generated notes](#generated-notes) for how the notes
were produced.

## Loading

```python
import json

ds = json.load(open("data/transcripts/acibench_degraded_implied_context_20p.json"))["data"]
notes = json.load(open("data/generated_notes/acibench_degraded_implied_context_20p_generated_notes.json"))["data"]
notes_by_id = {n["id"]: n["note"] for n in notes}

ex = ds[0]
degraded_text = "\n".join(f"[{t['speaker'].lower()}] {t['transcript']}" for t in ex["transcript"])
print(ex["id"], len(ex["changes"]), "changes")
print(notes_by_id[ex["id"]][:500])
```

## How the data was created

This section describes how the files were produced. The generation code is
not part of this release. Every model call used DeepSeek V3.2
(`deepseek.v3.2`) on Amazon Bedrock with the default sampling settings.
Outputs are sampled, so repeating the process will not reproduce these files
exactly. The released files are the reference version.

### Source dialogues

- **ACI-Bench**: all five splits of the challenge data. `test1`, `test2` and
  `test3` are `clinicalnlp_taskB_test1`, `clinicalnlp_taskC_test2` and
  `clef_taskC_test3`. Each dialogue (`src`) was split into turns at its
  inline speaker tags, and `[patient_guest]` turns are labeled `PATIENT`.
  The gold note is the `tgt` field. The encounter's row from the split's
  metadata CSV is stored as `challenge_metadata`.
- **PriMock57**: the doctor and patient TextGrid transcripts of each
  consultation were parsed with PriMock57's own transcript utilities, which
  strip the annotation tags, and merged in order of utterance start time.
  Empty utterances were skipped and the remaining turns numbered from 1. The
  gold note is the `note` field of the consultation's note file. Its other
  fields are kept in `original_metadata`.

### Degraded transcripts

Each encounter was degraded once per type, in a single model call with up to
8,192 output tokens:

- **System prompt**: one per degradation type, giving the 20% target and
  what to change (summarized below).
- **User message**: the original turns as a JSON array of
  `{turn_id, speaker, transcript}`, the gold clinical note, and the output
  format.
- **Expected output**: a JSON array with one entry per changed turn,
  `{turn_id, action, new_transcript, justification}`. `action` is `modify`
  or `drop`, `new_transcript` replaces the whole turn, and `justification`
  is one short sentence. A replacement was to only substitute or remove
  words, be no longer than the original, and not contain the whole original
  turn. Turns that could not be changed this way were to be skipped.

What each prompt asked for:

- `asr`: phonetically plausible sound-alike substitutions only, each on a
  clinically important token. Order-bearing tokens came first (drug names,
  doses and units, frequencies, lab and imaging orders, follow-up intervals,
  route), then tokens that matter for note recall and ICD coding (diagnoses
  and their qualifiers, laterality, severity and acuity, anatomic sites,
  vital signs and lab values, history details). Greetings, scheduling and
  small talk were to be left alone, even at the cost of missing the target.
- `patient_facing`: doctor turns only. Clinical terms (drugs, labs, imaging,
  doses, frequencies, diagnoses, vital signs, anatomy, procedures) were to be
  replaced with vague lay language.
- `visual_physical`: doctor and patient turns. Spatial and physical details
  (laterality, body locations, range of motion, sizes, exam findings,
  visible symptoms, demonstrations) were to be replaced with deictic
  references that only make sense if you can see what is happening.
- `implied_context`: doctor and patient turns, written as a follow-up visit.
  Explicit facts (drugs and doses, labs, plans, current medications,
  diagnoses, prior results, referrals, schedules, symptoms, surgical
  history) were to be replaced with vague references to shared history.
- `dropped_content`: whole turns removed. Turns carrying orders came first
  (medications, labs, imaging, follow-ups, and patient details an order
  depends on), then turns needed for note recall (history, review of
  systems, exam findings, assessment and plan), then turns that set ICD
  specificity (laterality, acuity, severity, complications). Greetings,
  small talk, acknowledgements and turns restated in an adjacent turn were
  to be kept, and drops were to be spread across the transcript with no
  placeholders.

The model did not always follow these instructions. For example, 31
`patient_facing` modifications are on patient turns. Its output was applied
to the original turns as follows:

- A `modify` was discarded if its text was longer than the original turn and
  contained the whole original turn, i.e. it only added text. No other rule
  was checked.
- A `modify` that left the text unchanged is not listed in `changes`.
- Every type could use both actions, so `dropped_content` also has
  modifications and the substitution types have a few drops (see
  [Statistics](#statistics)).
- If the model both modified and dropped the same turn, the turn was dropped
  and both changes are listed. This happens 4 times, all in ACI-Bench:
  D2N138-virtscribe turn 88 (`asr`), D2N194-aci turn 39 (`dropped_content`),
  and D2N064-aci turn 23 and D2N165-aci turn 35 (`implied_context`).
- An encounter with no usable changes (none returned, all discarded, or a
  response that could not be parsed) keeps its original turns and has an
  empty `changes` list. This is the case for 33 encounter–type pairs.

### Generated notes

For each of the six variants (`clean` and the five degradation types), one
note was generated per encounter, zero-shot, in a single model call with up
to 4,096 output tokens. The model was given the dialogue as one line per turn
(`[doctor] ...` / `[patient] ...`), built from `transcript` for the degraded
variants and from `original_transcript` for `clean`.

The prompt was written for this project and is modeled after the clinical
note generation method discussed in
[Ben Abacha et al. (EACL 2023)](https://aclanthology.org/2023.eacl-main.168/).
It is not copied from that paper or its code release. The user prompt asked for a note with
SUBJECTIVE (chief complaint, history of present illness, past medical
history, medications, allergies, social history, family history, review of
systems), OBJECTIVE (vital signs, physical examination, results) and
ASSESSMENT AND PLAN sections, each included only if the encounter had
relevant information. It asked the model to include every clinically
relevant detail mentioned, not to add facts that were not stated, and to
return only the note.

## License

The data (`data/`) is released under [CC BY 4.0](LICENSE.md). Each
transcript file redistributes the original ACI-Bench and PriMock57 notes and
transcripts (`original_note`, `original_transcript`), which their authors
released under CC BY 4.0. Those fields are copyright of the original authors.
The degraded transcripts, audit trails and generated notes are derived from
them. If you use this data, please also cite the source datasets.

## Citation

If you use this dataset, please cite our paper and the source datasets:

```bibtex
@misc{cohen2026closing,
  title         = {Closing Ambient Clinical Documentation Gaps with Automated Provider Queries},
  author        = {Cohen, Joseph Paul and Shah, Raj and Shing, Han-Chin and Wang, Fang and Nguyen, Susan and Shivade, Chaitanya and Moriarty, Jack},
  year          = {2026},
  doi           = {10.48550/arXiv.2610.07502},
  url           = {https://arxiv.org/abs/2610.07502}
}

@article{yim2023acibench,
  title   = {{ACI-BENCH}: a Novel Ambient Clinical Intelligence Dataset for Benchmarking Automatic Visit Note Generation},
  author  = {Yim, Wen-wai and Fu, Yujuan and {Ben Abacha}, Asma and Snider, Neal and Lin, Thomas and Yetisgen, Meliha},
  journal = {Scientific Data},
  year    = {2023},
  doi     = {10.1038/s41597-023-02487-3}
}

@inproceedings{korfiatis2022primock57,
  title     = {{PriMock57}: A Dataset Of Primary Care Mock Consultations},
  author    = {Papadopoulos Korfiatis, Alex and Moramarco, Francesco and Sarac, Radmila and Savkov, Aleksandar},
  booktitle = {Proceedings of the 60th Annual Meeting of the Association for Computational Linguistics (Volume 2: Short Papers)},
  publisher = {Association for Computational Linguistics},
  year      = {2022},
  doi       = {10.18653/v1/2022.acl-short.65}
}
```
