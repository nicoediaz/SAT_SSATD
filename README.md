# 📦 Replication Package

This repository contains the **replication package** for the empirical study reported in 
**"Reading Between the Code Lines: On the Use of Self-Admitted Technical Debt for Security Analysis"** by _Díaz Ferreyra et al._

The package includes:

* A curated dataset derived from the MADE-WIC vulnerability corpus.
* Summary statistics used in the quantitative analysis.
* All materials and results from the complementary developer survey.

---

## 📁 Repository Structure

```text
.
├── DATASET-SAT_SSATD_CWE-FINAL.csv
├── DATASET_ANALYSIS-SUMMARY.xlsx
└── SURVEY/
    ├── SURVEY-SAT_SSATD-CONSENT_FORM.pdf
    ├── SURVEY_DATA-SAT_SSATD.xlsx
    ├── SURVEY_SUMMARY-SAT_SSATD.xlsx
    └── QUESTIONS/
        ├── FINAL_CODE_TASKS.pdf
        ├── PART1.pdf
        └── PART2.pdf
```

---

## 📊 Dataset Files

### **DATASET-SAT_SSATD_CWE-FINAL.csv**

This file contains **361 SATD candidates** extracted from the *Big-Vul* partition of the
**MADE-WIC** dataset. Each row represents a function-level instance analyzed in the study.

#### Column Description

| Column name             | Description                                                    |
| ----------------------- | -------------------------------------------------------------- |
| `ssatd.true`            | Indicates whether the instance was manually validated as SSATD |
| `flawfinder.vulnerable` | Whether Flawfinder flagged the instance as vulnerable          |
| `heuristics.cwe`        | CWE identifier assigned by the CWE Heuristics method           |
| `code.withcomments`     | Source code including comments                                 |
| `code.comments`         | Extracted code comments only                                   |
| `ssatd.keywords`        | Security-related keywords identified in comments               |
| `ssatd.cwe`             | CWE identifier manually assigned to validated SSATD instances  |
| `flawfinder.cwe`        | CWE identifier reported by Flawfinder                          |
| `semgrep.cwe`           | CWE identifier reported by Semgrep                             |

---

### **DATASET_ANALYSIS-SUMMARY.xlsx**

This spreadsheet contains the **aggregated metrics and statistics** derived from
`DATASET-SAT_SSATD_CWE-FINAL.csv`, including:

* Number of SSATD instances.
* CWE distributions per method.
* Overlaps and gaps between SAT- and SSATD-derived CWEs.
* Values reported in tables and figures of the paper.

---

## 🧑‍💻 Survey Materials

All survey-related artefacts are located in the `SURVEY` directory.

### **SURVEY-SAT_SSATD-CONSENT_FORM.pdf**

Consent form shown to participants prior to study participation.

---

### **SURVEY_DATA-SAT_SSATD.xlsx**

Raw, anonymized survey responses, including:

* Demographic information.
* Likert-scale answers.
* Free-text responses.

---

### **SURVEY_SUMMARY-SAT_SSATD.xlsx**

Processed survey results and statistical analyses, including:

* Fescriptive statistics,
* Aggregated Likert-scale distributions,
* Paired statistical tests reported in the paper.

---

## 📝 Survey Questionnaires

All survey instruments are provided under `SURVEY/QUESTIONS`.

* **FINAL_CODE_TASKS.pdf**
  Code snippets used in the technical screening task.

* **PART1.pdf**
  Technical screening questionnaire.

* **PART2.pdf**
  Main survey questionnaire on SSATD use in SAT-aided security analysis.

---

## 🔁 Reproducibility Notes

* All SATs were executed using **default configurations**, reflecting common developer practice and ensuring reproducibility.
* SSATD validation and CWE mapping were performed by security experts and validated through cross-review and consensus.
* Survey data is anonymized and shared in accordance with ethical requirements.

---

## 📌 Citation

If you use this replication package, please cite the corresponding paper:

> *Citation to be added upon publication*

---

## 📬 Contact

For questions or clarifications regarding this replication package, please contact
the authors of the paper.

---
