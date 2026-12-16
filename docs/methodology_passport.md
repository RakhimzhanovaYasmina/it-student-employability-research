# Methodology Passport Card

## 1. Project Information

**Research Title:** Perceived Barriers and Early Job-Search Outcomes of IT Students Without Professional Experience: An Exploratory Survey

**Authors:** Yasmina Rakhimzhanova and Anel Utebayeva

**GitHub Repository:** https://github.com/RakhimzhanovaYasmina/it-student-employability-research

## 2. Research Design

**Research approach:** Quantitative, cross-sectional, exploratory survey research.

The study uses an anonymous Google Forms survey completed by 101 IT students. The sample is a non-probability convenience sample. The analysis examines students' perceived barriers to entering the IT labour market and descriptive associations between practical experience, self-rated skills, and early job-search outcomes.

The results are exploratory. The observational design and convenience sampling do not support causal conclusions or broad generalisation to the IT student population.

## 3. Research Questions and Hypotheses

### RQ1

What factors do students perceive as hindering their first IT job, and is lack of professional experience associated with higher perceived difficulty?

**H1 (Alternative):** Students without professional experience report higher job-search difficulty than students with professional experience.

**H0 (Null):** Perceived job-search difficulty is not associated with professional experience.

### RQ2

How are academic projects and internships associated with interview invitations, job offers, and current IT employment?

**H2 (Alternative):** Students with internship experience have a higher interview-invitation rate than students without internship experience.

**H0 (Null):** Internship experience is not associated with the interview-invitation rate.

### RQ3

How are self-rated technical and communication skills associated with early job-search outcomes?

**H3 (Alternative):** Higher self-rated technical skill is positively associated with the interview-invitation rate.

**H0 (Null):** Self-rated technical skill is not associated with the interview-invitation rate.

Communication skills and other outcomes are also explored descriptively; they are not part of the three pre-specified primary hypotheses.

## 4. Variables and Operational Measures

| Research question | Explanatory variables | Outcomes | Notes / potential confounders |
|---|---|---|---|
| RQ1 | Professional experience (yes/no) | Self-reported job-search difficulty (1–5); selected barriers | Study year, IT track, skills, practical experience |
| RQ2 | Internship (yes/no); number of academic projects | Interview invitations, job offers, current IT employment | Applications, study year, IT track, skills; observational comparison only |
| RQ3 | Self-rated technical skills (1–5); communication skills (1–5) | Interview-invitation rate; offer rate in exploratory analyses | Internship, projects, applications, study year, IT track |

The dataset contains 101 respondent records. All respondents consented and were retained. Twelve respondents had submitted no applications; therefore, the rate analyses use the 89 applicants, while perception analyses use all 101 respondents.

## 5. Metrics and Baseline

### Primary outcome metric

**Student-level interview-invitation rate:**

`r_i = interview invitations_i / job applications_i`

This rate is defined only for respondents with at least one application. Respondents with zero applications are not assigned a zero rate because not applying is different from applying without receiving an invitation.

### Additional metrics

- **Student-level offer rate:** job offers divided by applications, for applicants only.
- **Pooled interview-invitation rate:** total interview invitations divided by total applications in a group.
- **Pooled offer rate:** total job offers divided by total applications in a group.
- **Perceived difficulty:** self-reported rating on a five-point scale.
- **Current IT employment:** number and proportion of respondents currently working in IT.
- **Perceived barriers:** number and proportion of respondents selecting each barrier.

### Observed sample and descriptive baseline

- Total respondents: **101**.
- Applicants: **89**; respondents with no applications: **12**.
- Total applications: **1,214**.
- Interview invitations: **385**; pooled interview-invitation rate: **31.7%**.
- Job offers: **136**; pooled offer rate: **11.2%**.
- Respondents currently working in IT: **47**.
- Mean perceived job-search difficulty: **3.94/5**.

The main RQ2 descriptive comparison is between applicants without internship experience (baseline: 40 applicants, 527 applications) and applicants with internship experience (49 applicants, 687 applications). Their pooled interview-invitation rates are 23.7% and 37.9%, respectively. This is an observational comparison and must not be interpreted as evidence that internships caused the difference.

