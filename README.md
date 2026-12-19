# VariantReady

Static website for the VariantReady supplier spreadsheet preparation pilot.

## Deploy on Cloudflare Pages

- Connect this GitHub repository to Cloudflare Pages.
- Framework preset: None.
- Build command: leave blank.
- Build output directory: `/` (repository root).

The site is static and requires no build step. The CSV preflight checker runs locally in the visitor's browser; files are not uploaded to a server. It is a basic CSV check, not a guarantee of Shopify import success.

## Current limitations

- CSV only; XLSX is not supported.
- No backend, enquiry submission, checkout, or payment processing.
- The pilot price is a proposal; the site does not accept payments.
- Do not send customer personal data, payment data, passwords, or confidential columns.

VariantReady is not affiliated with Shopify.
