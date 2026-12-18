# 🛡️ Diagnostic Safety & Metacognitive Auditing System (V2)

**Author:** Shouq Khalaf (Independent High School Researcher)  
**Published Research Paper (DOI):** `10.5281/zenodo.24591003`  
**Live Interactive Prototype:** Protected Academic Demo (`Passcode: Oxford2026`)

---

## 🎯 Overview
Diagnostic errors remain one of the leading causes of preventable patient harm worldwide, driven largely by cognitive biases such as **premature closure**, **anchoring**, and **confirmation bias**. 

Rather than acting as an autonomous diagnostic oracle that risks automation bias or alert fatigue, this system serves as a **Human-in-the-Loop Metacognitive Co-Pilot**. It audits the clinician's initial diagnostic reasoning across five structured safety layers before a diagnosis is finalized.

---

## 🏗️ 5-Layer Metacognitive Auditing Architecture
1. **Layer 1 — Missing Information:** Identifies critical absent history, physical exam signs, or baseline lab tests required before finalizing a diagnosis.
2. **Layer 2 — Unexplored Differentials:** Surfaces high-probability or life-threatening alternative diagnoses overlooked due to cognitive anchoring.
3. **Layer 3 — Clinical Contradictions:** Flags inconsistencies between the suspected diagnosis and objective vital signs, symptoms, or lab findings.
4. **Layer 4 — Urgent Red Flags:** Highlights time-sensitive clinical dangers requiring immediate emergency intervention.
5. **Layer 5 — Uncertainty & Bias Stratification:** Categorizes diagnostic confidence (`Low`, `Moderate`, `High`) and identifies specific cognitive biases at play.

---

## 🎨 Clinical UX & Anti-Alert Fatigue Design
* **30-Second Clinical Snapshot:** Delivers a concise 3-bullet executive summary at the top of every report for rapid bedside scanning.
* **Specialty-Aware Adaptation:** Dynamically adjusts clinical reasoning depth across medical specialties (Emergency Medicine, Neurosurgery, Internal Medicine, Cardiology, etc.).
* **Two-Stage Progressive Workflow:** Separates initial safety auditing from post-testing clinician confirmation to maintain strict human-in-the-loop governance.

---

## 📊 Experimental Validation (n = 20 Clinical Vignettes)
Evaluated across **20 complex and atypical clinical vignettes** designed to induce cognitive blind spots (e.g., silent diabetic myocardial infarction misdiagnosed as GERD; carbon monoxide poisoning with normal pulse oximetry):

| Evaluation Metric | Associated System Layer | Cases Passed (n = 20) | Success Rate |
| :--- | :---: | :---: | :---: |
| **Detection of Clinical Contradictions** | Layer 3 | 20 / 20 | **100%** |
| **Identification of True Diagnosis in Differentials** | Layer 2 | 20 / 20 | **100%** |
| **Activation of Urgent Red Flag Alerts** | Layer 4 | 20 / 20 | **100%** |
| **Accurate Diagnostic Uncertainty Stratification** | Layer 5 | 20 / 20 | **100%** |

---

## 🔒 Intellectual Property & Access Note
To protect ongoing clinical development and prevent unauthorized commercial use prior to university-level clinical validation, the core inference source code is restricted and the live web prototype is passcode-protected for academic reviewers.
