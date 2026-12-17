# Supplementary Material: Education AI Hub User Evaluation Dataset

This repository provides the supplementary survey dataset for the paper *A Formative Evaluation of a Course-Grounded AI Platform for Higher Education* by the [Hydroinformatics Lab (HI Lab) at Tulane University](https://hydroinformatics.tulane.edu/). The paper presents the system architecture and formative user evaluation of Education AI Hub, a Canvas-integrated, Learning Tools Interoperability (LTI) 1.3-federated web platform unifying 16 student study, practice, virtual STEM lab, and retention modules with 15 instructor authoring, grading, governance, and epistemic analytics modules. This repository holds the de-identified participant survey responses and verbatim survey questions used to compute the empirical results in the paper. It does not contain the Education AI Hub platform source code.

## Contents

| File | What it holds |
|---|---|
| `education_ai_hub_survey_deidentified.csv` | De-identified Qualtrics survey responses for the `N = 27` retained participants (`P01` to `P27`) analyzed in the paper. Row 1 lists column identifiers, Row 2 contains the full verbatim Qualtrics question text, and Rows 3 to 29 contain participant responses. |

## Study overview and screening

Participants were recruited on Prolific and completed the evaluation instrument in Qualtrics after watching two silent, captioned 1080p walkthrough videos demonstrating the Student workspace (3 min 45 s across 16 features) and the Instructor workspace (2 min 19 s across 15 features; combined runtime 364 s).

- **Prolific prescreening filters:** `Current Country of Residence` set to `United States`, combined with `Current Job Role` matching at least one college or university teaching category: `University Lecturer / Professor`, `Lecturer / Professor - College (University)`, or `Adjunct Faculty / Lecturer - College (University)`. Study sessions required a desktop, laptop, or tablet device (excluding mobile phones).
- **Screening and retention:** Out of 31 completed submissions, 4 submissions were excluded during pre-specified screening: 1 respondent failed the four-option video comprehension check (`AttentionCheck`) after 332 s with near-uniform ratings, 2 respondents reported watching only a single walkthrough video (`VideoCheck`, finishing in 321 s and 377 s), and 1 respondent finished in 209 s (below the 364 s combined video runtime) with a missing SUS item. Screening retained `N = 27` valid participants (87.1% retention; median duration 13.2 min, range 9.9 to 24.4 min). A sensitivity check retaining all 30 comprehension-check passers yields virtually identical construct means.

## Mapping to the paper

| In the paper | Columns in `education_ai_hub_survey_deidentified.csv` |
|---|---|
| Section 4.1 and Figure 5 (cohort demographics and baseline tool usage) | `Duration (in seconds)`, `VideoCheck`, `AttentionCheck`, `Q1_Field`, `Q1_Field_9_TEXT`, `Q2_Role`, `Q2_Role_6_TEXT`, `Q3_Frequency` |
| Sections 4.2 to 4.5 and Table 5 (construct and item statistics, Cronbach's alpha) | `Q4_SUS_1` to `Q4_SUS_10`, `Q5_TAM_1` to `Q5_TAM_4`, `Q6_AI_1` to `Q6_AI_5`, `Q7_Viz_1` to `Q7_Viz_4`, `Q8_DesignAcc_1`, `Q8_DesignAcc_2` |
| Figure 6 (item-level agreement rates across Blocks 3 to 6) | `Q5_TAM_1` to `Q5_TAM_4`, `Q6_AI_1` to `Q6_AI_5`, `Q7_Viz_1` to `Q7_Viz_4`, `Q8_DesignAcc_1`, `Q8_DesignAcc_2` |
| Section 4.5 and Figure 7 (ranked adoption barriers) | `Q9_Barriers` |
| Section 4.6 and Table 6 (inductive thematic coding of open-ended feedback) | `Q10_MostValuable`, `Q11_ConfusingOrConcerning`, `Q12_Improvements` |
| Appendix A and Table A1 (verbatim survey prompts and options) | Row 2 of `education_ai_hub_survey_deidentified.csv` |

## Column guide: `education_ai_hub_survey_deidentified.csv`

Row 2 of the CSV contains the exact prompt shown to participants in Qualtrics for every column.

| Column(s) | Meaning |
|---|---|
| `Participant_ID` | Sequential anonymized identifier (`P01` to `P27`) matching quote labels in Table 6 |
| `Duration (in seconds)` | Total Qualtrics survey completion time in seconds |
| `VideoCheck` | Single-choice confirmation of watching both walkthrough videos |
| `AttentionCheck` | Four-option video feature comprehension check |
| `Q1_Field`, `Q1_Field_9_TEXT` | Primary field(s) of expertise or study (multi-select) and optional `Other` text |
| `Q2_Role`, `Q2_Role_6_TEXT` | Current academic role (single choice) and optional `Other` text |
| `Q3_Frequency` | Baseline frequency of using digital learning platforms or AI-assisted tools |
| `Q4_SUS_1` to `Q4_SUS_10` | Block 2: 10-item Adapted System Usability Scale (5-point Likert; odd items positive, even items reverse-scored) |
| `Q5_TAM_1` to `Q5_TAM_4` | Block 3: 4-item Technology Acceptance Model block covering productivity, LMS fit, future use, and peer recommendation (5-point Likert) |
| `Q6_AI_1` to `Q6_AI_5` | Block 4: 5-item AI-Enabled Features block covering value beyond LMS, output clarity, course grounding/trust, Socratic scaffolding, and instructor oversight (5-point Likert) |
| `Q7_Viz_1` to `Q7_Viz_4` | Block 5: 4-item Visualizations, Virtual Labs, and Analytics block covering interactive labs/visualizations, epistemic analytics, label clarity, and dashboard information density (5-point Likert) |
| `Q8_DesignAcc_1`, `Q8_DesignAcc_2` | Block 6: 2 standalone Interface Design and Accessibility items covering visual layout/navigation and built-in Accessibility Preferences (5-point Likert) |
| `Q9_Barriers` | Block 6: multi-select perceived real-world course adoption barriers checklist (participants who selected `Other` elaborated in `Q10` to `Q12`) |
| `Q10_MostValuable` | Block 7: open-ended feedback on most valuable student-side or instructor-side features |
| `Q11_ConfusingOrConcerning` | Block 7: open-ended feedback on confusing, unnecessary, or concerning features, visualizations, or AI outputs |
| `Q12_Improvements` | Block 7: open-ended feedback on the single highest-priority improvement or additional feature |

### Scoring notes

- **Likert scale encoding:** All 5-point Likert items are stored as Qualtrics choice labels (`Strongly Disagree (1)`, `Somewhat Disagree (2)`, `Neither Agree nor Disagree (3)`, `Somewhat Agree (4)`, and `Strongly Agree (5)`) and mapped numerically from `1` to `5`. Agreement rates combine `Somewhat Agree (4)` and `Strongly Agree (5)`; disagreement rates combine `Somewhat Disagree (2)` and `Strongly Disagree (1)`.
- **Adapted SUS (0 to 100 scale):** Computed as `2.5 * [sum(odd items - 1) + sum(5 - even items)]` across the `n = 26` participants who completed all 10 items (`P22` omitted `Q4_SUS_6`).
- **Missing responses:** Blank cells in `Q1_Field_9_TEXT` and `Q2_Role_6_TEXT` indicate participants who did not select `Other` (no retained respondent selected `Other` on `Q2_Role`). Blank cells in scored or open-ended columns indicate skipped optional items (`Q4_SUS_6` for `P22`, `Q6_AI_2` for `P20`, and open-ended `Q12_Improvements` for `P13`). Item-level means and percentages use all available responses for that item (`n = 26` for `Q4_SUS_6` and `Q6_AI_2`; `n = 27` for all other quantitative items), while multi-item composite means and Cronbach's alpha use complete cases for each scale (`n = 26` for Blocks 2 and 4; `n = 27` for Blocks 3 and 5). Block 6 items are conceptually distinct and are reported individually without a block composite or alpha.

## Not included

- The 4 excluded submissions that failed pre-specified screening (comprehension check, single-video viewing, or sub-runtime completion below 364 s) are not included in `education_ai_hub_survey_deidentified.csv`.
- Platform source code, private course databases, and walkthrough video files are not included in this repository.

## Ethics and privacy

This evaluation was reviewed and granted an exempt determination by the Tulane University Social-Behavioral Institutional Review Board (Protocol #2026-1368). The survey collected no names, Prolific IDs, or other direct personal identifiers, and identifying Qualtrics metadata (IP addresses, geolocation coordinates, timestamps, and response/session IDs) were removed prior to sharing.

## Citation

If you use this dataset, please cite the paper: *A Formative Evaluation of a Course-Grounded AI Platform for Higher Education* (manuscript under review), Hydroinformatics Lab (HI Lab), Tulane University.
