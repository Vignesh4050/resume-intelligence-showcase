# Software Testing and Performance — Resume Intelligence

[Project overview](../README.md) · [Experimental evaluation](evaluation.md) · [System architecture](architecture.md)

## 1. Verification scope

Software verification is distinct from NLP and semantic model evaluation. Functional tests assess whether the implemented pipeline behaves as intended on specified cases; evaluation metrics quantify agreement with labels. Neither guarantees deployment security or performance on unseen data.

The following results are historical records, not tests executed for this showcase. Local results are sourced from the application's `RELEASE_NOTES.md` (1.0.0 release candidate). Cloud acceptance results are from the developer-reported Phase 17E checklist.

## 2. Local verification record

| Test group | Recorded result |
| --- | --- |
| Regression scripts (Phase 15G) | 26/26 passed; 78.12 seconds |
| Input validation | 16/16 passed |
| System edge cases | 16/16 passed |
| Security controls | 8/8 passed |
| Interface refinement | 8/8 passed |
| Final local acceptance checklist | 11/11 passed (developer-reported) |
| Dependency audit | 80 packages; no known vulnerabilities or skipped packages reported at the time |
| Dependency consistency (`pip check`) | Passed (developer-reported) |

The four targeted groups total 48 checks; they are not added to regression scripts or acceptance checks to claim a unique total. The tests cover different scopes and may overlap. The audit is historical, not a current vulnerability scan.

Local acceptance covered standard resume analysis, PDF downloads, invalid PDF rejection, analysis without semantic matching, consent-based history, search/rename, version comparison, report downloads, deletion confirmation, offline analysis and dependency consistency. These are reported checks, not exhaustive evidence for every possible scenario.

## 3. Private cloud demonstration acceptance (Phase 17E)

| Check | Developer-reported result |
| --- | --- |
| Standard analysis preserves baseline scores | Passed |
| Predefined job roles | Passed |
| Custom job descriptions | Passed |
| Semantic-disabled analysis | Passed |
| Skill charts and tables | Passed |
| Learning recommendations | Passed |
| Comprehensive PDF downloads and opens | Passed |
| Invalid PDF rejection | Passed |
| Evaluation overview | Passed |
| NLP and semantic evaluation tabs | Passed |
| Experimental JSON report download | Passed |
| History disabled notice | Passed |
| Save Analysis remains disabled | Passed |
| Private application access | Passed |
| Five consecutive analyses | Passed |
| No new width deprecation warnings | Passed |
| No critical runtime errors | Passed |

These 17 checks were reported as passing during the acceptance session. This does not guarantee future uptime, absence of vulnerabilities or equivalent behavior in a public multi-user deployment. The local edition includes consent-based history; the cloud demonstration disables saving and history.

## 4. Recorded performance observations

The local release notes report the following measurements from the development computer:

| Operation | Recorded time | Scope |
| --- | ---: | --- |
| Semantic-enabled full PDF analysis | 20.752 ms | Mean of five warm repetitions |
| Comprehensive PDF generation | 31.615 ms | Mean of five warm repetitions |
| First analysis, normal mode | 2,642.262 ms | Separate first-run observation |
| First analysis, offline mode | 446.849 ms | Separate first-run observation |

The two first-run observations are not a controlled speedup experiment. Hardware details, raw per-run timings and dispersion are not included in the inspected release notes. The warm figures are not end-to-end internet response times and should not be interpreted as cloud latency or cold-start performance. No new performance benchmark was run for this documentation.

## 5. Illustrative integration baseline

The release notes record an original sample analysis with 60% exact match, 80% combined semantic relevance, 87/100 resume quality and 8/9 ATS-oriented checks. These are outputs for one sample, not measures of model accuracy. Combined semantic relevance includes potentially related skills and does not establish proficiency or change the exact-match score.

## 6. Reproducibility and next verification steps

The public showcase contains aggregate experimental evidence and technical documentation, not executable application code or a complete labeled dataset. A reader can recompute metrics from the exported counts but cannot independently rerun the private NLP and semantic pipelines from this repository alone.

Recommended future verification: preserve test fixtures and environment versions; rerun tests on a clean environment; record hardware, model cache state, input size, repeated timings and variability; measure cold and warm latency separately; extend the independent labeled dataset and keep a final untouched test set; perform a current dependency and deployment security review before broader access.

Use only synthetic resumes and authorized non-sensitive job descriptions for demonstrations. No private deployment URL, credentials or original resume data is included in this document.

[Return to project overview](../README.md)
