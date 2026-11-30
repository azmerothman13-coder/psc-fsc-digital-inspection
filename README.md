# PSC & FSC Digital Inspection System (Ver. 2.1)

A single-file, fully offline web app for Port State Control (PSC) and Flag State Control (FSC) inspections, built on the Ver. 2.1 checklist (Sabah Region).

## Files

| File | Purpose |
|---|---|
| `PSC_FSC_Digital_Inspection_v2.1.html` | **The app.** Fully offline: the Tailwind CSS is compiled into the file, and it makes no network requests. Copy this one file to a laptop or tablet and open it in Chrome, Edge or Safari. |
| `source/psc-fsc-v2.1-cdn.html` | Development copy that loads the Tailwind Play CDN, so new Tailwind classes work while you edit. It needs internet. |

## Features

- Vessel profile with smart filtering of items (GT ≥ 400, or GT ≥ 400 / POB ≥ 15) and contextual notes
- 15 sections (A–O) with 81 checklist items, each marked Satisfactory, Deficient or N/A
- Deficiency action codes 10, 15, 16, 17 and 30 (detainable); detention-capable items default to 30
- Standard wording chips, a remarks field and up to 4 compressed photos per deficiency
- On-screen signature pads for the inspector and the Master
- A Form A/B style report that prints to A4 or saves as PDF
- CSV export and JSON backup/restore
- A glossary of 48 maritime terms

## Data and privacy

- All data stays **in the browser on that device** (`localStorage`). Nothing is uploaded anywhere.
- Clearing browser data or using private/incognito mode erases saved inspections. **Export a JSON backup** after each inspection.
- Data does not sync between devices. To move an inspection, export JSON on one device and import it on the other.

## Editing workflow

1. Make changes in `source/psc-fsc-v2.1-cdn.html`.
2. If you only changed text, data or JavaScript, or used Tailwind classes that already exist in the app, copy the changes into the offline file.
3. If you added **new** Tailwind classes, regenerate the compiled CSS block (`<style id="tailwind-compiled">`) in the offline file, or those classes won't be styled.

Keep this repository **private**. It is an internal inspection tool.
