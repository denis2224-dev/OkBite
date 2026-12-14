# OkBite 1.0 — Release Notes

**Week 8 classroom release draft**

**Platform** Web app (PWA)

OkBite 1.0 is the proposed first stable release for shoppers in Moldova. Scan a barcode to look up a packaged product, check the available label information, and reopen saved products when your connection drops.

## Release scope and requirement IDs

| Feature | Requirement IDs | What shoppers can do |
| --- | --- | --- |
| Find products | `FR-02`, `FR-03` | Scan a barcode with a supported camera or enter the barcode manually. |
| Check product information | `FR-08`, `FR-09`, `FR-11`, `FR-12` | See recorded allergens and traces, read the nutrition score and its explanation when available, and check ingredient explanations and label sources. |
| Add a missing product | `FR-05`, `FR-06`, `FR-07` | Photograph the label, review and correct the extracted information, and submit the product as an unverified entry. |
| Compare products | `FR-13` | Compare available nutrient values for two saved products in the same category with compatible units. |
| Reopen saved results | `FR-14`, `FR-15` | Open cached results from History without a connection. Supported searches can be queued and retried when the device reconnects. |

## Known limitations

- Product coverage varies. If a barcode is missing, shoppers can use the add-product flow. Check the packaging for current ingredients and allergen information.
- Camera access depends on the device and browser. Manual barcode entry is available when live scanning is unavailable.
- The 20-product catalog improvement (`OKB-CR-001`, linked to `FR-02`) is planned for a pilot iteration. Its target of 17 correct first scans out of 20 on each phone is still awaiting verification.

## Release record

The release tag and link are pending. Once the team selects the 1.0 build, record its commit, check the release scope on that build, and attach these notes to the release.
