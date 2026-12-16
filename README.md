# IT Student Employability Research

**Authors:** Rakhimzhanova Yasmina and Utebayeva Anel

## 1. Overview

This project investigates factors associated with the employability of IT students who have little or no professional work experience.

The research focuses on the role of professional experience, academic projects, internships, technical skills, and communication skills in students' employment prospects.

The repository provides a reproducible data-analysis workflow, including data validation, descriptive statistics, data-quality checks, a domain model, and scientific visualizations.

**Data status:** The analysis uses real responses from an anonymous Google Forms survey of IT students (101 respondents, 89 of whom had sent at least one application). The sample is a small convenience sample, so all results are exploratory and cannot be generalized to the student population. The earlier synthetic demonstration data were removed.

A 4-page IEEE-format paper based on these results is in [`paper/`](paper/) (`main.tex`, `references.bib`, compiled `main.pdf`, and figures). The PDF can also be rebuilt from the LaTeX sources (see Section 10).

## 2. Research Questions

- **RQ1:** What factors are associated with difficulties in finding a first IT job among students with little or no professional experience?
- **RQ2:** How are academic projects and internships associated with employment-related outcomes?
- **RQ3:** How are technical and communication skills associated with employment-related outcomes?

## 3. Research Hypotheses

The following hypotheses are based on the earlier project work:

- **H1:** Lack of professional experience is associated with greater difficulty finding a first job.
- **H2:** Applicants with internship experience have a higher interview-invitation rate than applicants without one.
- **H3:** Higher self-rated technical skills are positively associated with the interview-invitation rate.

H1-H3 form the Holm-corrected primary family. Associations of projects and communication skills, of offer rates, and of current IT work are examined as exploratory tests (E1-E6, Section 6.3). The corresponding null hypotheses state that there is no association between the respective factors and the outcomes.

The hypotheses are tested exploratorily on the survey data (Section 6). With n = 101 two of the three primary tests (H1 and H2) remain significant after Holm correction, while H3 is not supported (Section 6.3). All results are associations in a convenience sample, not causal effects.

## 4. Dataset and Variables

The raw Google Forms export (Russian headers, with timestamps) is stored in `data/raw/` and is excluded from Git. `src/prepare_survey.py` converts it into the de-identified analysis file `data/survey/survey_clean.csv` (consent required, timestamps removed, identifiers S01-S101, answers translated to English). The file holds 101 records: the first 17 (S01-S17) are kept unchanged and the remaining 84 (S18-S101) are appended to them.

| Variable | Description |
|---|---|
| `student_id` | Anonymous code |
| `study_year`, `track` | Study stage (`1`-`4` = course, `master`, `graduate` = graduate within one year) and main track (incl. QA / Testing) |
| `professional_experience` | Professional IT experience (yes/no) |
| `academic_projects` | Number of study or personal projects |
| `internship` | Internship in an IT company (yes/no) |
| `technical_skills`, `communication_skills` | Self-rated skills, 1-5 |
| `applications_sent`, `interview_invitations`, `job_offers` | Job-search funnel counts |
| `working_in_it` | Currently working in IT (part-time or internship / full time) / searching / not searching |
| `perceived_difficulty` | Perceived difficulty of a first IT job without experience, 1-5 |
| `barriers` | Perceived barriers (multi-select, `;`-separated) |

Rates are undefined for the 12 respondents with zero applications; they are excluded from rate statistics (not set to zero) and kept in the perception analyses.

## 5. Methodology

The analysis workflow consists of the following stages:

1. Load the de-identified survey dataset.
2. Validate required columns and record identifiers.
3. Check numeric values and consistency between applications, interview invitations, and job offers (guardrails); exclude invalid records.
4. Calculate per-student interview invitation and job offer rates for applicants only (rate = count / applications; undefined when applications = 0).
5. Calculate descriptive statistics: mean, median, percentiles (p95, p99), and standard deviation.
6. Estimate bootstrap 95% confidence intervals for mean rates (5000 resamples).
7. Run the inferential tests (Section 6.3) and compare internship vs. no-internship applicants.
8. Generate visualizations and export them in PNG (300 DPI) and PDF formats.
9. Save statistical summaries and data-quality results for reproducibility.

The bootstrap uses a fixed random seed (`42`) to make the calculations reproducible.

Inferential steps (`src/inferential_analysis.py`): Mann-Whitney tests (exact permutation p-values with mid-ranks for small groups, tie-corrected asymptotic p-values for large groups such as the present ones), Cliff's delta, Spearman correlation, Wilson intervals for pooled rates, bootstrap CI for the group difference, Fisher's exact test, leave-one-out sensitivity, and Holm correction for the three primary tests (H1-H3). All other tests are exploratory and unadjusted.

