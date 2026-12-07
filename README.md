# wgec-asset-metadata-standard

The metadata standard I use for every asset in my **WHERE GOOD AND EVIL COLLIDE** (WGEC) project: 17 required fields that record who made an asset, with what, from what, and under what rights, so any file can be traced back to its source.

**Built with my Grok Bot crew, which I designed and direct.** The standard started from a Grok draft, and I extended it to fit how my Grok Bot crew and I actually work.

## What it is

A field list plus blank templates. It covers stills, video, audio and composites, for both editing copies and masters. It is meant to answer, for any file: who directed it, which generator and model produced it, which account, which parent files it came from, whether it is AI-generated or AI-assisted, and which work session produced it.

## What's in the repo

| File | What it is |
|---|---|
| `docs/FIELD-GUIDE.md` | Every field explained, the credit-line convention, the optional music fields, and the rules (sidecar, complete-before-load). |
| `template/wgec-asset-metadata-template.json` | Blank sidecar record, all 17 fields. |
| `template/wgec-asset-metadata-template.csv` | Blank one-row-per-asset sheet. Field 4 is split into two date columns, so there are 18 columns for 17 fields. |
| `examples/EXAMPLE-asset-metadata.json` | A filled **EXAMPLE** record with made-up values, to show the shape. |
| `examples/EXAMPLE-asset-metadata.csv` | The same **EXAMPLE** in CSV. |

## The 17 required fields

1. Title / Scene ID
2. Creator / Author
3. Credit / Generator
4. Date created / Date modified
5. Editing software
6. REV number
7. SHA256
8. Rights status
9. Copyright & usage terms
10. Keywords / Description
11. Credential / watermark status
12. Published by
13. Project title
14. Tool chain / generation resource
15. Lineage / parent assets
16. AI disclosure
17. Session / ticket reference

## How to use it

1. Copy the JSON template (one per asset, saved next to the file as its sidecar) or the CSV template (one row per asset).
2. Fill in all 17 fields while you edit, before the asset is loaded into DaVinci Resolve. Dates come from the clock, hashes come from a script, and nothing is typed from memory.
3. If a value is genuinely unknown, write `unknown` and flag it. Don't leave a required field empty.
4. Keep the sidecar with the project backup. It is the reconstructable record if the embedded metadata is incomplete.

The field guide has the exact wording rules for fields 3, 14, 15 and 16.

## Version history

- **REV2, 13 required fields.** Started from a Grok draft of 11 fields. I added Published by (12) and Project title (13).
- **REV2 extended to 17 fields, 2026-12-05.** I adopted four new required fields: Tool chain / generation resource (14), Lineage / parent assets (15), AI disclosure (16) and Session / ticket reference (17). I also renamed three fields without changing their meaning: field 3 is now "Credit / Generator", field 5 is "Editing software" and field 11 is "Credential / watermark status".

## Status

- The 13-field version has been in use on my project since 2026-11-30.
- The 17-field version is **adopted but new**. The automated checker I use to enforce fields 14 to 17 is still being updated, so for now those four fields are checked by hand. Treat the 17-field templates as **untested in production**.
- The example records contain made-up values only. No real asset records are published here.

## Credit

Designed by James Ray Mitchell (FATHERTIME), with my Grok Bot crew.

---

© 2026 Circle 7 Media. All rights reserved. This standard may not be reused without permission.
