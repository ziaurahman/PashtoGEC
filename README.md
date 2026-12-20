# PashtoGEC: Conference Dataset

PashtoGEC is a sentence-level benchmark for grammatical error correction (GEC) in Pashto, a low-resource language. It provides paired input sentences and candidate reference corrections, together with linguistic error labels and review metadata. This repository contains the frozen Stage 1 dataset used in the accompanying conference paper.

The dataset supports reproducible comparison of rule-based, neural and hybrid correction systems. It is distinct from subsequent, larger versions of PashtoGEC.

## Dataset partitions

The dataset comprises **15,774 sentence pairs** across **4,377 source groups**, with fixed training, validation and test partitions.

| Partition | Pairs | Share | Source groups |
|---|---:|---:|---:|
| Training | 11,042 | 70% | 2,508 |
| Validation | 2,366 | 15% | 1,637 |
| Test | 2,366 | 15% | 232 |
| **Total** | **15,774** | **100%** | **4,377** |

The accompanying `ConferencePaperDataset.zip` contains the three model-ready CSV partitions. In the original frozen distribution these are named:

- `train_model_pairs.csv`: training data.
- `validation_model_pairs.csv`: development and validation data.
- `test_model_pairs.csv`: held-out evaluation data.

The partitions were generated using a deterministic seed (20261129), source-group assignment and error-category balancing. Variants associated with the same source group are kept within a single partition. The frozen partitions were checked for overlap in pair identifiers, source groups, exact input sentences and exact target sentences; no cross-partition overlap was found for these fields.

## Data format

The model-pair files are UTF-8 CSVs with the following fields.

| Field | Description |
|---|---|
| `pair_id` | Unique identifier for a sentence pair. |
| `source_group_key` | Identifier used to keep related examples in the same partition. |
| `chunk_id` | Identifier for the original dataset subset. |
| `input_text` | Pashto input sentence containing the targeted error(s). |
| `target_text` | Candidate corrected sentence used as the reference in the experiments. |
| `error_type` | Assigned linguistic or orthographic error category. |
| `error_explanation` | Explanation associated with the candidate correction. |
| `review_status` | Recorded review or revision status of the pair. |

### Example

| Input | Reference | Error type |
|---|---|---|
| زه په پوهنتون کې یې. | زه په پوهنتون کې یم. | GRAM_PERSON_NUMBER |

## Error categories

The dataset covers spelling, orthography, Unicode normalization, word boundaries, punctuation, grammatical agreement and selected combinations of errors.

| Error label | Description | Train | Validation | Test | Total |
|---|---|---:|---:|---:|---:|
| CHARACTER_VARIANT | Character-form variation | 297 | 64 | 64 | 425 |
| GRAM_GENDER_AGREEMENT | Grammatical gender agreement | 112 | 24 | 24 | 160 |
| GRAM_NUMBER_AGREEMENT | Grammatical number agreement | 15 | 3 | 3 | 21 |
| GRAM_PERSON_NUMBER | Person and number agreement | 39 | 8 | 9 | 56 |
| HOMOPHONE_CONSONANT | Confusion between consonants with similar or identical pronunciation | 338 | 72 | 72 | 482 |
| NORM | Text and orthographic normalization | 1,961 | 420 | 420 | 2,801 |
| NORM+PUNCT | Normalization and punctuation | 1,017 | 218 | 218 | 1,453 |
| PUNCT | Punctuation | 1,544 | 331 | 331 | 2,206 |
| SPACE | Spacing and word boundaries | 2,146 | 461 | 460 | 3,067 |
| SPACE+SPELL | Spacing and spelling | 1,276 | 273 | 274 | 1,823 |
| SPELL | Spelling | 1,834 | 393 | 392 | 2,619 |
| YE_FORM | Pashto yeh-form selection | 463 | 99 | 99 | 661 |
| **Total** | | **11,042** | **2,366** | **2,366** | **15,774** |

## Annotation and quality assurance

The pairs were constructed using controlled error patterns and linguistically guided examples. The conference release includes technically quality-checked candidate pairs and retains review statuses to support traceability. These statuses should not be interpreted as evidence that every individual correction has been independently adjudicated.

| Review status | Meaning | Pairs |
|---|---|---:|
| PROVISIONAL_APPROVAL | Provisionally accepted candidate | 13,662 |
| REVISED_CANDIDATE | Candidate recorded as requiring or undergoing revision | 1,850 |
| APPROVED_CANDIDATE | Candidate recorded as approved during the review process | 262 |

Coverage varies considerably across error categories. Results should be interpreted with the class sizes in mind; this controlled dataset does not establish performance on an independently collected natural-error test set. Some sentences may admit alternative acceptable corrections.

## Recommended use

1. Extract the three CSV files and load them using UTF-8 encoding.
2. Use `input_text` as the model input and `target_text` as its correction target.
3. Train on the training partition only.
4. Use validation data for model selection and parameter tuning.
5. Evaluate the frozen system on the held-out test partition without using reference corrections or error labels during inference.
6. Preserve the supplied partitions for comparable experiments. Do not randomly redistribute individual rows across splits.

Evaluation may include sentence-level exact match, strict token-edit precision, recall and F0.5, character error rate (CER), word error rate (WER) and sentence-level GLEU, following the protocol in the accompanying paper.

## Access and citation

This dataset is supplied as a supplementary research artifact for double-anonymous peer review. Authors, affiliations and identifying links are intentionally omitted. Refer to the accompanying anonymized conference paper for the experimental methodology and results. No general redistribution license is asserted by this README.
