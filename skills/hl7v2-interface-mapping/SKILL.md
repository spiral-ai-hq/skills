---
name: hl7v2-interface-mapping
description: Maps and tests an HL7 version 2 interface feed (ADT, ORU, ORM/OML, SIU) between a source and target system - parses sample messages segment by segment, builds a field mapping spec with code-table translations, flags common breakages (Z-segments, repeats, escape sequences, MSH-9, encoding characters) and generates a test message set including merges, cancels and corrected results. Use when an interface analyst says "map this HL7 feed", "HL7 v2 interface spec", "ADT interface", "ORU results feed", "parse this HL7 message", or "write test messages for Mirth/Rhapsody/Cloverleaf".
---

# HL7 v2 interface mapping

Use when designing, documenting or testing an HL7 v2.x interface. Reference: the HL7 Version 2 standard for the version in MSH-12 (2.3, 2.3.1, 2.4, 2.5.1, 2.8 ...), plus the source and target vendors' interface specifications, which override the base standard where they differ. Sample messages often contain PHI: ask for de-identified or test-patient messages, and never paste real patient data into your output.

## Inputs (ask for anything missing)

- Message types and trigger events (e.g. ADT^A01/A02/A03/A04/A08/A11/A13/A40, ORU^R01, ORM^O01 or OML^O21, SIU^S12).
- Source and target systems, their HL7 version, and their interface specs if available.
- 5-20 sample messages per event from the source (test patients).
- Transport (MLLP over TCP, file drop, HTTPS) and acknowledgement mode (original vs enhanced; MSH-15/16).
- Local code tables in use (patient class, location, order codes, result codes; LOINC or local).

## Steps

1. **Check the envelope** of each sample:
   - Segment terminator is a carriage return (`\r`, 0x0D), not `\n` alone.
   - MSH-1 field separator (`|`) and MSH-2 encoding characters (`^~\&`, plus `#` in v2.7+ truncation).
   - MSH-9 has message type, trigger event and message structure (e.g. `ADT^A01^ADT_A01`); a missing trigger event or wrong structure is a common reject cause.
   - MSH-10 control ID is unique; MSH-11 processing ID (P/T/D); MSH-12 version.
   - For MLLP: each message framed as `0x0B` + message + `0x1C 0x0D`.
2. **Parse segment by segment.** With Python, the `hl7` package (`pip install hl7`; `hl7.parse(msg)` with `\r` separators) or `hl7apy` (`pip install hl7apy`) for version-aware validation; on the JVM, HAPI HL7v2. Without a library, split on `\r`, then `|`, then `~` (repetitions), `^` (components) and `&` (subcomponents). List each populated field as: segment-field.component (e.g. PID-3.1), data type (CX, XPN, XAD, CWE/CE, TS/DTM, NM, ST), and sample value (masked).
3. **Key fields to map** (minimum):
   - PID-3 patient identifier list (repeating CX: ID, assigning authority PID-3.4, identifier type PID-3.5 such as MR), PID-5 name, PID-7 birth date, PID-8 sex, PID-11 address, PID-18 account number.
   - PV1-2 patient class, PV1-3 assigned location (point of care^room^bed^facility), PV1-7 attending, PV1-19 visit number, PV1-44/45 admit/discharge date-time.
   - ORC-1 order control (NW, CA, XO, SC), ORC-2/3 placer/filler order numbers.
   - OBR-4 universal service ID, OBR-7 observation date-time, OBR-25 result status.
   - OBX-2 value type, OBX-3 observation identifier (LOINC where used), OBX-5 value, OBX-6 units (UCUM preferred), OBX-7 reference range, OBX-8 abnormal flags, OBX-11 result status (P preliminary, F final, C corrected, X cannot obtain).
   - MRG-1 prior patient identifier (merges).
4. **Build the mapping table** (see Output). For each target field: source field or constant, transformation (date format, case, padding, concatenation), required/optional in the target spec, and code-table translation rows (source value -> target value, with a default or reject rule for unmapped codes).
5. **Flag breakages** found in the samples or likely from the specs:
   - Repeating fields where the target takes only one (which repetition wins; e.g. PID-3 with several assigning authorities).
   - Z-segments (custom, e.g. ZPD): document their fields; most targets ignore or reject them.
   - Escape sequences in text (`\F\`, `\S\`, `\T\`, `\R\`, `\E\`, `\.br\` formatting): decode or pass through consistently.
   - Date-time precision and time zones (TS/DTM with or without `+hhmm` offset).
   - Empty vs null: an empty field means "no change" in many updates; `""` (two double quotes) means "delete the value" in HL7 v2.
   - Local code tables not mapped; LOINC vs local test codes; units missing in OBX-6.
   - Large embedded documents (OBX-2 = ED, base64) exceeding target size limits.
   - Version mismatch between source and target (e.g. 2.3 to 2.5.1 structure differences).
6. **Generate test messages** per trigger event using fictitious test patients: the happy path, plus edge cases: A08 update with empty and `""` fields; A11 cancel admit; A13 cancel discharge; A40 merge patient identifier list (with MRG; A34 in older versions); A02 transfer to an unmapped location; ORU with multiple OBX including a corrected result (OBX-11 = C) after a final; ORU with an unmapped code; very long names and special characters needing escapes; a message with a Z-segment. For each, state the expected target outcome and the expected ACK (MSA-1 AA, AE or AR).
7. **Engine checklist** (Mirth Connect, Rhapsody, Cloverleaf, InterSystems or other): inbound connection and ACK handling, filtering rules, code-table lookups, error queue and alerting, message retention and PHI logging rules, replay procedure. Write engine-specific code only if the user asks.

## Output

```
Interface: <source> -> <target>   Events: <list>   HL7 version: source <x>, target <y>   Transport: <MLLP/...>

Mapping spec:
| Target field | Target name | Req/Opt | Source field | Transformation | Code table | Unmapped rule |

Code tables:
| Table | Source value | Target value | Notes |

Breakage findings:
| # | Issue | Example (segment-field, masked) | Impact | Fix |

Test messages: one block per case, labelled with case ID, purpose, expected result and expected ACK.
Engine checklist: <items with Owner and Status>
```