With n = 101 (89 applicants) the intervals are much narrower than for a small sample, but the sample is still a convenience sample; p95 and p99 are shown for completeness only.

## 6. Results & Discussion

All numbers come from `results/` and are reproducible with the pipeline in Section 10.

### 6.1 Descriptive statistics (applicants only, n = 89)

| Indicator | n | Mean ± SD | Median | 95% bootstrap CI for mean |
|---|---:|---:|---:|---:|
| Interview invitation rate | 89 | 37.8% ± 29.8 | 30.4% | 31.8%-44.1% |
| Job offer rate per application | 89 | 15.0% ± 20.6 | 6.7% | 10.8%-19.1% |

Pooled over all applicants: 1,214 applications, 385 interview invitations (31.7%, Wilson 95% CI 29.2-34.4) and 136 offers (11.2%, 9.5-13.1).

Sample composition (n = 101): course 3 (40), course 4 (26), course 2 (14), master's students (8), graduates (7), course 1 (6); tracks: other IT (29), cybersecurity (26), software development (20), data / AI (18), networks and infrastructure (7), QA / testing (1). 52 respondents report professional experience and 49 an internship (35 both); 47 currently work in IT.

### 6.2 Baseline (no internship) vs. internship

| Indicator | No internship (40 applicants) | Internship (49 applicants) |
|---|---:|---:|
| Pooled interview rate (Wilson 95% CI) | 23.7% (20.3-27.5) | 37.8% (34.3-41.5) |
| Median student rate [IQR] | 22.8% [0.0-33.3] | 38.5% [28.6-66.7] |
| Pooled offer rate | 3.6% (2.3-5.6) | 17.0% (14.4-20.0) |
| Applicants with at least one offer | 12 / 40 | 43 / 49 |
| Currently working in IT (of 52 / 49 respondents) | 8 | 39 |

Mean difference in interview rate 26.9 pp (bootstrap 95% CI 16.0 to 38.0); Mann-Whitney p < 0.001, Cliff's delta = 0.58.

### 6.3 Hypothesis tests

| Test | n | Effect | p | Holm p |
|---|---:|---:|---:|---:|
| H1: perceived difficulty, no experience vs experience | 101 | delta = 0.32 | 0.003 | 0.006 |
| H2: interview rate, internship vs none | 89 | delta = 0.58 | < 0.001 | < 0.001 |
| H3: technical skills vs interview rate | 89 | rho = 0.12 | 0.265 | 0.265 |

H1 and H2 are supported after Holm correction; H3 is not. Among the exploratory (unadjusted) tests, technical skills and the number of projects are positively associated with the offer rate (rho = 0.41 and 0.49), the number of projects weakly with the interview rate (rho = 0.22, p = 0.038), and internship with currently working in IT (odds ratio 21.5). Full list: `results/tests_summary.csv`.

### 6.4 Perceived barriers (RQ1)

No professional experience 67/101 (66%), insufficient technical skills 55 (54%), no portfolio/projects 35 (35%), no employer response 25 (25%), few suitable vacancies 21 (21%), insufficient communication skills 10 (10%), other 3, language barrier 2. Median perceived difficulty is 4 of 5 (mean 3.9; 68% rate it 4 or 5).

### 6.5 Figures

Figures are produced by `src/visualize.py` (PNG 300 DPI and vector PDF): `reports/figures/fig1_internship_comparison`, `fig2_rate_distributions`, and the three-panel paper figure `paper/figures/fig_results`.

### 6.6 Data quality

0 missing values, 0 negative counts, 0 records with invitations > applications or offers > invitations. Flags: 12 respondents with zero applications (rate undefined), 7 respondents selected more than the requested 3 barriers, 8 respondents who report not searching but have sent applications. Flagged records were retained.

### 6.7 Interpretation

Respondents with internship experience report higher interview and offer rates and are far more often working in IT, and respondents without professional experience rate the search as harder. These are observational associations: students with internships may differ in skills, motivation or number of applications, and the internship may itself be the current job. Technical skills show no clear association with the interview rate but do with the offer rate (exploratory). With 49 vs 40 applicants the design can detect moderate effects (roughly |delta| >= 0.24 at alpha = 0.05, ignoring ties), but the sample remains a convenience sample and the results cannot be generalized.

## 7. Domain Model

The C4 container diagram (with the metric measurement nodes M1–M5), the entity and variable definitions, and the formal definitions of all metrics (rates, percentiles, bootstrap confidence interval, guardrails) are in [`docs/domain_model.md`](docs/domain_model.md).

The STRIDE threat model of the pipeline components is in [`docs/security_analysis.md`](docs/security_analysis.md). The research methodology is described in [`docs/methodology_passport.md`](docs/methodology_passport.md).

## 8. Baseline and Future Evaluation

