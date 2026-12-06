# Application Demonstration — Resume Intelligence

[Back to project overview](../README.md) | [Methodology](methodology.md) | [Evaluation](evaluation.md)

This guide describes two controlled demonstration scenarios for the implemented private application. The supplied PDFs and job descriptions are fictional test fixtures, not real applicant records. The expected scores below follow the exact-set matching formula; they are not newly observed application outputs or evidence of population-level accuracy.

## 1. Frontend Developer — exact matching and recommendations

- Input: [Synthetic frontend resume](../samples/synthetic_resume.pdf)
- Job requirements: [Frontend job description](../samples/frontend_job_description.txt)
- Application mode: Select Predefined Job Role → Frontend Developer.
- Enable AI-Powered Semantic Matching; default threshold: 0.60.
- Select Analyze Resume. Use the custom job description file if testing custom mode separately.

| Item | Intended result |
| --- | --- |
| Extracted resume skills | HTML, CSS, JavaScript |
| Required skills | HTML, CSS, JavaScript, React, Git |
| Exact matches | HTML, CSS, JavaScript |
| Missing exact skills | Git, React |
| Exact match | 3 / 5 = 60% |
| Exact gap | 2 / 5 = 40% |
| Suitability label | Moderately Suitable (application heuristic) |

Check actual results before recording. Semantic coverage, quality score and ATS-oriented checks depend on the current implementation and are not prescribed here. Related skills remain missing from the exact-match perspective. The roadmap should address the missing skills. Export the analysis using the application's PDF download control; the suggested public filename is `sample_analysis_report.pdf`.

## 2. Backend Developer — semantic comparison

- Input: [Synthetic backend resume](../samples/synthetic_backend_resume.pdf)
- Requirements: [Custom backend job description](../samples/backend_job_description.txt)
- Application mode: Enter Custom Job Description. Paste the entire supplied description. Do not select the predefined Backend Developer role, which has a different skill list.
- Enable AI-Powered Semantic Matching and select threshold 0.60.
- Select Analyze Resume and verify that the displayed resume filename matches the backend fixture.

| Item | Intended result |
| --- | --- |
| Extracted resume skills | Python, Flask, PostgreSQL |
| Required skills | Python, Django, MySQL |
| Exact matches | Python |
| Missing exact skills | Django, MySQL |
| Exact match | 1 / 3 = 33.33% |
| Exact gap | 2 / 3 = 66.67% |

Historical development-pair records show Flask–Django similarity 0.7957 and MySQL–PostgreSQL similarity 0.8270. These are prior pair scores, not measured results for this demonstration. The engine selects the best matching detected skill for each missing requirement; inspect the actual returned pairs. If both missing requirements qualify as potentially related, related coverage is 2 / 3 = 66.67%, and combined relevance is 100%. This conditional example does not establish exact proficiency. Export the backend report separately as `sample_semantic_report.pdf` if desired.

## 3. Capture protocol

Capture genuine application screenshots after each completed analysis, retaining the relevant titles, labels and values. Suggested filenames:

| Filename (under `assets/screenshots/`) | Scenario and view |
| --- | --- |
| `01_home.png` | Frontend upload and job selection |
| `02_analysis_overview.png` | Frontend exact score and skill gap |
| `03_skill_comparison.png` | Frontend matched and missing skills |
| `04_semantic_analysis.png` | Backend semantic relationships and coverage |
| `05_resume_quality.png` | Frontend quality assessment and category scores |
| `06_learning_roadmap.png` | Frontend missing-skill recommendations |
| `07_model_performance.png` | Model Performance page with dataset labels |
| `08_pdf_report.png` | Actual frontend PDF report preview |

Use Windows Snipping Tool or equivalent, preferably a consistent browser zoom and legible width. Capture only the application content; exclude browser address bar, account menus, notifications, local paths and other unrelated content. If panels do not fit in one frame, use additional clearly named screenshots instead of cropping out metric labels. Do not change output values or fabricate results. Re-run the frontend fixture before capturing its later panels if the backend analysis has replaced it.

## 4. Report and privacy verification

Download the real report for each desired scenario directly from the application. Open and inspect every page, including any metadata, embedded links and contact fields. Check that the input filename, job requirements, exact scores, semantic settings (where shown), quality assessment and recommendations are consistent with the captured run. Use only fictional inputs and avoid including identifiers, private deployment URLs, session information, credentials or real applicant details. Saving and Analysis History are disabled in the private cloud demonstration. Do not publish the source code or change application visibility to create this showcase.

If the observed exact scores differ from the intended values, inspect the actual extracted skill lists before documenting the result. Record actual semantic coverage and quality values rather than replacing them with historical numbers. The public showcase is documentation and demonstration evidence, not a runnable release.

## 5. Observed Demonstration Results

Both controlled demonstration scenarios were executed
using fictional resumes and synthetic job requirements.

| Metric | Frontend | Backend |
| --- | ---: | ---: |
| Exact match | 60.00% | 33.33% |
| Skill gap | 40.00% | 66.67% |
| Related skill coverage | 20.00% | 66.67% |
| Combined relevance | 80.00% | 100.00% |
| Resume quality | 87/100 | 90/100 |
| ATS-oriented checks | 8/9 | 8/9 |

The results demonstrate application functionality and
are not population-level model performance estimates.

## 6. Publication Status

Application screenshots, synthetic inputs and an
application-generated sample report are available
through the [main project README](../README.md).

The original application source code and cloud deployment
remain private.