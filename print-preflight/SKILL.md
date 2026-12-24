---
name: print-preflight
description: Checks a print file before it goes to a commercial printer. Verifies page size, trim, bleed and safe area, color mode (CMYK, spot colors, rich black, total ink), image resolution, font embedding, overprint and transparency, and PDF/X compliance, using command-line tools such as pdfinfo, pdffonts, pdfimages and Ghostscript plus the printer's spec sheet. Use when a user asks to preflight a PDF, check bleed, convert to CMYK, check DPI, embed fonts, export PDF/X-1a or PDF/X-4, or prepare a business card, flyer, poster, packaging or book file for print.
---

# Print Preflight

Finds problems in a print-ready file before the printer does, and explains how to fix each one in the design tool.

## When to use

- A PDF or design export is about to be sent to a printer.
- The printer rejected a file or a proof looks wrong.
- Setting up export settings for print.

## When not to use

- Screen-only output (web, slides).
- Final color sign-off for brand-critical work: that needs a hard proof from the printer on the actual stock.

## Before you start

- Get the printer's spec sheet: trim size, bleed (often 3 mm or 0.125 in, but use theirs), safe margin, required PDF standard (PDF/X-1a, PDF/X-4), color profile (for example a FOGRA or GRACoL profile), total ink limit, minimum resolution, and spot color rules.
- Get the PDF and, if possible, the source file (InDesign, Illustrator, Affinity, Figma export).
- Check tools are installed: `pdfinfo`, `pdffonts`, `pdfimages` (poppler-utils) and `gs` (Ghostscript). Professional preflight (Acrobat Pro Preflight, callas pdfToolbox, Enfocus PitStop) is more thorough; recommend it for final checks.

## Workflow

1. **Page geometry.**

   ```bash
   pdfinfo -box -f 1 -l 999 file.pdf
   ```

   Check MediaBox, TrimBox and BleedBox per page. TrimBox must equal the finished size. BleedBox should extend past TrimBox by the bleed on every side. Page count must match the job (booklets usually need a multiple of 4).

2. **Bleed and safe area.** Render a page and inspect edges:

   ```bash
   gs -q -dNOPAUSE -dBATCH -sDEVICE=png16m -r150 -dUseBleedBox -dFirstPage=1 -dLastPage=1 -sOutputFile=p1.png file.pdf
   ```

   Backgrounds and images that touch the edge must run into the bleed. Text and logos must sit inside the safe margin.

3. **Fonts.**

   ```bash
   pdffonts file.pdf
   ```

   Every font should show `emb yes`. Missing embedding means re-export with fonts embedded or outline the text in the source.

4. **Images and resolution.**

   ```bash
   pdfimages -list file.pdf
   ```

   The `x-ppi` and `y-ppi` columns give effective resolution at placed size. Common targets are around 300 ppi for photos and higher for line art; use the printer's minimum. The `color` column shows `rgb`, `cmyk`, `gray` or `icc`; RGB images are a flag if the printer needs CMYK (PDF/X-1a forbids RGB).

5. **Color.**
   - Check spot colors are intended and named exactly as the printer expects; unintended spots (for example from a logo file) add plates. Ghostscript's `inkcov` device shows CMYK coverage per page: `gs -q -o - -sDEVICE=inkcov file.pdf`.
   - Large black areas: ask the printer for their rich black recipe. Small black text should be 100 K only, so it does not misregister.
   - Total ink: dark areas above the printer's limit can smear or fail to dry.

6. **Overprint and transparency.** White objects set to overprint disappear in print. PDF/X-1a requires flattened transparency; PDF/X-4 allows live transparency. Check overprint preview in Acrobat or the design tool.

7. **PDF/X compliance.** `pdfinfo` shows the PDF version and metadata, but validating PDF/X needs a proper preflight tool. Re-export from the source with the printer's PDF/X preset and output intent profile if not compliant.

8. **Small details:** hairlines thinner than the printer's minimum, text too small for the process, crop marks placed outside the bleed (or omitted if the printer adds their own), and the right number of pages and orientation.

## Checks / Common mistakes

- Bleed added in the PDF export but the artwork not extended into it: the bleed area is blank.
- RGB to CMYK conversion shifts bright colors; show the user a soft proof and warn about it.
- Upscaled low-resolution images pass a ppi check but still look soft. Look at them at 100 percent.
- Do not rely on the free tools for PDF/X certification; say the file still needs the printer's own preflight or a professional tool.
- Do not upload client files to online preflight services without the user's consent.

## Output

- A preflight report: each check, pass or fail, the page and object affected, and the fix in the source tool.
- A list of what still needs the printer's confirmation (profile, rich black, ink limit, proof).
