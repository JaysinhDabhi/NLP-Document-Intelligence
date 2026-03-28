# Feature Specification — Document-Type-Aware NLP

**Author:** Jaysinh Dabhi  
**Version:** 1.0  
**Date:** 2024  

---

## F1 — Provider Information Highlight

**Trigger:** Any document containing a signature block or provider field  
**Input:** Full document text  
**Output:** Yellow highlight on valid provider, Red highlight on invalid provider  

**Detection Logic:**
```
1. Scan for credential patterns: MD, DO, NP, PA, RN, PhD, MBBS
2. Detect proximity to date pattern (within 10 words)
3. Check credential against accepted provider list for document type
4. If valid → yellow highlight + NPI lookup
5. If invalid for context → red highlight + warning flag
```

**Validation Rules by Document Type:**
| Document Type | Accepted Credentials |
|---|---|
| Progress Note | MD, DO, NP, PA |
| Discharge Summary | MD, DO |
| Emergency Room Note | MD, DO, NP |
| H&P Note | MD, DO |
| Consult Note | MD, DO |

---

## F2 — Title-Based Encounter Type Detection

**Trigger:** First operation on every document — runs before any other feature  
**Input:** Document title / header (first 200 characters)  
**Output:** Encounter type classification → rule set loaded  

**Document Type Keyword Library:**
```
"Progress Note"        → OUTPATIENT
"Office Visit"         → OUTPATIENT
"Emergency Room"       → ED / OUTPATIENT-EQUIVALENT
"ER Note"              → ED / OUTPATIENT-EQUIVALENT
"Discharge Summary"    → INPATIENT
"H&P" / "H & P"        → INPATIENT or OUTPATIENT (context-dependent)
"History & Physical"   → INPATIENT or OUTPATIENT
"Consult Note"         → SPECIALIST / OUTPATIENT
"Operative Note"       → SURGICAL / INPATIENT
"Pathology Report"     → DIAGNOSTIC
```

**Rule Inheritance:** Encounter type detected on Page 1 is stored and applied to all continuation pages automatically.

---

## F3 — Color Matching for Combination Codes

**Trigger:** When two or more conditions are detected that share a known ICD-10 combination code  
**Input:** Condition terms across the full document  
**Output:** Matching color pair highlights + COMBO badge  

**Color Pair Assignment:**
- Pair 1: Purple (#7b1fa2) + Teal (#00838f)
- Pair 2: Pink (#c2185b) + Green (#388e3c)
- Pair 3: Indigo (#283593) + Amber (#f57f17)
- Additional pairs: Generated dynamically

**Combination Code Examples:**
```
T2DM + CKD Stage 2    →  E11.65
T2DM + CKD Stage 3    →  E11.65
T2DM + Diabetic CKD   →  E11.65
HTN + CKD Stage 1-2   →  I12.9
HTN + Heart Failure   →  I11.0
CAD + Angina          →  I25.110
```

---

## F4 — Disable Acute Condition Codes (Outpatient Context)

**Trigger:** When encounter type = OUTPATIENT or ED  
**Input:** All highlighted condition terms  
**Output:** Red strikethrough + BLOCKED badge on invalid acute codes  

**Blocked Code Categories (Outpatient):**
```
Acute MI (I21.x)               → Inpatient only
Acute Respiratory Failure       → Inpatient only
Acute Kidney Injury (N17.x)    → Inpatient only
Acute CVA / Stroke              → Inpatient only
Sepsis (A41.x)                  → Context-dependent (flag for review)
```

**Implementation Note:** Block is enforced at software level — the code field cannot be populated even if reviewer attempts to manually enter it.

---

## F5 — Prevent Duplicate Combination and Normal Codes

**Trigger:** When a combination code is confirmed active  
**Input:** All subsequent condition terms in the document  
**Output:** Orange strikethrough + BLOCKED badge + reference to active combo code  

**Logic Flow:**
```
1. Combo code E11.65 confirmed (T2DM + CKD Stage 3)
2. Register both component conditions as "covered"
3. If CKD Stage 3 appears again → BLOCKED (reference: E11.65)
4. If T2DM appears again → BLOCKED (reference: E11.65)
5. Other conditions (HTN, HLD) → unaffected, codeable normally
```

---

## F6 — Prevent Incorrect Code Selection from Negated Conditions

**Trigger:** When a negation word is detected within proximity of a condition term  
**Input:** Full document text  
**Output:** Grey dashed highlight on negated condition — not selectable  

**Negation Word List (manually maintained by QA team):**
```
denied          no history of      ruled out
negative for    no evidence of     not consistent with
absent          without            no signs of
no known        never had          not present
no complaints of  not diagnosed    unremarkable for
```

**Proximity Rule:** Negation word within 8 words before the condition term triggers suppression.

**High-Risk Sections:**
- Past Medical History (PMH)
- Review of Systems (ROS)
- Family History (FH) — requires disambiguation (patient vs. family member)

---

## F7 — Document Section Awareness

**Trigger:** When section headers are detected in the document  
**Input:** Section headers + content under each section  
**Output:** Weight badge per section + adjusted highlight styling  

**Section Weight Table:**

| Section | Weight | Coding Authority |
|---|---|---|
| Assessment / Final Diagnosis | HIGH ★ | Primary codeable condition |
| Discharge Diagnoses | HIGH ★ | Primary codeable condition |
| Objective / Physical Exam | MEDIUM | Supporting evidence |
| Plan | MEDIUM | Reference — reviewer decision |
| Subjective / Chief Complaint | LOW | Informational only |
| Past Medical History | LOW | Historical — not current |
| Review of Systems | LOW | Usually negated entirely |
| Family History | LOW | Not patient's own condition |

**Flagging Logic:**
- Condition in HIGH section only → Auto-highlight for coding
- Condition in MEDIUM section only → Flag for reviewer decision
- Condition in LOW section only → Suppress / grey out
- Condition in both HIGH and LOW → HIGH takes priority
