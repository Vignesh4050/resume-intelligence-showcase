# Experimental Evaluation — Resume Intelligence

[Project overview](../README.md) · [Architecture](architecture.md) · [Methodology](methodology.md) · [Testing and verification](testing.md)

## 1. Research objectives and evaluation design

The evaluation examines two distinct tasks: canonical technical-skill extraction from text and binary classification of potentially related skill pairs using pretrained embeddings. Neither task measures hiring success, actual proficiency or overall resume screening accuracy.

The baseline and enhanced extraction experiments use the same 25 development cases. A separate set of 20 manually authored examples is used for independent NLP validation. Semantic evaluation uses 30 development pairs (15 positive, 15 negative) and 20 independent validation pairs (10 positive, 10 negative). The semantic validation set informed threshold selection, so it is not an untouched final test set.

The figures in this document are derived from the application's stored evaluation JSON records. The NLP counts were recomputed from the recorded expected and predicted skill lists and agree with those records. This documentation does not report a fresh model execution.

## 2. Skill extraction metrics

Each example has an expected set of canonical skills and a predicted set. For each case, true positives are the intersection, false positives are predictions outside the expected set, and false negatives are expected skills not predicted. Counts are summed across examples (micro-aggregation).

$$
P=\frac{TP}{TP+FP}
$$

$$
R=\frac{TP}{TP+FN}
$$

$$
F_1=\frac{2TP}{2TP+FP+FN}
$$

Exact-case accuracy is the fraction of examples where the entire predicted skill set equals the expected set, including cases with no skills. It is not the same as skill-label accuracy. A true-negative label universe is not defined in the stored extraction evaluation; specificity and conventional binary confusion matrices are therefore not reported for NLP.

| Metric | Baseline development | Enhanced development | Independent validation |
| --- | ---: | ---: | ---: |
| Cases | 25 | 25 | 20 |
| Exact cases | 22 | 25 | 17 |
| Failed cases | 3 | 0 | 3 |
| TP | 56 | 56 | 33 |
| FP | 3 | 0 | 3 |
| FN | 0 | 0 | 2 |
| Precision | 94.92% | 100.00% | 91.67% |
| Recall | 100.00% | 100.00% | 94.29% |
| F1 | 97.39% | 100.00% | 92.96% |
| Exact-case accuracy | 88.00% | 100.00% | 85.00% |

![NLP performance comparison](../assets/charts/nlp_performance_comparison.png)

![NLP outcome counts](../assets/charts/nlp_outcome_counts.png)

On the reused development set, enhanced extraction reduces false positives from 3 to 0, increases precision by 5.08 percentage points, F1 by 2.61 points and exact-case accuracy by 12 points, without changing recall. This measures improvement on the development examples and does not establish that the same improvement holds on new data.

## 3. NLP error analysis

### Baseline development errors

| Case | Input | Incorrect detection |
| --- | --- | --- |
| 17 | I excel at communication and teamwork. | Excel (FP) |
| 18 | I can react quickly to changing situations. | React (FP) |
| 24 | No experience with Python. | Python (FP) |

The enhanced record shows all three cases passing after the introduction of contextual rules.

### Independent validation errors

| Case | Input | Expected | Predicted | Error |
| --- | --- | --- | --- | --- |
| 16 | No experience with Python, Java or SQL. | None | Java, SQL | Two FP |
| 17 | Currently learning Go and R. | Go, R | None | Two FN |
| 18 | I can react calmly under pressure. | None | React | One FP |

These examples suggest three priorities: coordinated-negation handling, contextual recognition of short programming-language names, and broader disambiguation of ordinary verbs. The implementation omits standalone Go and R from its matching patterns, reducing ambiguity at the cost of missing valid mentions. A detected mention is not proof of competence; the evaluation labels may include skills being learned.

## 4. Semantic pair evaluation

The pretrained `sentence-transformers/all-MiniLM-L6-v2` model represents skill descriptions with normalized embeddings. The dot product of unit-normalized vectors is cosine similarity. A pair is predicted related when its recorded score meets or exceeds the threshold. Labels express the manually assigned notion of potential relatedness; they are not guarantees of interchangeability or transferability.

### Development threshold experiment

The baseline and enhanced files contain the same semantic experiment; it is included once in the data export. At 0.65 the 30 development pairs yield TP 14, TN 15, FP 0, FN 1 (96.67% accuracy, 96.55% F1). At 0.60 the same pairs yield 100% on precision, recall, F1 and accuracy. The entire recorded sweep from 0.40 to 0.90 is in the CSV. Thresholds 0.40–0.60 tie on the development set, so 0.60 is not uniquely optimal from this experiment alone.

![Semantic threshold sensitivity](../assets/charts/semantic_threshold_comparison.png)

### Independent validation: threshold comparison

| Metric | 0.65 | 0.60 |
| --- | ---: | ---: |
| TP | 5 | 6 |
| TN | 10 | 10 |
| FP | 0 | 0 |
| FN | 5 | 4 |
| Precision | 100.00% | 100.00% |
| Recall | 50.00% | 60.00% |
| F1 | 66.67% | 75.00% |
| Accuracy | 75.00% | 80.00% |

![Semantic confusion matrices](../assets/charts/semantic_confusion_matrix.png)

Accuracy is the fraction of correctly classified pairs: (TP + TN) / number of pairs. At 0.60, one additional positive is classified correctly without a new false positive. Accuracy increases by 5 percentage points, recall by 10 points and F1 by 8.33 points. With only 20 pairs, a single changed classification affects accuracy by 5 points.

### Remaining false negatives at 0.60

| Skill A | Skill B | Cosine similarity | Expected | Predicted |
| --- | --- | ---: | --- | --- |
| Python | Java | 0.5910 | Related | Unrelated |
| Django | FastAPI | 0.5987 | Related | Unrelated |
| MongoDB | Redis | 0.5160 | Related | Unrelated |
| NumPy | Pandas | 0.4998 | Related | Unrelated |

These are disagreements with the dataset's labels, not evidence that the skills are equivalent. Lowering the threshold might improve recall but could also introduce false positives on new pairs. The observed zero false positives are specific to the small recorded datasets.

## 5. Limitations and future evaluation

- Small, manually authored datasets may not represent varied resumes, sectors, languages or formatting.
- Development examples are reused during enhancement; development scores are not unbiased estimates of generalization.
- Semantic threshold selection uses validation examples. Freeze the rules and threshold before evaluating a larger, untouched test set.
- Broaden the annotation protocol, document relatedness criteria and obtain independent reviewers where possible.
- Measure failure modes by skill category, context, document format and ambiguity; evaluate proficiency separately from mentions.
- No statistical significance, confidence interval, fairness certification or general hiring accuracy is claimed.

## 6. Downloadable evaluation evidence

| File | Content |
| --- | --- |
| [NLP metrics CSV](../evaluation/nlp_metrics.csv) | Three extraction experiments |
| [Semantic metrics CSV](../evaluation/semantic_metrics.csv) | Eleven development thresholds and two validation thresholds |
| [Validation summary JSON](../evaluation/validation_summary.json) | Structured aggregate records and provenance |

Metrics in the machine-readable files are fractions between 0 and 1; this document and charts express percentages. The summary identifies the source evaluation record blob hashes. The private source records, candidate resumes and original application code are not distributed in this package. The aggregate data and the small illustrative error examples above are a documentation export, not a complete reproducible evaluation dataset.

[Return to project overview](../README.md)
