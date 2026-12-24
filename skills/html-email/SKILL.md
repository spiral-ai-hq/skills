---
name: html-email
description: Builds HTML emails that render well in Outlook for Windows, Gmail, Apple Mail, Yahoo and mobile clients, using table-based layouts, inline CSS, Outlook conditional comments and VML buttons, responsive media queries, dark mode handling, accessible markup and preheader text, plus inlining and testing workflows with MJML, juice or premailer and preview tools. Use when a user asks to code an email template, newsletter or transactional email, fix an email that breaks in Outlook or Gmail, convert a design to email HTML, or set up email testing.
---

# HTML Email

Writes email HTML that survives the major clients, and tests it before sending.

## When to use

- New email templates: newsletters, receipts, onboarding, password reset.
- Fixing rendering bugs in specific clients.

## When not to use

- Sending setup and deliverability (SPF, DKIM, DMARC, providers): a separate task.
- Web pages: modern CSS layout does not carry over to email.

## Before you start

- Which clients matter (ask for the audience's client stats from the email platform if available).
- The sending platform and its template language (merge tags, conditionals), and whether it inlines CSS automatically.
- Design source, brand fonts and colors, and dark mode expectations.
- Check support for any CSS property on caniemail.com instead of guessing.

## Workflow

1. **Skeleton.**
   ```html
   <!DOCTYPE html>
   <html lang="en" xmlns:v="urn:schemas-microsoft-com:vml" xmlns:o="urn:schemas-microsoft-com:office:office">
   <head>
     <meta charset="utf-8">
     <meta name="viewport" content="width=device-width, initial-scale=1">
     <meta name="color-scheme" content="light dark">
     <meta name="supported-color-schemes" content="light dark">
     <title>Subject here</title>
     <!--[if mso]><style>table,td{font-family:Arial,sans-serif;}</style><![endif]-->
   </head>
   <body style="margin:0;padding:0;">
     <div style="display:none;max-height:0;overflow:hidden;">Preheader text</div>
     <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0">
       <tr><td align="center">
         <table role="presentation" width="600" style="width:100%;max-width:600px;" cellpadding="0" cellspacing="0" border="0">
           <tr><td style="padding:24px;font-family:Arial,sans-serif;font-size:16px;line-height:24px;color:#111111;">
             Content
           </td></tr>
         </table>
       </td></tr>
     </table>
   </body>
   </html>
   ```
2. **Layout with tables** (`role="presentation"`), fixed widths via both the `width` attribute and inline style. Avoid flexbox, grid, positioning and floats for structure.
3. **Inline CSS.** Write a `<style>` block for media queries and dark mode, and inline the rest with the platform, juice or premailer. Some Gmail contexts drop `<style>` blocks, so the inlined version must look acceptable on its own.
4. **Mobile.** Use a `@media (max-width: 600px)` block to stack columns (classes set to `display:block; width:100% !important`). Or use MJML (`npx mjml input.mjml -o output.html`), which outputs tested responsive tables.
5. **Buttons.** Use a padded table cell with a link (bulletproof button). For rounded buttons in Outlook for Windows, add a VML `v:roundrect` inside `<!--[if mso]>` comments.
6. **Images.** Absolute HTTPS URLs, `width` attribute set, `style="display:block;border:0;"`, meaningful `alt` text. Do not put key text only in images; many clients block images by default.
7. **Dark mode.** Use the color-scheme meta tags and `@media (prefers-color-scheme: dark)` where supported. Some clients invert colors themselves; avoid transparent PNG logos that vanish on dark backgrounds, or add a light outline.
8. **Accessibility.** `lang` attribute, real text, readable font sizes (16px body), sufficient contrast, descriptive link text, logical reading order in the table structure.
9. **Size.** Gmail clips messages over about 102 KB of HTML; minify and remove unused CSS.
10. **Plain-text part.** Provide one; many platforms generate it, but check it reads well.

## Testing

- Send real tests to Gmail (web and app), Apple Mail, Outlook (Windows desktop, new Outlook, and web) and a mobile client.
- Use a preview service such as Litmus or Email on Acid for broad coverage if the user has access.
- Check with images off, in dark mode, and at narrow widths.
- Click every link; check merge tags with real and empty values.

## Checks / Common mistakes

- Outlook for Windows desktop uses Word's rendering engine: no background images without VML, limited padding on some elements, ignores `max-width`. Wrap fixed-width tables in `<!--[if mso]>` tables when needed.
- Margins on block elements are unreliable; use padding on table cells.
- Web fonts work only in some clients; always give a fallback stack.
- Long URLs and unbroken strings can break mobile layouts.
- Use test addresses, not real customer lists, while testing.

## Output

The final HTML (inlined), the source (MJML or un-inlined HTML) if used, a client test checklist with results, and notes on known compromises per client.