## 6. Statistical Analysis and Reproducibility

The analysis pipeline includes the following scripts:

- `src/prepare_survey.py` — prepares the survey export, including the English analysis schema and respondent inclusion based on consent.
- `src/process_data.py` — validates and processes the survey data and derives analysis variables.
- `src/statistical_analysis.py` — produces descriptive statistics and summary measures.
- `src/inferential_analysis.py` — performs the pre-specified and exploratory inferential analyses.
- `src/visualize.py` — generates figures used in the analysis and paper.
- `src/benchmark.py` — supports the project's benchmark/demo workflow; it is not the main empirical survey-analysis entry point.

The empirical analysis uses:

- Bootstrap resamples: **5,000**.
- Random seed: **42**.
- Significance level: **0.05**.
- Primary hypothesis tests in the Holm correction family: **3**.
- Rank-based methods for ordinal ratings and small-sample comparisons.
- Wilson confidence intervals for pooled proportions, interpreted descriptively because applications are clustered within students.
- Mann-Whitney p-values for rank-based group comparisons (exact permutation p-values for small groups, tie-corrected asymptotic p-values for large groups such as the present ones), effect sizes (including Cliff's delta), and Spearman's rank correlation where appropriate.
- Holm adjustment for the three primary tests; exploratory tests are reported without that adjustment.

Install the dependencies listed in `requirements.txt` with:

`python -m pip install -r requirements.txt`

The repository includes a de-identified survey dataset at `data/survey/survey_clean.csv`, a processed metrics file at `data/processed/metrics_summary.csv`, configuration in `configs/config.yaml`, analysis scripts in `src/`, and generated outputs in the results/report folders. The original Google Forms export is kept out of version control for privacy. The exact analysis commands and configured input/output paths should be followed as documented in the repository README and configuration file.

## 7. Main Findings and Hypothesis Outcomes

The most frequently reported barriers were lack of professional experience (67 of 101 respondents; 66.3%), insufficient technical skills (55 of 101; 54.5%), and lack of a portfolio or projects (35 of 101; 34.7%).

For the internship comparison, the pooled interview-invitation rate was higher among applicants with internship experience (37.9%) than among those without it (23.7%); the mean difference of 26.9 percentage points (bootstrap 95% CI 16.0 to 38.0) was statistically significant after Holm correction (adjusted p < 0.001, Cliff's delta = 0.58). Respondents without professional experience rated the difficulty of finding a first job higher than those with experience (Cliff's delta = 0.32, adjusted p = 0.006). Self-rated technical skills were not significantly associated with the interview-invitation rate (Spearman rho = 0.12, adjusted p = 0.265).

Hypotheses H1 and H2 were therefore supported and H3 was not supported after Holm correction. These are observational associations in a convenience sample and do not demonstrate causal effects.

## 8. Limitations

1. The sample (101 respondents; 89 applicants) was recruited through convenience channels.
2. The sample is not representative of all IT students; results should not be generalised to the wider population.
3. The study is observational and cross-sectional; associations cannot establish causation.
4. Skills and perceived difficulty are self-reported single-item measures and may be affected by self-assessment bias.
5. Internship experience and current IT employment may overlap, complicating interpretation of employment status.
6. Wilson intervals for pooled application-level rates treat applications as independent and do not account for multiple applications from the same student.
7. Twelve respondents had no applications, so their interview and offer rates are undefined and excluded from rate analyses.
8. Three respondents selected more than the requested maximum number of barriers, and one respondent reported not yet searching while also reporting two applications; these inconsistencies were retained and flagged.
9. Potential confounding variables were not jointly adjusted for in the primary analysis.

## 9. Future Research

1. Recruit a larger and more diverse sample across institutions, study years, and IT specialisations.
2. Use longitudinal data to follow applications, interviews, offers, and employment outcomes over time.
3. Collect more objective measures of technical and communication skills alongside self-assessments.
4. Record relevant covariates consistently, including application volume, study year, IT track, project experience, and internship characteristics.
5. With a sufficiently large sample, use models that account for the number of applications and the clustering of applications within students.
6. Pre-register hypotheses, outcome definitions, and a target sample size for a follow-up study.
