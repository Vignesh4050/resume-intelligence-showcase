# Resume Intelligence & Skill Gap Analyzer

**Intelligent Resume Analysis and Skill Gap Recommendation System**

An academic Data Science project combining natural language processing, pretrained transformer embeddings, skill-gap analysis and explainable resume assessment.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-5B4B8A?style=flat-square)
![Sentence Transformers](https://img.shields.io/badge/Sentence_Transformers-MiniLM-2563EB?style=flat-square)
![Status](https://img.shields.io/badge/Application-Implemented-2EA44F?style=flat-square)
![Scope](https://img.shields.io/badge/Repository-Public_Showcase-64748B?style=flat-square)

> **Repository scope:** This repository presents the project's technical design, methodology and reported experimental evidence. The application source code and private cloud demonstration are maintained separately. This repository is not a runnable distribution or an open-source release.

## Contents

- [Project overview](#project-overview)
- [Problem statement and objectives](#problem-statement-and-objectives)
- [Implemented features](#implemented-features)
- [System architecture](#system-architecture)
- [Technical methodology](#technical-methodology)
- [Technology stack](#technology-stack)
- [Experimental evaluation](#experimental-evaluation)
- [Illustrative analysis](#illustrative-analysis)
- [Testing and verification](#testing-and-verification)
- [Deployment and privacy](#deployment-and-privacy)
- [Limitations and future work](#limitations-and-future-work)
- [Showcase status](#showcase-status)
- [Technical Documentation](#technical-documentation)
- [Experimental Results and Visualizations](#experimental-results-and-visualizations)
- [Application Demonstration](#application-demonstration)
- [Sample Inputs and Reports](#sample-inputs-and-reports)
- [Author](#author)

## Project overview

Resume Intelligence helps users understand how the technical skills expressed in a text-readable PDF resume align with a selected job role or a custom job description. It extracts and normalizes skill mentions, compares them with job requirements, identifies missing skills and optionally finds potentially related skills through semantic similarity. The application also evaluates resume structure and completeness, provides learning recommendations and generates downloadable PDF reports.

The project combines deterministic rules with pretrained language-model representations. It is intended as an educational career-development and decision-support tool, not an automated hiring system or a prediction of job eligibility.

## Problem statement and objectives

Resumes and job descriptions often use inconsistent terminology, abbreviations and related technology names. Exact keyword comparison alone may miss relevant relationships, while unrestricted semantic matching may incorrectly imply that familiarity with one technology proves proficiency in another.

The objectives are to:

- Extract technical skills while reducing ambiguous and negated mentions.
- Normalize aliases and compare unique skill sets against job requirements.
- Identify potentially transferable skills without treating them as exact matches.
- Provide explainable skill-gap and resume improvement recommendations.
- Evaluate the NLP and semantic components using labeled examples.
- Deliver an accessible interface with structured reports and privacy-aware deployment.

## Implemented features

| Component | Functionality |
| --- | --- |
| Resume processing | Text-readable PDF extraction and input validation |
| NLP skill extraction | Skill dictionary, alias normalization and context-aware filtering |
| Job role selection | Predefined roles and custom job descriptions |
| Exact matching | Matched, missing and additional technical skills; category-level comparison |
| Semantic matching | Optional embedding-based relationships between resume and required skills |
| Resume quality | Rule-based structure, completeness and content assessment |
| ATS-oriented checks | Basic resume readability and completeness indicators; not a commercial ATS score |
| Recommendations | Prioritized missing skills, learning resources and resume improvement suggestions |
| Reporting | Interactive Streamlit dashboards and downloadable PDF analysis |
| Model evaluation | Development and independent validation results |
| Local-edition history | Consent-based SQLite summaries, version comparisons and history reports |

Saving and history are disabled in the private cloud demonstration; they are local-edition features only.

## System architecture

```mermaid
flowchart TD
    A[Text-readable PDF resume] --> B[Input validation and text extraction]
    C[Predefined role or custom job description] --> D[Required skill extraction or lookup]
    B --> E[Text preprocessing and context-aware skill extraction]
    E --> F[Exact skill comparison]
    D --> F
    E --> G[Optional semantic matching]
    D --> G
    B --> H[Resume structure and quality assessment]
    F --> I[Integrated analysis]
    G --> I
    H --> I
    I --> J[Skill-gap and resume improvement recommendations]
    I --> K[Interactive dashboard]
    J --> K
    K --> L[Downloadable PDF report]
```

This diagram is a conceptual data-flow representation rather than a source-code dependency graph. If semantic analysis is disabled or unavailable, the exact matching pipeline remains available.

## Technical methodology

### 1. Input validation and preprocessing

The application validates PDF inputs, extracts readable text and normalizes text for technical skill recognition. The reviewed implementation specifies a maximum PDF size of 10 MiB, 20 pages, 200,000 resume text characters and 20,000 custom job-description characters. Image-only scanned PDFs require external OCR before upload; validation is not a complete malware defense.

### 2. Context-aware skill extraction

A curated skill dictionary, aliases and contextual rules identify technical skill mentions. For example, `JS` can normalize to JavaScript, and the word `React` in a software-development context is distinguished from ordinary uses of the verb where possible. Context rules also attempt to exclude negated experience. These rules remain imperfect, particularly for ambiguous short names and complex negation.

### 3. Exact skill matching

Let R be the set of unique extracted resume skills and J the set of required job skills.

- Matched skills: R ∩ J
- Missing skills: J − R
- Additional skills: R − J

For a non-empty required skill set:

$$
\text{Exact match (\%)} = \frac{|R \cap J|}{|J|}\times 100
$$

$$
\text{Skill gap (\%)} = 100 - \text{Exact match (\%)}
$$

These measures describe coverage of extracted requirements, not probability of employment. When requirements are absent, a meaningful coverage interpretation is unavailable; the exact comparison helper returns zero for an empty required set.

### 4. Semantic skill matching

The semantic component uses the pretrained `sentence-transformers/all-MiniLM-L6-v2` model to represent skill descriptions as 384-dimensional vectors. The project applies pretrained embeddings rather than training a transformer from scratch.

Cosine similarity compares two nonzero vectors u and v:

$$
\cos(u,v)=\frac{u\cdot v}{\|u\|_2\|v\|_2}
$$

For missing requirements, the engine searches for a potentially related resume skill and applies a configurable similarity threshold (default 0.60). Related requirements remain missing for exact-match purposes. A related-skill score is not evidence of competence or interchangeability.

For a non-empty required set, combined relevance coverage is the percentage of required skills classified as either exact matches or related (but not exact) matches. This avoids double-counting exact matches.

### 5. Resume quality assessment

The application uses a rule-based 100-point rubric:

| Category | Maximum points |
| --- | ---: |
| Contact information | 15 |
| Technical skills | 20 |
| Education | 15 |
| Experience or projects | 20 |
| Structure and readability | 20 |
| Content quality | 10 |
| **Total** | **100** |

This is a project-specific heuristic, not a validated measure of candidate quality. The system also provides separate ATS-oriented checks and improvement suggestions.

### 6. Recommendation and reporting

Missing skills are used to generate a prioritized learning roadmap. Resume quality findings inform content and structure improvement suggestions. The interface presents results through tables, charts and downloadable reports, keeping exact skill coverage, semantic relevance and resume quality separate.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Programming | Python |
| Interface | Streamlit |
| Text and PDF processing | PyMuPDF, regular expressions, rule-based NLP |
| Data processing | pandas, NumPy |
| Semantic representations | Sentence Transformers, Transformers, CPU PyTorch |
| Similarity and evaluation | scikit-learn, cosine similarity and classification metrics |
| Visualization | Plotly |
| PDF reports | ReportLab |
| Local storage | SQLite (local edition only) |
| Deployment and version control | Private Streamlit cloud demonstration, Git, GitHub |

## Experimental evaluation

### NLP skill extraction

Skill extraction is evaluated against manually labeled expected skill sets. True positives, false positives and false negatives are aggregated across examples to calculate precision, recall and F1. Exact-case accuracy requires the predicted skill set to equal the expected skill set for an entire example.

| Metric | Baseline development | Enhanced development | Independent validation |
| --- | ---: | ---: | ---: |
| Examples | 25 | 25 | 20 |
| Exact cases | 22 | 25 | 17 |
| True positives | 56 | 56 | 33 |
| False positives | 3 | 0 | 3 |
| False negatives | 0 | 0 | 2 |
| Precision | 94.92% | 100.00% | 91.67% |
| Recall | 100.00% | 100.00% | 94.29% |
| F1-score | 97.39% | 100.00% | **92.96%** |
| Exact-case accuracy | 88.00% | 100.00% | 85.00% |

The baseline and enhanced records use the development examples. The enhanced result reflects improvement on those examples; it is not an estimate of real-world accuracy. The independent validation record provides a separate, small evaluation and should not be assumed to establish production-level generalization.

### Semantic pair validation

A separate validation set contains 20 labeled skill pairs (10 related and 10 unrelated). The saved results compare two thresholds:

| Metric | Threshold 0.65 | Threshold 0.60 |
| --- | ---: | ---: |
| True positives | 5 | 6 |
| True negatives | 10 | 10 |
| False positives | 0 | 0 |
| False negatives | 5 | 4 |
| Precision | 100.00% | 100.00% |
| Recall | 50.00% | 60.00% |
| F1-score | 66.67% | 75.00% |
| Accuracy | 75.00% | 80.00% |

The 0.60 threshold improved recall and F1 in this small validation experiment while preserving observed precision. Because the threshold was evaluated on these examples, these numbers are not an untouched final test-set estimate. The perfect observed precision is limited to this sample and does not guarantee zero false positives in practice.

### Error analysis and interpretation

Previously reported independent NLP error cases include coordinated negation (e.g., multiple skills following a negative phrase), ambiguous short skill names such as Go and R, and ordinary-language uses of React. These motivate stronger context rules and larger, diverse evaluation sets. NLP extraction and semantic pair classification are distinct tasks; their metrics should not be merged into a single application accuracy figure.

**Evidence provenance:** The tables summarize the application's existing `baseline_evaluation_results.json`, `enhanced_evaluation_results.json` and `independent_evaluation_results.json` records. These records were inspected for this documentation; experiments were not rerun. Aggregate supporting evidence is available in the [evaluation directory](evaluation/validation_summary.json).

## Illustrative analysis

The following simple scenario illustrates exact matching, independently of any real person's resume.

| Input | Skills |
| --- | --- |
| Resume | HTML, CSS, JavaScript |
| Required | HTML, CSS, JavaScript, Git, React |
| Matched | HTML, CSS, JavaScript |
| Missing | Git, React |
| Exact match | 3 / 5 = 60% |
| Exact skill gap | 40% |

The learning roadmap can prioritize Git and React while retaining both as missing requirements for exact comparison. Any semantic relationships should appear separately. This example illustrates the scoring logic; it does not claim a newly executed end-to-end analysis.

## Testing and verification

The local development release notes record the following historical verification outcomes:

| Verification | Reported result |
| --- | ---: |
| Regression scripts | 26/26 passed |
| Input validation tests | 16/16 passed |
| System edge cases | 16/16 passed |
| Security control tests | 8/8 passed |
| Interface refinement tests | 8/8 passed |
| Final local acceptance checklist | 11/11 passed |

The subsequent private cloud acceptance checklist was reported as passed, covering standard analysis, predefined and custom job roles, semantic-disabled operation, report generation, invalid PDF rejection, evaluation dashboard, disabled storage controls and five consecutive successful analyses.

These are historical development and user-reported acceptance results, not newly executed tests, independent certification, or proof that the application is free of defects.

## Deployment and privacy

| Capability | Local edition | Private cloud demonstration |
| --- | --- | --- |
| Resume and job analysis | Available | Available |
| Optional semantic matching | Available | Available |
| PDF report export | Available | Available |
| Evaluation dashboard | Available | Available |
| Consent-based saved summaries | Available | Disabled |
| Analysis history and version comparison | Available | Disabled |

The cloud demonstration is private; only synthetic resumes and job descriptions should be used there. Files are processed on a remote server. Temporary-file cleanup is attempted but cannot be guaranteed following forced termination. Local SQLite summaries are not encrypted by default. Downloaded reports and backups can retain information. No claim of comprehensive security, forensic deletion or enterprise authentication is made.

This public showcase does not distribute the private source code, credentials, deployment URL or real resume data. It is documentation-only, so cloning this repository does not install the application.

## Limitations and future work

- Dictionary coverage and context rules may miss emerging skills or misinterpret ambiguous expressions.
- Text-only extraction does not support image-only scanned resumes without external OCR.
- Embedding similarity can suggest related technologies but cannot establish proficiency.
- The manually labeled evaluation sets are small and may not reflect the diversity of real resumes or job descriptions.
- Threshold tuning requires further evaluation on a separate, untouched test set.
- Resume quality and ATS-oriented indicators are heuristic and should not be used for automated employment decisions.
- Future work: larger diverse test sets, improved contextual negation and abbreviation handling, stronger layout-aware extraction, threshold calibration and privacy/security review before broader deployment.

## Showcase status

| Deliverable | Status |
| --- | --- |
| Application implementation | Completed in private project |
| Technical README and conceptual architecture | Included in this showcase README |
| Dedicated architecture and methodology documents | Published |
| Sanitized evaluation artifacts and charts | Published |
| Genuine application screenshots | Published |
| Synthetic resume and sample PDF report | Published |
| Public runnable application or source-code release | Not provided |
## Technical Documentation

Detailed technical documentation is available in the following sections.

| Documentation | Description |
| --- | --- |
| [System Architecture](docs/architecture.md) | Application layers, module responsibilities, data flow and deployment architecture |
| [Technical Methodology](docs/methodology.md) | NLP algorithms, mathematical models, semantic similarity and scoring methodology |
| [Experimental Evaluation](docs/evaluation.md) | NLP performance, semantic validation, confusion matrices, threshold analysis and experimental limitations |
| [Software Testing and Performance](docs/testing.md) | Regression testing, acceptance verification, performance observations and reproducibility |
| [Application Demonstration](docs/demonstration.md) | Synthetic scenarios and observed results |

### Architecture Diagrams

#### Overall System Architecture

![System Architecture](assets/architecture/system_architecture.svg)

#### NLP Skill Extraction Pipeline

![NLP Pipeline](assets/architecture/nlp_pipeline.svg)

#### Semantic Skill Matching Workflow

![Semantic Matching](assets/architecture/semantic_matching.svg)

The diagrams represent the logical architecture of the implemented
application. The original application source code and cloud deployment
are maintained separately in a private repository.

## Experimental Results and Visualizations

### NLP Skill Extraction Performance

![NLP Performance Comparison](assets/charts/nlp_performance_comparison.png)

### NLP Extraction Outcome Counts

![NLP Outcome Counts](assets/charts/nlp_outcome_counts.png)

### Semantic Threshold Analysis

![Semantic Threshold Comparison](assets/charts/semantic_threshold_comparison.png)

### Semantic Confusion Matrices

![Semantic Confusion Matrices](assets/charts/semantic_confusion_matrix.png)

### Evaluation Data

The following files contain aggregate experimental results
derived from the application's recorded evaluation evidence.

| Dataset | Format |
| --- | --- |
| [NLP Evaluation Metrics](evaluation/nlp_metrics.csv) | CSV |
| [Semantic Evaluation Metrics](evaluation/semantic_metrics.csv) | CSV |
| [Validation Summary](evaluation/validation_summary.json) | JSON |

The reported results are based on small, manually authored
development and validation datasets. They do not establish
general hiring accuracy or verified candidate proficiency.

For detailed experimental methodology and limitations, see
[Experimental Evaluation](docs/evaluation.md).



## Application Demonstration

The application was demonstrated using fictional resumes
and controlled job requirements.

### Analysis Dashboard

![Analysis Overview](assets/screenshots/02_analysis_overview.png)

### Semantic Skill Matching

![Semantic Analysis](assets/screenshots/04_semantic_analysis.png)

### Application Gallery

| Component | Screenshot |
| --- | --- |
| Application Interface | [View](assets/screenshots/01_home.png) |
| Analysis Overview | [View](assets/screenshots/02_analysis_overview.png) |
| Skill Comparison | [View](assets/screenshots/03_skill_comparison.png) |
| Semantic Analysis | [View](assets/screenshots/04_semantic_analysis.png) |
| Resume Quality | [View](assets/screenshots/05_resume_quality.png) |
| Learning Roadmap | [View](assets/screenshots/06_learning_roadmap.png) |
| Model Performance | [View](assets/screenshots/07_model_performance.png) |
| PDF Report Preview | [View](assets/screenshots/08_pdf_report.png) |

### Observed Demonstration Results

| Metric | Frontend | Backend |
| --- | ---: | ---: |
| Exact skill match | 60.00% | 33.33% |
| Skill gap | 40.00% | 66.67% |
| Related coverage | 20.00% | 66.67% |
| Combined relevance | 80.00% | 100.00% |
| Resume quality | 87/100 | 90/100 |
| ATS-oriented checks | 8/9 | 8/9 |

Combined relevance does not establish verified
technical proficiency or employment probability.

## Sample Inputs and Reports

| Resource | Description |
| --- | --- |
| [Frontend Resume](samples/synthetic_resume.pdf) | Fictional resume |
| [Frontend Job Description](samples/frontend_job_description.txt) | Synthetic requirements |
| [Backend Resume](samples/synthetic_backend_resume.pdf) | Fictional resume |
| [Backend Job Description](samples/backend_job_description.txt) | Custom requirements |
| [Sample Analysis Report](samples/sample_analysis_report.pdf) | Application-generated PDF report |
| [Demonstration Guide](docs/demonstration.md) | Methodology and observed results |

All demonstration inputs are synthetic.
The original application remains private.


## Author

**Vignesh Lingudkar**  
M.Sc. Data Science Student | B.Sc. Computer Science Graduate

Academic project focused on applied NLP, semantic similarity, model evaluation and intelligent software systems.

- [GitHub profile](https://github.com/Vignesh4050)
- [Professional portfolio](https://vlportfolio.figma.site/)

---

*Designed to make skill-gap analysis interpretable, measurable and actionable.*
