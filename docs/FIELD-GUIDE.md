# Field guide: WGEC Asset Metadata Standard (17 required fields)

Every media asset (still, video clip, audio file, composite), both editing copies and masters, carries all 17 required fields. Dates are ISO 8601 and are **read from the clock when the file is written, never typed**. Where a value truly isn't known, write `unknown` and flag it; do not leave a required field blank.

## Required fields

| # | Field | What goes in it | Example (made-up) |
|---|---|---|---|
| 1 | **Title / Scene ID** | The asset or scene title. | `EXAMPLE-SCENE-01 plate A` |
| 2 | **Creator / Author** | Who made the work: `<name> (<persona>)`. The creator is the person who provides the vision, artistic direction and asset creation. A tool or helper is never written here. | `Jane Example (EXAMPLEPERSONA)` |
| 3 | **Credit / Generator** *(renamed from "Credit / Source")* | Exactly one generator head, then the optional tails below, joined by `; `. Head: `Generated via <generator>, account of <name> (<persona>)`, or for an asset with no generator `run by <helper> for <name>, account of <name> (<persona>)`. Editing software is never a generator head. | `Generated via Grok Imagine, account of Jane Example (EXAMPLEPERSONA); edited by the example crew to Jane Example's specifications and directives` |
| 4 | **Date created / Date modified** | Two ISO timestamps. | created `2026-01-01T12:00:00-06:00`, modified `2026-01-02T09:30:00-06:00` |
| 5 | **Editing software** *(renamed from "Software / Tool and version")* | Editing software and its version: DaVinci Resolve, REAPER, local scripts. Generation tools do **not** go here; they go in field 14. | `DaVinci Resolve Studio 21.1.1.10` |
| 6 | **REV number** | The revision of this asset. | `REV3` |
| 7 | **SHA256** | SHA-256 of the file, computed by script. | 64 hex characters |
| 8 | **Rights status** | Plain-language rights status of the asset. | `Original work, all rights reserved, Circle 7 Media` |
| 9 | **Copyright & usage terms** | Copyright line and internal usage notes. | `(c) 2026 Circle 7 Media. Internal editing copy, not for redistribution.` |
| 10 | **Keywords / Description** | Scene ID, prompt summary or a short description. For a composite, credit the overlay here (for example `overlay: run by <helper> for <name>`). | `storm clouds, wide, night` |
| 11 | **Credential / watermark status** *(renamed from "Watermark / credential status")* | SynthID, C2PA, generator watermark plus model, or `none`. Recorded here only; it does not replace the other fields. | `none` |
| 12 | **Published by** | `Circle 7 Media`, stamped with the ISO date of the latest edit (clock-read) each time the asset is written or revised. | `Circle 7 Media, 2026-01-02` |
| 13 | **Project title** | The project the asset belongs to. For this project: `WHERE GOOD AND EVIL COLLIDE`. | `WHERE GOOD AND EVIL COLLIDE` |
| 14 | **Tool chain / generation resource** *(new)* | The real creation path: generator; model and version (or `unknown` + flag); `account of <name> (<persona>)`; prompt ID or share link (or `unknown` + flag); generation timestamp (ISO, clock-read); parent still/clip SHA256 (or `none`). | see `examples/EXAMPLE-asset-metadata.json` |
| 15 | **Lineage / parent assets** *(new)* | One line per parent: parent file path + SHA256. A pure generation with no parent is the single value `none`. | `none` |
| 16 | **AI disclosure** *(new)* | Exactly one of `AI-generated`, `AI-assisted`, `human`, `hybrid`, plus the model name if available (or `unknown` + flag). Sits next to field 11; does not replace it. | `AI-assisted (Grok Imagine)` |
| 17 | **Session / ticket reference** *(new)* | The ticket ID or work-folder reference that produced the asset, so a backup can be tied back to the work log. | `TICKET-0001` |

### Credit tails (field 3), WGEC convention

Tails are optional additions to the generator head, in this order, joined by `; `:

1. `<name>'s primary resource`. Used only when the generator is Grok or Grok Imagine.
2. `edited by the <crew name> to <name>'s specifications and directives`. Used on every record whose metadata the crew writes.

Two generators or two account strings in one value are not allowed.

## Optional fields

Not required on stills or video. Fill them on a released music track when the number exists: ISRC, UPC/EAN, ISWC, writer or publisher IPI number, performing-rights-organization (PRO) work ID, and composer. A public contact email or website is optional and must be a public value only. Location is filled only when there was a real shoot or recording location.

Deliberately excluded: radio CART data, loudness, mic, lyrics, tempo, key, time signature, chapters, cover art and rating.

## Rules that go with the fields

- **Fill during editing.** The creating step writes every required field on the working copy, so a master is complete before it is promoted.
- **Complete before load.** Every required field is complete on an asset before the asset is loaded into DaVinci Resolve.
- **Sidecar.** A JSON or Markdown sidecar carrying all 17 fields travels with the project backup. It is the reconstructable record. Fields 6, 7, 11 and 14 to 17 live in the sidecar and in custom `wgec:` keys in the `.xmp`; only stock XMP/QT keys are mapped into REAPER render metadata, so a render is never the only record.
- **SHA256SUMS + manifest** stay the authoritative record if embedded or sidecar metadata is incomplete.
- **Copies only.** Back up and hash first. Masters are never rewritten outside a promotion.
- **No private contact details** are ever written onto a media file.

## What changed from the earlier 13-field version

- Added required fields **14** (tool chain / generation resource), **15** (lineage), **16** (AI disclosure) and **17** (session / ticket reference).
- Renamed field **3** to "Credit / Generator", field **5** to "Editing software" and field **11** to "Credential / watermark status". The meanings are unchanged.
- Added the sidecar rule and the complete-before-load rule.
