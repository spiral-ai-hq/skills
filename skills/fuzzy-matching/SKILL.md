---
name: fuzzy-matching
description: Matches near-duplicate names and records across or within lists (Acme Inc vs ACME, Inc.; Jon Smith vs John Smith) by normalizing text, removing legal suffixes and punctuation, blocking to cut comparisons, scoring similarity with RapidFuzz in Python or Power Query fuzzy merge in Excel, and routing borderline scores to human review. Use when the user asks to dedupe a customer or vendor list, fuzzy match, fuzzy lookup, reconcile two spreadsheets with messy names, match companies across systems, or find likely duplicates in a CSV or Excel file.
---

# Fuzzy Matching

Find records that refer to the same entity despite spelling, case, punctuation and suffix differences, with scores a person can review.

## When to use

- Reconciling two lists (CRM vs billing, vendor master vs invoices).
- Deduplicating one list.
- Mapping free-text entries to a clean reference list.

## When not to use

- Exact keys exist (tax ID, email, account number): join on those first, fuzzy-match only what is left.
- Matching that decides something about a person (credit, fraud, identity checks) needs a reviewed process and human sign-off; scores here are suggestions, not decisions.

## Before you start

- Get both files and the columns to match on (name, plus address, city, postcode, phone or email if available). More fields mean fewer false matches.
- Ask what a wrong match costs compared to a missed match. That sets the threshold.
- Names, addresses and emails are personal data. Process them locally; do not paste them into online tools or chat services.
- Tools: Python with `pandas` and `rapidfuzz` (`pip install rapidfuzz pandas`), or Excel Power Query fuzzy merge for spreadsheet users.

## Workflow

1. **Normalize into a new column** (keep the original):
   ```python
   import re, unicodedata
   SUFFIXES = r"\b(inc|incorporated|llc|ltd|limited|corp|corporation|co|company|plc|gmbh|sa|ag|bv)\b"

   def norm(s: str) -> str:
       s = unicodedata.normalize("NFKD", str(s)).encode("ascii", "ignore").decode()
       s = s.lower().replace("&", " and ")
       s = re.sub(r"[^\w\s]", " ", s)
       s = re.sub(SUFFIXES, " ", s)
       return re.sub(r"\s+", " ", s).strip()
   ```
   Adjust the suffix list to the countries in the data. For people, also handle "Last, First" order and initials. The ASCII step drops letters in non-Latin scripts; skip it for such data.
2. **Exact match on the normalized key first.** Many "fuzzy" pairs become exact after normalizing.
3. **Block** to avoid comparing every row with every row: only compare records sharing a block key (first letter of the name, postcode, city, or country).
4. **Score candidates with RapidFuzz:**
   ```python
   from rapidfuzz import process, fuzz

   choices = right["name_norm"].tolist()
   def best(q):
       m = process.extractOne(q, choices, scorer=fuzz.token_sort_ratio, score_cutoff=80)
       return (m[0], m[1], m[2]) if m else (None, 0, None)

   left[["match", "score", "idx"]] = left["name_norm"].apply(lambda q: pd.Series(best(q)))
   ```
   Scorers: `fuzz.ratio` (plain edit similarity), `fuzz.token_sort_ratio` (ignores word order), `fuzz.token_set_ratio` (ignores extra words; more false positives), `fuzz.WRatio` (weighted mix). For large lists, `process.cdist` computes a score matrix in bulk and accepts `workers=-1`. Scores run 0 to 100.
5. **Combine fields** when available: for example name score plus exact postcode or city match. Require agreement on a second field for auto-accept.
6. **Set bands, not one threshold:**
   - Auto-accept: high name score and a second field agrees.
   - Review: middle scores, or high score with no second field.
   - Reject: below the lower bound.
   Pick the bands by reviewing a sample of about 100 pairs across the score range and checking where errors appear.
7. **Review queue:** export the middle band with both original values side by side, the score, and a blank decision column. Feed decisions back as a mapping table so they are not reviewed twice.

## Excel option: Power Query fuzzy merge

1. Load both tables into Power Query (Data > From Table/Range).
2. Home > Merge Queries, pick the key columns, tick "Use fuzzy matching to perform the merge".
3. Under fuzzy matching options set the similarity threshold (0 to 1), ignore case, match by combining text parts, the maximum number of matches, and an optional transformation table that maps known variants ("Intl" to "International").
4. Expand the matched columns. Add a similarity score column if your version offers it in the options, and review low-scoring rows.
   The M function behind this is `Table.FuzzyNestedJoin`; check Microsoft's Power Query fuzzy matching docs for the current options.
Normalize names in Power Query first (lowercase, trim, remove punctuation and suffixes with Replace Values) to improve results.

## Checks / Common mistakes

- One record matched to many: check for duplicate matches on the right side and decide one-to-one or many-to-one.
- Short names score high by accident ("AB Ltd" vs "AC Ltd"); require higher scores for short strings.
- `token_set_ratio` calls "Bank" and "Bank of America" a perfect match.
- Normalization that removes meaning ("The Company" becomes empty).
- Measure precision on the reviewed sample and report it with the results.

## Output

The match table (left record, matched right record, score, band, fields that agreed), the review file for the middle band, counts per band, the thresholds used with the sample precision, and the normalization rules applied.