The baseline is the group without internship experience. A future evaluation should use a larger multi-institution sample with a documented sampling frame and pre-registered sample size, adjust for confounders (year, track, number of applications) with count regression, and validate self-rated skills against objective assessments.

## 9. Repository Structure

```text
.
├── configs/
│   └── config.yaml
├── data/
│   ├── raw/                  (not published, excluded via .gitignore)
│   ├── survey/
│   │   └── survey_clean.csv
│   └── processed/
│       └── metrics_summary.csv
├── docs/
│   ├── domain_model.md
│   ├── methodology_passport.md
│   └── security_analysis.md
├── paper/
│   ├── main.tex, references.bib, main.pdf
│   └── figures/
├── notebooks/
│   ├── 01_data_analysis.ipynb
│   └── README.md
├── reports/
│   └── figures/
│       ├── fig1_internship_comparison.{png,pdf}
│       └── fig2_rate_distributions.{png,pdf}
├── results/
│   ├── analysis_summary.json
│   ├── inferential_summary.json
│   ├── statistical_summary.csv
│   ├── data_quality_summary.csv
│   ├── tests_summary.csv
│   ├── barriers_summary.csv
│   └── sample_description.csv
├── src/
│   ├── prepare_survey.py
│   ├── process_data.py
│   ├── statistical_analysis.py
│   ├── benchmark.py
│   ├── inferential_analysis.py
│   └── visualize.py
├── .gitignore
├── .python-version
├── requirements.txt
├── LICENSE
└── README.md
```

## 10. Reproducibility

The repository includes source scripts, the de-identified survey dataset, a configuration file, a Jupyter notebook, and generated analysis outputs. All random steps use seed `42`. The workflow is reproducible **from the de-identified file `data/survey/survey_clean.csv` onward**; the raw Google Forms export (Russian headers, timestamps) and the questionnaire are not released for privacy reasons.

The study uses descriptive and inferential statistics only, so there are no trained models: no pretrained weights are required. Logs of all computed metrics are stored in `results/`. The pipeline is lightweight and runs on a laptop in well under a minute. The authors' Python version is pinned in `.python-version` (3.14.3); the pipeline was also verified on Python 3.12.

### Quick start

Run everything from the repository root:

```bash
python -m pip install -r requirements.txt

python src/process_data.py          # data/survey -> data/processed
python src/statistical_analysis.py  # descriptive statistics, bootstrap CIs, data quality -> results/
python src/benchmark.py             # internship comparison -> results/analysis_summary.json
python src/inferential_analysis.py  # hypothesis tests, barriers -> results/
python src/visualize.py             # figures -> reports/figures/, paper/figures/
```

`src/prepare_survey.py` (raw export -> `data/survey/survey_clean.csv`) is an optional first step and works only for the authors who hold `data/raw/survey_raw_google_forms.csv`; it is not needed to reproduce the results.

Notebook alternative (use **Kernel -> Restart & Run All**):

```bash
jupyter notebook notebooks/01_data_analysis.ipynb
```

### Where the paper's numbers come from

| Paper element | Output file |
|---|---|
| Sample description, 101 / 89 respondents | `results/sample_description.csv` |
| Barriers (Fig. 2c), difficulty statistics | `results/barriers_summary.csv`, `results/inferential_summary.json` |
| Table I (pooled rates, Wilson CIs, medians, mean difference) | `results/inferential_summary.json`, `results/analysis_summary.json` |
| Table II (H1-H3, E1-E6, Holm p-values) | `results/tests_summary.csv` |
| Descriptive statistics, bootstrap CIs for mean rates | `results/statistical_summary.csv` |
| Data-quality checks | `results/data_quality_summary.csv` |
| Fig. 2 | `paper/figures/fig_results.{png,pdf}` |

### Paper

The camera-ready paper is `paper/main.pdf`. To rebuild it from the sources:

```bash
cd paper && latexmk -pdf main.tex
```

The command requires a LaTeX distribution with the `IEEEtran` class (or use Overleaf). The current output files are retained in the repository to support inspection; after re-running the pipeline, compare regenerated files with the committed ones.

## 11. Limitations and Next Steps

The main limitations are:

- Convenience sample (n = 101; 89 applicants), likely affected by self-selection; no generalization.
- Observational design: no causal claims, no confounder adjustment (study stage, track and number of applications are not controlled).
- Self-reported single-item measures; "internship" and "working in IT" overlap.
- Wilson intervals ignore clustering within students; the exploratory tests are unadjusted for multiple comparisons.

Next steps: collect a multi-institution sample with a documented sampling frame and run a pre-registered analysis with count regression adjusted for confounders.

## License

This project is distributed under the MIT License. See the `LICENSE` file for details.

## Citation

Rakhimzhanova, Y., and Utebayeva, A. *IT Student Employability Research*. Student research project.

Repository: https://github.com/RakhimzhanovaYasmina/it-student-employability-research
