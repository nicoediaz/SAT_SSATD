# 📦 Replication Package

This repository contains the **replication package** for the empirical study reported in **"Reading Between the Code Lines: On the Use of Self-Admitted Technical Debt for Security Analysis"** by *Díaz Ferreyra et al.*

The package includes:

- A curated dataset derived from the MADE-WIC vulnerability corpus.
- Summary statistics used in the quantitative analysis.
- Materials supporting the supplementary LLM-assisted code-level inspection.
- All materials and results from the complementary developer survey.

---

## 📁 Repository Structure

```text
.
├── CODE INSPECTION/
│   ├── PROMPT_EXAMPLE.pdf
│   └── REVIEWED_SAMPLE.xlsx
├── SURVEY/
│   ├── SURVEY-SAT_SSATD-CONSENT_FORM.pdf
│   ├── SURVEY_DATA-SAT_SSATD.xlsx
│   ├── SURVEY_SUMMARY-SAT_SSATD.xlsx
│   └── QUESTIONS/
│       ├── FINAL_CODE_TASKS.pdf
│       ├── PART1.pdf
│       └── PART2.pdf
├── DATASET-SAT_SSATD_CWE-FINAL.csv
├── DATASET_ANALYSIS-SUMMARY.xlsx
└── README.md
```

---

## 📊 Dataset Files

### DATASET-SAT_SSATD_CWE-FINAL.csv

This file contains **361 SATD candidates** extracted from the *Big-Vul* partition of the **MADE-WIC** dataset. Each row represents a function-level instance analyzed in the study.

Of these candidates, **135 were manually validated as SSATD instances**.

### Column Description

| Column name | Description |
|---|---|
| `ssatd.true` | Indicates whether the instance was manually validated as SSATD |
| `flawfinder.vulnerable` | Whether Flawfinder flagged the instance as vulnerable |
| `heuristics.cwe` | CWE identifier assigned by the CWE Heuristics method |
| `code.withcomments` | Source code including comments |
| `code.comments` | Extracted code comments only |
| `ssatd.keywords` | Security-related keywords identified in comments |
| `ssatd.cwe` | CWE identifier manually assigned to validated SSATD instances |
| `flawfinder.cwe` | CWE identifier reported by Flawfinder |
| `semgrep.cwe` | CWE identifier reported by Semgrep |

---

### DATASET_ANALYSIS-SUMMARY.xlsx

This spreadsheet contains the **aggregated metrics and statistics** derived from `DATASET-SAT_SSATD_CWE-FINAL.csv`, including:

- Number of SSATD instances.
- CWE distributions per method.
- Case-level coverage and CWE correspondence.
- Semantic relatedness between SAT- and SSATD-derived CWE identifiers.
- Values reported in tables and figures of the paper.

---

## 🔍 Code-Level Inspection

The `CODE INSPECTION` directory contains supporting materials for the supplementary LLM-assisted inspection of CWE annotations.

The inspection assessed whether the source code provided evidence for the CWE identifiers reported by SSATD mapping, CWE Heuristics, and Flawfinder. Each CWE annotation was assessed individually and classified as:

- **Supported:** The available source code provides plausible evidence consistent with the reported CWE.
- **Unsupported:** The available code evidence does not support the reported CWE.
- **Inconclusive:** The available code or context is insufficient to reach a determination.

These assessments concern the plausibility of the reported weaknesses and do not establish the presence of exploitable vulnerabilities.

### PROMPT_EXAMPLE.pdf

Example of the prompt used for the LLM-assisted code-level inspection, illustrating the assessment instructions and input structure.

### REVIEWED_SAMPLE.xlsx

Spreadsheet containing the **stratified sample of 27 CWE annotations** selected for independent human review.

The sample comprises three annotations per method and verdict category (*supported*, *unsupported*, and *inconclusive*). Two researchers independently reviewed the sampled annotations and discussed disagreements to reach consensus.

The human review confirmed **24 of the 27 LLM-generated verdicts (88.9%)**.

---

## 🧑‍💻 Survey Materials

All survey-related artifacts are located in the `SURVEY` directory.

### SURVEY-SAT_SSATD-CONSENT_FORM.pdf

Consent form shown to participants prior to study participation.

---

### SURVEY_DATA-SAT_SSATD.xlsx

Raw, anonymized survey responses, including:

- Demographic information.
- Likert-scale answers.
- Free-text responses.

---

### SURVEY_SUMMARY-SAT_SSATD.xlsx

Processed survey results and statistical analyses, including:

- Descriptive statistics.
- Aggregated Likert-scale distributions.
- Paired statistical tests reported in the paper.

---

## 📝 Survey Questionnaires

All survey instruments are provided under `SURVEY/QUESTIONS`.

- **FINAL_CODE_TASKS.pdf**  
  Code snippets used in the technical screening task.

- **PART1.pdf**  
  Technical screening questionnaire.

- **PART2.pdf**  
  Main survey questionnaire on SSATD use in SAT-aided security analysis.

---

## 🔁 Reproducibility Notes

- All SATs were executed using **default configurations**, reflecting common developer practice and supporting reproducibility.
- SSATD validation and CWE mapping were performed by security experts and involved cross-review and consensus.
- The LLM-assisted code-level inspection was conducted at the individual CWE annotation level. A stratified sample was independently reviewed by two researchers.
- Survey data is anonymized and shared in accordance with ethical requirements.

---

## 📌 Citation

If you use this replication package, please cite the corresponding paper:

> *Citation to be added upon publication*

---

## 📬 Contact

For questions or clarifications regarding this replication package, please contact the authors of the paper.
