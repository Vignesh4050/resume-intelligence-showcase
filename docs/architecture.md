# System Architecture — Resume Intelligence

[Back to project overview](../README.md) | [Technical methodology](methodology.md)

## 1. Architectural overview

Resume Intelligence is a modular Python application with a Streamlit presentation layer, deterministic NLP extraction, optional pretrained transformer-based semantic matching, rule-based resume quality assessment and report generation. This document describes the inspected private cloud deployment source; it is a public technical description, not a distribution of the private source code.

![System architecture and logical data flow](../assets/architecture/system_architecture.svg)

The diagram represents logical data flow, not an exhaustive Python import graph. The analysis engine builds a structured report; the application then creates a learning roadmap and presents the results.

## 2. Layers and module responsibilities

| Layer | Modules | Responsibility |
| --- | --- | --- |
| Presentation | `app.py`, `ui_style.py`, `semantic_dashboard.py`, `resume_quality_dashboard.py` | Input controls, result metrics, charts and tables |
| Input and ingestion | `input_validator.py`, `resume_parser.py`, `job_role_engine.py` | Validate uploads and job text, retrieve readable PDF text and predefined role descriptions |
| NLP | `text_preprocessor.py`, `skills_extractor.py`, `context_analyzer.py` | Normalize input, identify technical skills, filter selected contextual errors and group canonical skills |
| Analysis | `analysis_engine.py`, `similarity_engine.py`, `semantic_engine.py` | Exact comparison, category-level analysis and optional semantic relevance |
| Quality | `resume_quality_engine.py`, `resume_structure_analyzer.py`, `resume_content_analyzer.py`, `ats_analyzer.py`, `resume_improvement_engine.py` | Assess raw resume content and generate improvement suggestions |
| Recommendations | `recommendation_engine.py` | Prioritized learning resources and related-skill guidance |
| Reporting | `report_generator.py`, `semantic_pdf.py`, `resume_quality_pdf.py` | Produce comprehensive PDF reports |
| Evaluation | `pages/1_Model_Performance.py`, stored evaluation JSON files | Present recorded NLP and semantic experimental results |
| Cloud storage policy | `pages/2_Analysis_History.py`, cloud controls in `app.py` | Display disabled history and saving; no shared SQLite history writes through the disabled feature |

## 3. End-to-end request flow

1. The user supplies a text-readable PDF and selects a predefined role or enters a custom job description. A predefined role is represented through a generated job description.
2. The interface checks file metadata and validates the job description, then creates a temporary PDF file for analysis.
3. The parser delegates to the input validator, which validates the PDF and returns its readable text. Limits include 10 MiB, 20 pages, 200,000 resume characters and 20,000 job-description characters.
4. The analysis engine preprocesses the resume and job text and invokes the same skill extraction pipeline on both.
5. Exact comparison determines matched, missing and additional skills; category-level coverage is calculated independently.
6. If enabled, semantic comparison identifies potentially related skills for the missing requirements. Exact results remain available if the semantic component fails.
7. The original readable resume text is passed to the structure, content and quality analysis pipeline, followed by the resume improvement engine.
8. The interface uses the integrated report to create a prioritized learning roadmap. Results are displayed in Streamlit; the PDF export is generated from the analysis.
9. Normal temporary-file cleanup is attempted by the application. Downloaded reports and remote processing remain subject to the privacy limitations below.

## 4. Data resources

| Resource | Purpose |
| --- | --- |
| `data/skills_database.csv` | Canonical skill names, categories and aliases |
| `data/skill_descriptions.json` | Descriptions used to construct semantic embedding input |
| `data/job_roles.json` | Predefined job roles and requirements |
| `data/learning_resources.json` | Learning priorities, resources, topics and estimated durations |
| NLP and semantic evaluation/validation datasets | Authored examples for experimental assessment |
| `evaluation/baseline_evaluation_results.json` | Recorded baseline experiment |
| `evaluation/enhanced_evaluation_results.json` | Recorded enhanced experiment |
| `evaluation/independent_evaluation_results.json` | Recorded independent validation |

These filenames describe internal resources. The resources themselves are not distributed in this showcase.

## 5. NLP subsystem

![NLP extraction pipeline](../assets/architecture/nlp_pipeline.svg)

The extraction subsystem normalizes terms and aliases, builds cached regular expressions, finds candidate spans, resolves overlap using longer-match priority and applies context rules. Accepted matches are deduplicated and grouped by canonical category. See [technical methodology](methodology.md) for details and known limitations.

## 6. Semantic subsystem

![Semantic skill matching workflow](../assets/architecture/semantic_matching.svg)

The model runs on CPU and caches normalized skill embeddings. Each missing requirement is compared with the extracted resume skills. The best available relationship is retained only if it meets the configured threshold. The exact match score is never overwritten by semantic relevance.

## 7. Local versus cloud architecture

| Capability | Local edition | Private cloud demonstration |
| --- | --- | --- |
| Resume and job analysis | Implemented | Implemented |
| Optional semantic analysis | Implemented | Implemented |
| Quality assessment and PDF reports | Implemented | Implemented |
| Experimental performance dashboard | Implemented | Implemented |
| Consent-based SQLite summary history and comparison | Documented local capability | Disabled |
| Intended use | Single-user academic application | Private demonstration using synthetic data |

The cloud repository retains some local-edition modules, but their presence is not evidence that the cloud history feature is enabled. The active cloud history page explicitly states that it does not read or write the shared SQLite database.

## 8. Reliability and privacy boundaries

- Invalid inputs are rejected through validation; scanned PDFs without readable text require preprocessing outside the application.
- Semantic model availability is optional for exact matching; its failures are captured separately.
- Normal temporary-file cleanup is attempted, but abrupt termination can leave artifacts.
- Model caching reduces repeated encoding work; it is not a claim of guaranteed latency.
- The cloud deployment is private; synthetic resumes and job descriptions are intended for demonstrations.
- The public showcase does not expose source code, credentials, real resumes or private deployment links.
- These controls are not a guarantee of malware protection, secure erasure, or multi-tenant isolation.

## 9. Documentation scope

This architecture is based on static inspection of the application modules and recorded project documentation. It is not a newly executed integration test, security audit or formal dependency graph. Public reproducibility is limited because the application source and deployment remain private.
