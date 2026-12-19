# VariantReady

A small, static website and browser-local CSV preflight tool for independent apparel and accessories stores preparing supplier product data.

## Live website

**https://variantready.onrender.com**

The site is deployed as a Render Static Site from this repository:

- Repository: `vladislavroman93-pixel/price-radar`
- Branch: `main`
- Build command: none (plain HTML/CSS/JavaScript)
- Publish directory: repository root (`.`)
- Auto-deploy: enabled for pushes to `main`

Render static sites are free to deploy. They count against the workspace's included monthly outbound-bandwidth and build-pipeline allowances. Check the Render dashboard's usage and billing pages; do not add paid services or custom-domain purchases for this project. See [Render Static Sites](https://render.com/docs/static-sites) and [Render pricing](https://render.com/pricing).

The site was verified live with an HTTP 200 response on 19 December 2026. Privacy and terms pages also returned HTTP 200. This confirms hosting, not customer demand or revenue.

## GitHub Actions

`.github/workflows/pages.yml` runs repository quality checks. GitHub Pages deployment is not used. An earlier Pages deployment attempt was blocked because the connected GitHub integration could not create/enable the Pages site (`Resource not accessible by integration`). Render is the active host.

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
- No backend, enquiry submission, checkout, or payment processing. Privacy and terms pages describe the current static/local-only setup.
- No customer results, testimonials, or validated demand are claimed.
- The pilot price and turnaround are proposals; confirm each job before accepting it.
- VariantReady is independent and is not affiliated with or endorsed by Shopify.
