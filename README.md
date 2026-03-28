# 🧠 Document-Type-Aware NLP Intelligence

> **"Detect the document type first — then apply document-specific NLP rules."**

[![Author](https://img.shields.io/badge/Author-Jaysinh%20Dabhi-blue?style=flat-square)](https://github.com/jaysinhd)
[![Role](https://img.shields.io/badge/Role-QA%20Analyst-green?style=flat-square)](https://www.linkedin.com/in/jaysinhd)
[![Industry](https://img.shields.io/badge/Origin-Healthcare%20NLP-red?style=flat-square)](#)
[![License](https://img.shields.io/badge/License-CC%20BY%204.0-orange?style=flat-square)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Concept%20%2B%20Prototype-yellow?style=flat-square)](#)

---

## 👤 Author & Ownership

| Field | Detail |
|---|---|
| **Author** | Jaysinh Dabhi |
| **Profession** | Quality Analyst — Advantmed, Gandhinagar, Gujarat, India |
| **Concept Origin** | Developed from firsthand experience as a Medical Records Reviewer (MRR) combined with frontend development expertise |
| **First Published** | 2024 |
| **Contact** | [LinkedIn](https://www.linkedin.com/in/jaysinhd) · [GitHub](https://github.com/jaysinhd) |

> ⚠️ **Intellectual Property Notice:** The concept, feature design, documentation, and visual demonstrations in this repository are the original work of Jaysinh Dabhi. The core idea — document-type-aware NLP rule application — and its 7-feature implementation framework were conceived, designed, and documented by the author. Unauthorized reproduction for commercial purposes without attribution is prohibited. See [LICENSE](LICENSE) for full terms.

---

## 📌 The Problem This Solves

Current NLP systems in document processing apply **one universal logic** to all document types. This creates a fundamental flaw:

```
❌ Current State:
   Contract PDF ──────┐
   Medical Record ────┤──► Universal NLP Logic ──► Same Rules Applied to All
   Insurance Form ────┘

✅ This Proposal:
   Contract PDF ──────► Detect: Legal Document ──► Apply Legal Rules
   Medical Record ────► Detect: ER Note ──────────► Apply ED Rules
   Insurance Form ────► Detect: Claim Form ────────► Apply Claim Rules
```

The result of the current broken state:
- **False positives** — conditions highlighted that shouldn't be coded
- **False negatives** — valid conditions missed entirely
- **Compliance errors** — wrong codes applied to wrong document contexts
- **Manual rework** — reviewers spend time correcting what the NLP should catch

---

## 🏗️ Architecture Overview

![NLP Architecture Overview](demo/images/overview_architecture.svg)

The system works in **4 steps**:

1. **Document Input** — Record uploaded or loaded into the processing system
2. **Title Detection (F2)** — NLP reads the document title *before* scanning content, identifies document type
3. **Rule Engine** — Correct rule set is loaded based on document type (ER rules, Progress Note rules, etc.)
4. **Smart Output** — All 7 features applied contextually to produce accurate highlights

---

## ✨ 7 Core Features

### F1 — Provider Information Highlight

![F1 Provider Highlight](demo/images/f1_provider_highlight.svg)

**What it does:** NLP automatically detects and highlights provider information — name, credentials, and NPI number — across all pages of a document.

**How it works:**
- Scans for credential patterns (`MD`, `DO`, `NP`, `RN`, `PA`)
- Valid providers (MD/DO) highlighted in **yellow**
- Invalid providers for the context (e.g., RN as rendering provider) flagged in **red**
- NPI number auto-attached from provider registry lookup

**Why it matters:** Reviewers previously spent significant time manually hunting for provider info across multi-page records. This eliminates that step entirely.

**Cross-industry application:**
| Industry | Use Case |
|---|---|
| Legal | Detect attorney vs. paralegal signatures on legal filings |
| Banking | Identify authorised signatory vs. general staff on loan documents |
| Insurance | Flag agent credential validity on policy documents |
| HR | Detect authorised approver on employment contracts |

---

### F2 — Title-Based Encounter Type Detection

![F2 Title Detection](demo/images/f2_title_encounter.svg)

**What it does:** NLP reads the document title *first* — before scanning any clinical content — and loads the correct rule set for that document type.

**How it works:**
- Title is scanned as the first operation on every document
- Matched against a maintained library of document type keywords
- Encounter type is locked for all downstream NLP operations
- Rule inheritance carries to all continuation pages

**Supported document types (healthcare):**
- `Progress Note` → Outpatient rules
- `Emergency Room Note` → ED rules
- `Discharge Summary` → Inpatient rules
- `H&P Note` → History & Physical rules
- `Consult Note` → Specialist consultation rules
- `Operative Note` → Surgical rules

**Why it matters:** The same disease term means something completely different in a "Final Diagnosis" section of a Discharge Summary vs. a "Chief Complaint" section of an ER Note. Without title detection, the NLP has no context.

**Cross-industry application:**
| Industry | Document Types |
|---|---|
| Legal | Contract vs. Brief vs. Deposition vs. Court Order |
| Banking | Loan Application vs. Statement vs. KYC form |
| Insurance | Claim Form vs. Policy Document vs. Adjuster Report |
| Logistics | Bill of Lading vs. Customs Form vs. Delivery Receipt |

---

### F3 — Color Matching for Combination Codes

![F3 Combo Code](demo/images/f3_combo_code_color.svg)

**What it does:** When two conditions combine into a single code, NLP highlights both conditions in **matching color pairs** so the reviewer immediately understands they belong together.

**How it works:**
- NLP detects known combination code pairs from the ICD-10 combination code table
- Condition A gets Color Set 1 (e.g., purple)
- Condition B gets the paired Color Set 1 variant (e.g., teal)
- A "COMBO CODE" badge shows the resulting combined code
- Multiple combination pairs in the same document use distinct color sets

**Example (Healthcare):**
```
Type 2 Diabetes Mellitus  [PURPLE] +  CKD Stage 3  [TEAL]  →  E11.65
Hypertensive Heart Disease [PINK]  +  CKD Stage 3  [GREEN] →  I12.9
```

**Why it matters:** Without visual pairing, reviewers may code both conditions individually *and* as a combination — creating duplicate billing entries and compliance violations.

**Cross-industry application:**
| Industry | Combination Logic |
|---|---|
| Legal | Cross-referenced clauses that must be cited together |
| Insurance | Coverage conditions that trigger a combined payout rule |
| Banking | Co-borrower + guarantor entries that map to a single liability record |

---

### F4 — Disable Acute Condition Codes from Outpatient Records

![F4 Acute Blocked](demo/images/f4_acute_blocked.svg)

**What it does:** When an outpatient document type is detected, the system **blocks all acute inpatient-only codes at the software level** — preventing the reviewer from selecting them entirely.

**How it works:**
- Triggered by document type detection (F2)
- Acute condition terms are still highlighted so the reviewer sees they were detected
- Red strikethrough + "BLOCKED" badge indicates the code is suppressed
- Block persists across all pages of the record

**Blocked code examples (Healthcare):**
```
✗  Acute Respiratory Failure (J96.00)   → Inpatient only
✗  Acute Myocardial Infarction (I21.x)  → Inpatient only
✗  Acute Kidney Injury (N17.x)          → Inpatient only
✓  Community Acquired Pneumonia (J18.9) → Valid in outpatient
```

**Why it matters:** Coding inpatient-only conditions in outpatient records violates CMS billing guidelines and can trigger compliance audits. This is a **software-level prevention** — not just a warning.

**Cross-industry application:**
| Industry | Use Case |
|---|---|
| Insurance | Block claim codes that are invalid for the policy type (auto vs. life) |
| Legal | Suppress jurisdictional codes that don't apply to the filing court |
| HR | Block leave codes that don't apply to employee contract type |
| Banking | Prevent transaction codes invalid for the account category |

---

### F5 — Prevent Duplicate Combination and Normal Codes

![F5 Duplicate Blocked](demo/images/f5_duplicate_blocked.svg)

**What it does:** Once a combination code is captured, the system **blocks individual component codes** from being added separately — preventing double-coding.

**How it works:**
- When a combination code is confirmed (e.g., E11.65), both component conditions are registered as "covered"
- If either component appears again elsewhere in the document, it is blocked with an orange strikethrough
- Block message indicates which combination code already covers the condition
- Applies across all pages of the record

**Example:**
```
Discharge Diagnoses:
1. T2DM + CKD Stage 3  →  E11.65 [COMBO ACTIVE ✓]
2. CKD Stage 3          →  [BLOCKED — already in E11.65]
3. Hypertension         →  I10 [CODEABLE — individual ✓]
```

**Why it matters:** In Risk Adjustment (RAF), duplicate coding of the same condition inflates the patient's risk score, which is a billing compliance violation with serious legal consequences.

**Cross-industry application:**
| Industry | Use Case |
|---|---|
| Insurance | Prevent same claim being filed under two overlapping coverage categories |
| Legal | Prevent the same statute being cited under two conflicting charges |
| Banking | Block duplicate transaction entries under combined account products |

---

### F6 — Prevent Incorrect Code Selection from Negated Conditions

![F6 Negated Condition](demo/images/f6_negated_condition.svg)

**What it does:** NLP detects negation language surrounding a condition and **suppresses the highlight** — preventing a denied or ruled-out condition from being coded as active.

**How it works:**
- A manually maintained negation word list is applied during scanning
- Negation words: `denied`, `no history of`, `ruled out`, `negative for`, `no evidence of`, `not consistent with`, `absent`
- When a negation word is found within a defined proximity of a condition term, the highlight is suppressed (shown as grey with dashed underline instead)
- Reviewer can see the term was detected but cannot select it

**High-risk sections (Healthcare):**
```
Past Medical History  →  Heavy "no history of" language
Review of Systems     →  Almost entirely negated ("no fever", "no cough")
Assessment            →  "Ruled out" diagnoses
Family History        →  Patient's own status negated vs. family member's
```

**Why it matters:** H&P Notes contain hundreds of negated conditions. Without this feature, every "no history of diabetes" gets miscoded as active diabetes — a catastrophic error in Risk Adjustment.

**Cross-industry application:**
| Industry | Negation Context |
|---|---|
| Legal | "Does not constitute" / "not liable for" — exclude from obligation extraction |
| Insurance | "Not covered under" / "excluding" — exclude from coverage mapping |
| Banking | "Not applicable" / "waived" — exclude from fee or rate extraction |
| HR | "Does not qualify for" — exclude from benefit eligibility extraction |

---

### F7 — Document Section Awareness

![F7 Section Awareness](demo/images/f7_section_awareness.svg)

**What it does:** NLP identifies *which section* of a document it is reading and assigns a **coding weight** to each section — so conditions in high-priority sections carry more authority than the same condition mentioned casually in a lower-priority section.

**How it works:**
- Document sections are identified by headers (Subjective, Objective, Assessment, Plan for SOAP notes)
- Each section is assigned a coding weight:

```
Assessment / Final Diagnosis  →  HIGH WEIGHT  ★  (primary coding target)
Objective / Physical Exam     →  MEDIUM WEIGHT    (supporting evidence)
Plan                          →  MEDIUM WEIGHT    (reference)
Subjective / Chief Complaint  →  LOW WEIGHT       (informational only)
Past Medical History          →  LOW WEIGHT       (historical reference)
```

- Conditions in HIGH weight sections are highlighted with a **green left border**
- Conditions in LOW weight sections are shown in muted grey
- If a condition only appears in a LOW weight section, the system flags it for reviewer decision rather than auto-coding

**Why it matters:** The same disease term in "Patient mentions chest tightness" (Subjective) vs. "Assessment: Chest tightness — confirmed CAD" (Assessment) carries entirely different coding authority. Universal NLP cannot distinguish this.

**Cross-industry application:**
| Industry | Section Hierarchy |
|---|---|
| Legal | Verdict / Judgment (HIGH) vs. Background (LOW) vs. Findings (MED) |
| Insurance | Coverage Decision (HIGH) vs. Notes (LOW) vs. Conditions (MED) |
| Banking | Terms & Conditions (HIGH) vs. Promotional Text (LOW) |
| HR | Performance Rating (HIGH) vs. General Comments (LOW) |

---

## 🌐 Cross-Industry Impact

The core principle of this system is **not specific to healthcare**. Any industry that processes multiple types of structured documents with different rules can benefit:

```
Healthcare  →  Progress Notes, ER Notes, Discharge Summaries, H&P Notes
Legal       →  Contracts, Briefs, Court Orders, Depositions, Motions
Banking     →  Loan Applications, KYC Forms, Statements, Agreements
Insurance   →  Claim Forms, Policy Documents, Adjuster Reports
Logistics   →  Bills of Lading, Customs Forms, Manifests, Receipts
HR          →  Employment Contracts, Performance Reviews, Leave Forms
Government  →  Tax Forms, Compliance Reports, Permit Applications
```

The feature logic translates directly:

| Healthcare Feature | Universal Equivalent |
|---|---|
| Provider Highlight | Authorised signatory detection |
| Title-Based Encounter | Document category classification |
| Combo Code Color Match | Multi-field linked entity pairing |
| Acute Code Blocked | Context-invalid term suppression |
| Duplicate Block | Redundant entity deduplication |
| Negation Detection | Exclusion / exception language parsing |
| Section Awareness | Document hierarchy weighting |

---

## 📁 Repository Structure

```
nlp-document-intelligence/
│
├── README.md                          ← This file
├── LICENSE                            ← CC BY 4.0 — Author: Jaysinh Dabhi
│
├── demo/
│   └── images/
│       ├── overview_architecture.svg  ← System architecture diagram
│       ├── f1_provider_highlight.svg
│       ├── f2_title_encounter.svg
│       ├── f3_combo_code_color.svg
│       ├── f4_acute_blocked.svg
│       ├── f5_duplicate_blocked.svg
│       ├── f6_negated_condition.svg
│       └── f7_section_awareness.svg
│
├── docs/
│   ├── FEATURE_SPEC.md               ← Detailed technical specification per feature
│   ├── INDUSTRY_USECASES.md          ← Expanded cross-industry use case documentation
│   └── PROPOSAL.md                   ← Original internal proposal (Advantmed, 2024)
│
├── src/
│   └── prototype/                    ← (Coming soon) React prototype demo
│
└── assets/
    └── color_guide.md                ← NLP highlight color reference guide
```

---

## 🎨 Color Reference Guide

| Color | Feature | Meaning |
|---|---|---|
| 🟡 Yellow | F1 — Provider | Valid provider detected |
| 🔴 Red (solid) | F1 — Provider | Invalid/unaccepted provider credential |
| 🔵 Blue | F2 — Title | Document type / encounter type detected |
| 🟣 Purple | F3 — Combo A | First condition of a combination code pair |
| 🩵 Teal | F3 — Combo B | Second condition of a combination code pair |
| 🔴 Red (strikethrough) | F4 — Acute | Acute code blocked — outpatient context |
| 🟠 Orange (strikethrough) | F5 — Duplicate | Duplicate code blocked — combo already active |
| ⬜ Grey (dashed) | F6 — Negation | Negated/denied condition — not coded |
| 🟢 Green (left border) | F7 — Section High | Assessment/Final Dx — primary coding target |
| ⬛ Muted (left border) | F7 — Section Low | Subjective/History — informational only |

---

## 🗺️ Roadmap

- [x] Concept design and 7-feature framework
- [x] Visual demonstration (14-page medical record mockups)
- [x] Cross-industry use case documentation
- [x] GitHub repository with full documentation
- [ ] React prototype — F2 + F6 + F7 interactive demo
- [ ] White paper publication
- [ ] Patent / IP filing consultation
- [ ] External healthcare company outreach

---

## 📄 License

**Creative Commons Attribution 4.0 International (CC BY 4.0)**

© 2024 Jaysinh Dabhi. You are free to share and adapt this material for any purpose, provided you give appropriate credit to **Jaysinh Dabhi** as the original author, provide a link to this repository, and indicate if changes were made.

> This license covers the concept documentation, feature designs, visual demonstrations, and written specifications in this repository. It does not grant rights to any proprietary systems at Advantmed or any other company.

---

## 🙏 Acknowledgements

This idea was born from working as a Medical Records Reviewer at Advantmed, Gandhinagar — where daily hands-on experience with NLP-assisted coding systems revealed the gap that this proposal aims to solve. The insight that NLP must be *document-type-aware* came from observing real-world failure modes that no textbook describes.

---

*Built with firsthand domain expertise + frontend development skills · Gandhinagar, Gujarat, India · 2024*
