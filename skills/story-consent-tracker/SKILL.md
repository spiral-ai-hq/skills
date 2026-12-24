---
name: story-consent-tracker
description: Keeps a consent register for beneficiary stories, photos, videos and quotes, checks each planned use (website, appeal, social media, grant report) against what the person agreed and its expiry, flags children and sensitive cases for extra review, suggests dignity-preserving anonymised rewrites, and blocks publication with a re-consent request when consent is missing or expired. Use when the user says "can we use this story", "consent for beneficiary photos", "story release form", "ethical storytelling check", "case study consent" or "media consent register".
---

# Story consent tracker

Use this at a nonprofit before a beneficiary's story, quote, photo or video is published or sent to a funder.

**Say once:** "This helps you apply your consent policy; it is not legal advice. For data protection questions (for example UK GDPR / EU GDPR, or US state privacy laws) ask your data protection lead or a lawyer."

## Inputs to ask for

1. The story (text, quote, image or video description) and where it will appear: website, appeal letter or email, social media, annual report, grant report to a named funder, press, paid advertising.
2. The consent record: the signed or recorded form, what it covers (each medium and use), the date, who collected it, whether the person was told how to withdraw, and any expiry date.
3. The person's age at collection, and for a child, the parent/guardian consent and whether the child also agreed.
4. The organisation's consent policy (retention period, re-consent interval). If none, use a default of re-confirming consent every 2 years and say so.

## Steps

1. **Register each story** with one row per person per asset (a photo with three people is three rows).
2. **Match consent to use.** For each planned use, consent must name that medium and purpose. Consent for "our newsletter" does not cover paid social ads or a funder's own publications. Consent collected for one programme does not cover a different campaign unless it says so. Record: covered / not covered / unclear.
3. **Check validity.**
   - Date and expiry: expired, or older than the policy's re-consent interval → not current.
   - Informed: the person was told where it would appear and how to withdraw; was it explained in a language they understand (interpreter noted)?
   - Freely given: not a condition of receiving services. If the consent was collected by the person's caseworker at the point of service, flag for review.
   - Withdrawal: any withdrawal on file blocks all future use immediately.
4. **Flag sensitive cases for extra review and anonymisation**: children (under 18; and check the age for consent in the relevant law: e.g. 13 for online services in the UK under the UK GDPR's Article 8 rule), health (including mental health and HIV status), immigration status, survivors of abuse, trafficking or violence, criminal records, sexual orientation, religion, people in conflict zones or detention. Health, religion and sexual orientation are special category data under GDPR Article 9 and need explicit consent. For these, default to anonymised use even with consent unless a named senior reviewer approves.
5. **Remove identifying details not covered by consent.** Faces, names, school or uniform logos, street signs, house numbers, car plates, location metadata (strip EXIF GPS: `exiftool -gps:all= photo.jpg`, then confirm with `exiftool -gps:all photo.jpg` showing nothing), small-town names, rare job titles, exact dates.
6. **Rewrite for dignity**, following principles such as the Dóchas Code of Conduct on Images and Messages: the person as an actor with agency, not a helpless recipient; their own words where consented; no "saving" language; no images that show distress for effect; context for the situation (causes, not just suffering). Give the original line and the rewrite side by side.
7. **Decide per story and use:** Cleared / Cleared with changes (list them) / Blocked. Block when consent is missing, expired, withdrawn, does not cover the use, or a sensitive-case review is pending.
8. **Draft a re-consent request** for every blocked story: plain language (reading age about 11, or the person's language), what will be used, where, for how long, that saying no changes nothing about their services, how to withdraw later, and a contact. Do not send it; the user's staff do, through the person's preferred channel.

## Output format

Consent register (keep it in the organisation's own restricted file; use IDs, not names, in shared copies):

| Story ID | Person ID | Asset (quote/photo/video/name) | Collected by | Date | Uses consented | Expiry | Minor? | Sensitive flags | Withdrawn? | Status |
|---|---|---|---|---|---|---|---|---|---|---|

Clearance note per story:

```
Story S-042 — "Back to work after the flood"     Planned uses: website, spring appeal letter, Funder X report
Consent: form dated 2025-03-10, covers website + print appeals; not funder reports. Expires 2027-03-10.
Flags: health (mental health mention) → anonymise.
Decision: website ✅ cleared with changes · appeal letter ✅ cleared with changes · Funder X report ⛔ blocked (not covered)
Changes: remove surname and town; crop photo to exclude house number; strip GPS metadata; rewrite line 3 (below).
  Original: "Maria was helpless until we stepped in."
  Rewrite:  "Maria used the grant to restart her tailoring business within three months."
Re-consent request: drafted for Funder X report use (attached).
Reviewer sign-off needed: yes (sensitive flag).
```

Re-consent request template (adapt the language and channel):

```
Hello <first name>,
Last year you shared your story with us for <original use>. We would like to use <the quote / photo / video>
in <new use: where, for whom, from when until when>.
You can say yes, no, or yes without your name or face. Saying no will not change any support you get from us.
You can change your mind at any time by contacting <name, phone, e-mail>.
Please reply by <date>. If we do not hear from you, we will not use it.
```

## Rules

- When in doubt, block and ask; publishing cannot be undone.
- Never mark consent as given because staff say "they were happy to share" without a record.
- Never put real names or identifiable photos into public drafts or shared tools beyond what consent covers.
