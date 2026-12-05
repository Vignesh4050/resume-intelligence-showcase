# Technical Methodology — Resume Intelligence

[Back to project overview](../README.md) | [System architecture](architecture.md)

## 1. Methodological approach

The application combines dictionary-based information extraction, contextual filtering, set operations, pretrained sentence embeddings, and deterministic scoring rules. It does not train a transformer model from scratch or predict employment probability.

## 2. Text extraction and preprocessing

The PDF parser delegates to the validator, which returns the validated readable text. The preprocessing sequence applies Unicode NFKC normalization, removes selected invisible formatting characters, normalizes dash variants, lowercases, cleans unsupported characters, collapses whitespace and normalizes selected terminology. Technical punctuation such as `+`, `#`, `.`, `/` and `-` is preserved where allowed. For example, `powerbi` becomes `power bi`, and `scikit learn` becomes `scikit-learn`.

Both the resume and job description pass through this extraction approach. Original readable resume text is retained for structure and quality assessment rather than using the flattened NLP text for those tasks.

## 3. Dictionary-based skill extraction

![NLP extraction workflow](../assets/architecture/nlp_pipeline.svg)

The CSV dictionary requires `skill`, `category` and `aliases` columns. Aliases are pipe-separated and normalized using the same preprocessor. Invalid rows missing skill or category are skipped. Cached, case-insensitive regular expressions use boundaries that avoid matching inside word characters and `+` or `#` sequences.

The implemented candidate selection is:

1. Find all matching spans for canonical names and aliases in normalized text.
2. Sort by decreasing span length, then start position, then canonical skill name.
3. Skip overlapping spans; reserve the selected span before contextual filtering.
4. Reject a selected candidate if an ambiguity or negation rule applies.
5. Sort accepted spans by position and deduplicate canonical names by category.

The order in step 3 matters: a rejected longer match can still suppress overlapping candidates. This is a limitation of the current implementation, not a learned ranking model.

Standalone `r` and `go` patterns are deliberately skipped to reduce ambiguous matches. The ambiguity rules address selected uses of Excel, React, Rust and Swift. Negation checks use up to the preceding 150 characters in the current clause (split at selected punctuation and contrast words), looking for patterns ending immediately before the skill. They do not guarantee full linguistic negation scope.

| Illustrative input | Interpretation |
| --- | --- |
| `I excel at communication` | The Excel ambiguity rule rejects this use |
| `No experience with Python` | The immediate negation rule rejects Python |
| `No experience with Python, Java or SQL` | Coordinated negation can be missed for later skills |
| `Currently learning Go and R` | Standalone suppression can miss genuine mentions |
| `I can react calmly under pressure` | An uncovered phrase can produce a false positive |

The latter three illustrate errors previously recorded during independent validation. These examples are not a new execution of the tests.

## 4. Exact skill comparison

Let $R$ represent the set of canonical resume skills and $J$ the set of canonical required skills.

- Matched skills: $R \cap J$
- Missing skills: $J \setminus R$
- Additional skills: $R \setminus J$

For nonempty requirements:

$$
M = \frac{|R \cap J|}{|J|} \times 100
$$

$$
G = 100 - M
$$

Here $M$ is exact match percentage and $G$ is skill gap percentage. The comparison helper returns zero if no required skill is found, while the analysis engine sets the gap to unavailable and reports **Insufficient Job Skill Data**. Category-level coverage uses the same intersection logic within each category.

| Exact score | Implemented label |
| --- | --- |
| 80% or above | Highly Suitable |
| 60% to below 80% | Moderately Suitable |
| 40% to below 60% | Needs Improvement |
| Below 40% | Low Skill Match |

These are project-defined labels of extracted skill coverage, not validated hiring recommendations.

### Illustrative calculation

For a Frontend Developer example with required HTML, CSS, JavaScript, Git and React, a resume containing HTML, CSS and JavaScript has three exact matches out of five: 60% coverage and a 40% gap. Git and React remain missing; the learning roadmap targets both.

## 5. Transformer-based semantic matching

![Semantic matching workflow](../assets/architecture/semantic_matching.svg)

**Model:** `sentence-transformers/all-MiniLM-L6-v2` (384-dimensional embeddings; CPU execution).

The embedding input contains the canonical skill name, its category, and its description (or a fallback description). The model generates normalized NumPy vectors. The model and dictionary embeddings are cached in memory. No fine-tuning is performed by this pipeline.

For nonzero vectors $u$ and $v$, cosine similarity is:

$$
\cos(u,v) = \frac{u \cdot v}{\|u\|_2\|v\|_2}
$$

