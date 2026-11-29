# Shopify Wholesale CSV Templates & Line Sheet Schema Reference

Clean, zero-error **Shopify** and **WooCommerce** product CSV starter templates designed for apparel, footwear, jewelry, and multi-brand wholesale boutiques onboarding seasonal supplier PDF line sheets.

- **Free Wholesale Margin Calculator & Shopify SKU Matrix CSV Generator:** [usesheetforge.com/tools/wholesale-margin-calculator](https://usesheetforge.com/tools/wholesale-margin-calculator)
- **20 Vertical & Platform Line-Sheet Templates (Shopify, WooCommerce, Faire, BigCommerce):** [usesheetforge.com/templates](https://usesheetforge.com/templates)
- **Free Online Shopify CSV Validator (100% in-browser, no login):** [usesheetforge.com/tools/shopify-csv-validator](https://usesheetforge.com/tools/shopify-csv-validator)
- **Automated PDF Line Sheet to Shopify / WooCommerce CSV Converter (3 pages free):** [usesheetforge.com](https://usesheetforge.com)
- **Wholesale Catalog Conversion Guides:** [usesheetforge.com/guides](https://usesheetforge.com/guides)

---

## Included Templates

| File | Use Case | Variant Structure |
| :--- | :--- | :--- |
| [`templates/shopify-apparel-size-run.csv`](./templates/shopify-apparel-size-run.csv) | Fashion & apparel seasonal drops | `Option1: Color` × `Option2: Size (XS–XL)` |
| [`templates/shopify-footwear-half-sizes.csv`](./templates/shopify-footwear-half-sizes.csv) | Sneaker & shoe wholesale line sheets | `Option1: Colorway` × `Option2: US/EU Half Sizes` |
| [`templates/shopify-jewelry-metal-length.csv`](./templates/shopify-jewelry-metal-length.csv) | Jewelry & accessories catalogs | `Option1: Finish` × `Option2: Length / Size` |

## Common Shopify CSV Import Pitfalls (Checklist)

1. **Blank `Handle` on child variant rows:** Every variant row must repeat the parent `Handle` slug (`lowercase-with-hyphens`), while `Title` and `Body (HTML)` only appear on the first row.
2. **Currency symbols in `Variant Price`:** Never include `$`, `€`, or commas (`$92.99` fails; use `92.99`).
3. **Broken `Image Src` URLs:** Local paths (`C:\photos\...`) and standard Google Drive/Dropbox preview links fail Shopify's image fetcher. Every `Image Src` must be a public `https://` URL returning raw JPEG/PNG/WebP bytes.
4. **Duplicate `Variant SKU` codes:** Verify uniqueness before uploading using the free client-side [Shopify CSV Validator](https://usesheetforge.com/tools/shopify-csv-validator).

## Need to Convert an 80-Page Supplier PDF Automatically?

Try [SheetForge](https://usesheetforge.com/workbench) (3 real pages free, no login required) to expand multi-column color/size matrices and crop HD product photos to 30-day HTTPS `Image Src` CDN links automatically.

## License

MIT License — free to copy, modify, and use in any Shopify or WooCommerce store.
