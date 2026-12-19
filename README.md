# VariantReady

A small, static website and browser-local CSV preflight tool for independent apparel and accessories stores preparing supplier product data.

## Live-site deployment

### GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Ensure Actions are enabled for the repository.
4. Pushes to `main` trigger `.github/workflows/pages.yml`. The deployment URL appears in the workflow run and the Pages settings once successful.

The workflow is committed. Its first deployment attempt failed because this repository does not yet have a GitHub Pages site enabled (`configure-pages` returned `Get Pages site failed / Not Found`). A second attempt enabled the workflow's automatic enablement option, but GitHub returned **Resource not accessible by integration** while trying to create the Pages site. The connected GitHub integration lacks the permission required to enable Pages. No successful deployment has been verified. This is an external account-permission boundary, not a site-code failure. Do not treat the site as live until the workflow's deploy job succeeds.

### Cloudflare Pages
- Connect this GitHub repository.
- Framework preset: **None**.
- Build command: leave blank.
- Build output directory: `/` (repository root).

## Local CSV checker

- Accepts CSV only, up to 10 MB.
- Processes the file in the visitor's browser; no upload endpoint is configured.
- Checks basic structure, blank titles/SKUs, repeated SKUs, numeric prices, image URL shape, row widths, duplicate/blank headers, common quote-formatting problems, and comma/semicolon/tab delimiters. It does not force Shopify-specific header names onto generic supplier files.
- Exports a JSON issue report. Price decimals must use a dot (for example `12.50`); comma-decimal formats such as `12,50` are flagged as ambiguous and are not auto-converted.
- Does not verify Shopify store settings, public accessibility of image URLs, product taxonomy, inventory settings, or guarantee a successful Shopify import.

## Service scope and limitations

The proposed manual pilot is **$29 USD for up to 100 product rows**, subject to confirming scope after a sample review. This is a proposed price, not a completed sale. The website does not accept enquiries or payments yet.

A manual job should return:
1. A cleaned/prepared copy of the agreed file.
2. An issue/exception report.
3. A change log.
4. Unresolved questions requiring the client's decision.

Never invent missing SKUs, prices, sizes, colours, stock, or image URLs. Preserve the source file. Do not request customer personal data, payment data, passwords, or confidential columns.

## Current limitations

- CSV only; XLSX is not supported by the browser checker.
- No backend, enquiry submission, checkout, or payment processing. Privacy and terms pages are included, and accurately describe the current static/local-only setup.
- No customer results, testimonials, or validated demand are claimed.
- The pilot price and turnaround are proposals; confirm each job before accepting it.
- VariantReady is independent and is not affiliated with or endorsed by Shopify.