For L2-normalized vectors, this reduces to the dot product. The implementation clips scores to the interval from -1 to 1 and rounds to four decimal places before threshold comparison.

For every missing required skill, the engine compares it with **all** extracted resume skills, including exact matches already present in the resume. It selects the highest scoring resume skill. The default threshold is 0.60; a score equal to the threshold qualifies. A missing skill without a qualifying relationship is classified as unrelated missing. Multiple requirements can share the same best resume skill; this is not a one-to-one assignment algorithm.

A qualifying pair is marked **Potentially Related**, not an exact match or evidence of proficiency. If there are no missing requirements, semantic comparison is unnecessary. If the semantic engine fails, the exact report remains available.

### Coverage calculation

Let $N$ be the number of distinct required skills, $E$ the number exactly matched, $P$ the number of missing requirements with a qualifying relationship, and $U$ the number of unrelated missing requirements. For nonempty requirements and successful semantic analysis:

$$
C_e = \frac{E}{N} \times 100
$$

$$
C_p = \frac{P}{N} \times 100
$$

$$
C_u = \frac{U}{N} \times 100
$$

$$
C_r = \frac{E+P}{N} \times 100
$$

The three disjoint requirement counts satisfy $E+P+U=N$. Combined relevance $C_r$ is not the exact match score and is not a probability. If no recognizable requirements exist, semantic coverage is unavailable.

## 6. Resume quality methodology

A separate rule-based analysis examines the original readable text for contact information, skills, education, experience/projects, structure and content. The category caps are:

| Category | Maximum points |
| --- | ---: |
| Contact information | 15 |
| Technical skills | 20 |
| Education | 15 |
| Experience or projects | 20 |
| Structure and readability | 20 |
| Content quality | 10 |
| **Total** | **100** |

The normalized sum of category scores is the quality score, when sufficient content is available. ATS-oriented checks and improvement recommendations supplement the score. Neither the score nor the checks establish compatibility with a particular commercial ATS.

## 7. Learning recommendations

The engine iterates over all exactly missing skills, retrieves curated learning-resource details or a generic search fallback, and orders recommendations by priority then skill name. Related skill information changes the learning strategy but does not remove missing skills from the roadmap. A potential match score of 100% assumes all identified requirements are eventually covered; it is not a forecast.

## 8. Experimental evaluation methodology

NLP skill extraction compares expected and detected canonical skill sets. True positives are correct detections, false positives are extra detections, and false negatives are missed expected skills. Aggregate precision, recall and F1 measure detection performance; exact-case accuracy counts cases whose complete detected skill set equals the expected set.

For nonzero denominators:

$$
P_r = \frac{TP}{TP+FP}
$$

$$
R_c = \frac{TP}{TP+FN}
$$

$$
F_1 = \frac{2 P_r R_c}{P_r+R_c}
$$

Semantic evaluation is a separate binary classification of labelled skill pairs at a threshold. Accuracy counts correct positive and negative classifications. The saved independent semantic validation contains 20 pairs; 0.60 achieved 80% accuracy and 75% F1, versus 75% accuracy and 66.67% F1 at 0.65. The same validation examples informed the threshold choice, so these figures are not an untouched final test result.

| NLP experiment | Cases | Precision | Recall | F1 | Exact-case accuracy |
| --- | ---: | ---: | ---: | ---: | ---: |
| Baseline development | 25 | 94.92% | 100% | 97.39% | 88% |
| Enhanced development | 25 | 100% | 100% | 100% | 100% |
| Independent validation | 20 | 91.67% | 94.29% | 92.96% | 85% |

These are stored experimental results, not new benchmark runs. The datasets are small, manually authored examples, with limited evidence about real-world generalization. The detailed evaluation documentation is planned for the next showcase stage.

## 9. Limitations and future investigation

- Extend negation scope across coordinated lists and improve ambiguous skill detection.
- Improve recognition of standalone programming-language names without excessive false positives.
- Evaluate coverage of the skill dictionary across domains and evolving terminology.
- Separate threshold tuning from a larger untouched test set; evaluate subgroup performance before any real recruitment use.
- Distinguish mentions, proficiency and experience evidence; semantic similarity alone cannot establish skill transfer.
- Validate the quality rubric with external reviewers; it currently reflects handcrafted rules.
- Improve reproducibility if a sanitized implementation and licensed datasets can later be released.

## 10. Technical provenance

This description is based on static inspection of the private application modules, the stored evaluation summaries and the existing project documentation. It does not disclose the private source code or claim a new execution of the application. The diagrams are conceptual explanations of the inspected implementation.
