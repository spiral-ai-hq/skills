---
name: inpatient-drg-coding
description: Reviews an inpatient stay for MS-DRG assignment - selects the principal diagnosis by the UHDDS definition and ICD-10-CM Official Guidelines, lists reportable secondary diagnoses with CC/MCC status and POA indicators, checks CC exclusions, assigns the DRG with a grouper when available, and lists documentation gaps as physician query candidates. Use when a coder or CDI specialist says "what DRG is this", "check CC/MCC capture", "principal diagnosis", "code this inpatient chart", or shares a discharge summary for coding review.
---

# Inpatient MS-DRG coding review

Use for a second look at inpatient (Medicare MS-DRG) coding. Output is a coding worksheet for a credentialed coder (CCS, RHIA, RHIT) to confirm; it is not a final code set or billing advice, and say so. Never invent a code, a CC/MCC designation or a DRG weight.

## Inputs (ask for anything missing)

- Discharge summary, history and physical, progress notes, operative/procedure notes, consults, and key results (labs, imaging, pathology). Work on de-identified text where possible.
- Codes already assigned, if any, with POA indicators.
- Discharge date (determines the fiscal year: MS-DRG versions change on 1 October each year) and discharge disposition (some DRGs are post-acute transfer DRGs).
- Admission source: inpatient order date, and any observation stay before it.

## Code sources (required)

Every code must be checked against an authoritative source for the discharge fiscal year: a code lookup tool or connector the user has, an encoder (3M, Optum, or similar), or the CMS ICD-10-CM and ICD-10-PCS code files and the MS-DRG Definitions Manual for that version (cms.gov). If none is available, do not assign codes from memory: list the conditions and procedures in words and say coding is pending a lookup.

## Steps

1. **Principal diagnosis.** Apply the UHDDS definition: "that condition established after study to be chiefly responsible for occasioning the admission of the patient to the hospital for care", and ICD-10-CM Official Guidelines Section II (e.g. two or more conditions equally meeting the definition, symptom codes only when no related definitive diagnosis, uncertain diagnoses coded as if established for inpatients under Section II.H when documented as "probable", "suspected", "likely" at discharge). State the guideline relied on.
2. **Secondary diagnoses.** Report only conditions that meet Section III's criteria: clinical evaluation, therapeutic treatment, diagnostic procedures, extended length of stay, or increased nursing care/monitoring. Drop resolved history-only conditions (use history Z codes only where guidelines permit). Abnormal findings are not coded unless the provider documents their clinical significance.
3. **Procedures.** Identify every significant ICD-10-PCS procedure from operative notes (root operation, body part, approach, device, qualifier). Principal procedure: the one performed for definitive treatment, most related to the principal diagnosis (UHDDS).
4. **Look up each code** in the source above and record the full code and description.
5. **CC/MCC status.** For each secondary code, mark CC, MCC or neither from the MS-DRG Definitions Manual (Appendix C, CC/MCC list for the version). Check the CC exclusion list: a CC/MCC is excluded when it is closely related to the principal diagnosis (PDX exclusion). Note each exclusion found.
6. **POA indicators** (Y, N, U, W, 1) for every diagnosis per the Official Guidelines Appendix I; flag possible Hospital-Acquired Conditions where POA = N.
7. **DRG assignment.** Use a grouper the user has (encoder, CMS MS-DRG grouper software for the version). Report the MDC, the DRG number and title, and whether it was verified by a grouper. Without a grouper, name only the probable DRG family (e.g. "with MCC / with CC / without CC/MCC" tier) and mark it UNVERIFIED. Do not quote relative weights or payment.
8. **Query candidates.** Where clinical indicators suggest a more specific or additional diagnosis that is not documented (e.g. sodium 124 treated with fluid restriction but no "hyponatremia"; lactate and hypotension without a stated sepsis diagnosis; type of heart failure not specified), list it as a query candidate with the indicators. Never add it as a code. Route to the `cdi-physician-query` workflow for a compliant query.
9. **Sequencing and edits.** Check for Excludes1 conflicts, code-also and use-additional-code notes, combination codes, and manifestation codes not sequenced first.

## Output

```
Not a final code set; for review by a credentialed coder. Fiscal year / MS-DRG version: <vXX>
Code source used: <tool or CMS files, version>

Principal diagnosis: <code> <description> - rationale: <guideline section>
Secondary diagnoses:
| Code | Description | POA | CC/MCC | Excluded by PDX? | Meets Sec. III criterion (which) | Note source |
Procedures:
| ICD-10-PCS | Description | Date | Principal? |
DRG: MDC <n>, DRG <nnn> <title> - VERIFIED by <grouper> / UNVERIFIED (probable tier only)

Query candidates (not coded):
| Possible condition | Clinical indicators (value, date, source) | Effect on severity tier if confirmed |

Edits and concerns: <Excludes1, sequencing, missing documentation>
```

## Common pitfalls

- Coding from the H&P alone: the discharge summary and later notes may rule a diagnosis out or confirm it.
- Coding a condition only from a lab value or imaging finding without provider documentation of its significance.
- Treating "history of" as current, or missing that a chronic condition was treated (e.g. home medications continued).
- Missing a CC exclusion and counting a CC that the principal diagnosis cancels.
- Using last fiscal year's grouper or CC/MCC list for a discharge after 1 October.
- Sequencing a symptom as principal when a related definitive diagnosis was established.
- Querying a condition the physician already documented elsewhere in the record; read all notes first.
