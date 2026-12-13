# LLM Multi-Agent Systems vs. Single-Agent Baselines: A Systematic Review

[![Protocol](https://img.shields.io/badge/Protocol-v1.4-orange)](deliverables/Deliverable_C_Systematic_Review_Protocol.md)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

This systematic review examines when LLM multi-agent systems outperform single-agent baselines and how compute, task structure, and coordination affect the comparison. It includes 59 studies, with 87 paired comparisons from 34 comparative studies and 124 references.

The review used an open-web search and citation snowballing, with screening and eligibility reported using PRISMA 2020. See the [protocol](deliverables/Deliverable_C_Systematic_Review_Protocol.md) and [search log](data/search_log.json).

## Key findings

| Baseline | Studies | Comparisons | Multi-agent wins | Ties | Losses | Mixed |
|---|---:|---:|---:|---:|---:|---:|
| All comparisons | 34 | 87 | 53 (60.9%) | 5 | 17 | 12 |
| Tier 1 as originally coded | 7 | 15 | 3 (20.0%) | 0 | 7 | 5 |
| Weak or unmatched baselines | 27 | 72 | 50 (69.4%) | 5 | 10 | 7 |

The original Tier 1 classification combines several budget definitions. Its win rate was 49.4 percentage points lower than the rate with weaker or unmatched baselines. Differences in tasks, models and comparator strength limit causal interpretation. Omitting one Tier 1 study at a time gives win rates from 10.0% to 23.1%. Both wins on decomposable tasks came from Kim et al.

A [supplementary source check and search](data/supplement/README.md) found 3 wins in 10 comparisons with explicit token controls, including some with comparator or outcome caveats. It also identified a study for formal screening outside the original dataset.

Direct wall-clock latency was reported in 9 of 59 studies, with three additional studies reporting proxies. Seven studies reported dollar costs or cost ratios. The [manuscript](deliverables/Deliverable_F_Final_Review_Manuscript.md) discusses the reporting gaps and failure mechanisms. The [evidence matrix](data/evidence_matrix.json) and [statistical outputs](data/verified_stats.json) contain the underlying counts.

---

## 📁 Repository Structure

```
├── README.md                                  # Repository overview and reproduction guide
├── LICENSE                                    # MIT License
├── deliverables/                              # Final submission deliverables & manuscripts
│   ├── Deliverable_A_Journal_Intelligence_Report.md
│   ├── Deliverable_B_Topic_and_Novelty_Report.md
│   ├── Deliverable_C_Systematic_Review_Protocol.md
│   ├── Deliverable_D_Literature_Evidence_Register.md
│   ├── Deliverable_E_Critical_Synthesis_Report.md
│   ├── Deliverable_F_Final_Review_Manuscript.md     # Full Journal Manuscript (v4 Final)
│   ├── Deliverable_F_Final_Review_Manuscript.docx   # Submission-ready Word format
│   ├── Deliverable_G_Evidence_and_Reproducibility_Appendix.md
│   ├── Deliverable_G_Evidence_and_Reproducibility_Appendix.docx
│   ├── Deliverable_H_Oral_Defense_and_Submission_Pack.md
│   └── Deliverable_H_Oral_Defense_and_Submission_Pack.docx
├── data/                                      # Complete empirical datasets, PRISMA logs, and figures
│   ├── bibliography.bib                       # 124 references in BibTeX
│   ├── cite_map.json                          # Citation keys mapped to numbered indices [1]–[124]
│   ├── evidence_matrix.json                   # Detailed extraction of all 59 included studies
│   ├── included_studies.csv                   # Tabular list of 59 included studies & metadata
│   ├── screening_records.csv                  # PRISMA dual-screener inclusion/exclusion logs
│   ├── quality_appraisal.csv                  # Newcastle-Ottawa / CASP quality scores
│   ├── search_log.json                        # Search queries, date ranges, hit counts
│   ├── verified_stats.json                    # Exact statistical figures & confidence intervals
│   ├── fig1_prisma.png                        # PRISMA flow diagram (300 DPI)
│   ├── fig2_win_rates.png                     # Task-family win rates with Wilson 95% CIs (300 DPI)
│   ├── fig3_forest_effects.png                # Forest plot of performance deltas (300 DPI)
│   └── fig4_decision_workflow.png             # Architecture selection decision flowchart (300 DPI)
├── scripts/                                   # Audit and data-processing pipelines
│   ├── verify_audit.py                        # 15-point automated data integrity audit script
│   ├── compute_stats.py                       # Statistical calculation engine (Wilson CIs, p-values)
│   ├── build_manuscript_v4.py                 # Manuscript generator incorporating referee remediations
│   ├── build_deliverables_deg.py              # Deliverables D, E, G build pipeline
│   └── export_docx.py                         # Word and figure export
├── reviews/                                   # Referee peer review rounds & rebuttal packages
│   ├── external_referee_response.md           # Formal Round-1 and Round-2 referee response letter
│   ├── manuscript_v4_final.md                 # Certified final manuscript text
│   └── reviewer_response_matrix.md            # Point-by-point reviewer comment resolution matrix
├── phase_logs/                                # Verification gates for Phases 1 through 10
└── agents/                                    # Specialized autonomous research agent extraction records
```

---

## Reproduction and verification

From a clean clone with Python 3.10 or newer, create an environment and install the audit dependencies.

```bash
git clone https://github.com/Adi4545/llm-mas-systematic-review.git
cd llm-mas-systematic-review
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install python-docx jsonschema
python3 scripts/verify_audit.py
```

On Windows PowerShell, activate the environment with `.\.venv\Scripts\Activate.ps1` and use `python -X utf8` in place of `python3`.

The audit writes [`data/verification_report.json`](data/verification_report.json) and exits with a nonzero status if any check fails. A passing run prints `"passed": "15/15"`. Its checks cover repository artifacts, including data schemas, counts, citation alignment, and document structure. Verification of the study extractions against the original papers requires a separate source check.

To regenerate the statistical tables, manuscript Markdown, appendix, figures, and Word files before auditing, run the following in the same environment. The scripts rewrite generated artifacts.

```bash
python3 -m pip install matplotlib
python3 scripts/compute_stats.py
python3 scripts/build_deliverables_deg.py
python3 scripts/build_manuscript_v4.py
python3 scripts/export_docx.py
python3 scripts/verify_audit.py
```

---

## 📊 Deliverables Summary

| Deliverable | Format | Description |
|---|---|---|
| **Deliverable F** | `.md`, `.docx` | **Full Systematic Review Manuscript** formatted for IEEE/ACM / Elsevier standards. |
| **Deliverable G** | `.md`, `.docx` | **Evidence & Reproducibility Appendix**, including raw extraction tables, quality appraisals, and prompt definitions. |
| **Deliverable H** | `.md`, `.docx` | **Oral Defense & Submission Pack**, with executive slide deck outlines, examiner Q&A defense briefs, and rebuttal scripts. |
| **Deliverables A–E** | `.md` | Journal intelligence, topic novelty reports, review protocol, and literature evidence registers. |

---

## 📜 Citation

```bibtex
@article{sharma2026systematic,
  title={When Do Multiple Agents Outperform One? A Systematic Review and Meta-Analysis of LLM Multi-Agent Systems vs. Single-Agent Baselines},
  author={Sharma, Aditya and Contributors},
  journal={Systematic Literature Review Repository},
  year={2026},
  url={https://github.com/Adi4545/llm-mas-systematic-review}
}
```

---

## 📄 License
This project is licensed under the [MIT License](LICENSE).
