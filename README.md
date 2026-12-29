# BioEpoch — The Living Chronicle of Life Science

BioEpoch is a student-led educational digital atlas documenting the people, ideas and milestones that shaped biological science.

- **Live website:** https://sandeepxphere.github.io/BioEpoch/
- **Android builds:** https://github.com/SandeepXphere/BioEpoch/actions/workflows/build-android.yml
- **Source code:** https://github.com/SandeepXphere/BioEpoch

## Current digital atlas features

The integrated Observatory Atlas update adds a refined navy-and-gold archival design, system-font offline typography, three display themes, a dataset-driven analytics dashboard, publication desk with reading progress, and a local research workspace with notes, citation formatting and JSON backup/restore.

- Responsive mobile-first interface with dark and light themes.
- Searchable chronology with field filters and detail views.
- Complete 115-entry Hall of Pioneers index transcribed from Foundation Era 2.0, with the publication's field and attributed-breakthrough counts.
- 118 individually itemized Compendium milestone records, with descriptions and associated pioneers.
- Fourteen subject collections aligned with the fourteen chapters in the print Compendium.
- BioEpoch Matrix dashboard reproducing the book's discipline-wise pioneer and breakthrough totals.
- Dedicated books, discovery-chain and project-about sections.
- Dataset-driven analytics dashboard with explicit 118-vs-120 editorial note.
- Research workspace with local notes, citation builder and portable JSON backup/restore.
- Publication desk with edition links and locally saved reading progress.
- Observatory dark, light and archival vellum themes.
- System-font typography without external font CDN dependency.
- Searchable biology glossary and short knowledge-check quiz with explanations.
- Personal library: save/unsave profiles and milestones locally on the device.
- Export saved record IDs as a JSON file.
- Progressive Web App manifest and service-worker caching for core application files.
- Android WebView wrapper with a custom launcher icon, loading progress, back navigation and a connection-error retry screen.

## Collection size and editorial note

The digital index currently contains **115 pioneer records, 118 individually itemized milestone records, 14 subject collections and 20 glossary terms**.

The printed BioEpoch Matrix reports **120 breakthroughs** across its fourteen fields. The extracted detailed Compendium lists currently itemize 118 entries. The app displays the printed Matrix totals separately and flags the two-record discrepancy rather than inventing missing discoveries. This reconciliation should be checked against the original page layout before claiming a 120-entry digital chronology.

The 115 pioneer records and the 118 milestone summaries are transcribed or carefully paraphrased from the author's Foundation Era 2.0 source edition. Selected pioneer records also include expanded contribution notes and external reference links. More extensive biographies, academic backgrounds, geographic origins and individually researched impact assessments remain future editorial work.

## Publications

- **BioEpoch Foundation Era** (2025): [Publication record](https://www.scribd.com/document/943995784/Bioepoch-Foundation-Era)
- **BioEpoch Foundation Era 2.0** (29 June 2026): [Google Books listing](https://books.google.com/books?id=XlH0EQAAQBAJ)

## Android app

The Android app is a native Android WebView shell that loads the hosted BioEpoch web application. It requires an internet connection for the first visit and current online content. After the application files have loaded successfully, the service worker can cache the core interface and bundled dataset for offline reopening in supported browsers and WebViews.

A debug APK is built by GitHub Actions when Android project files change:
1. Open [Android build workflow](https://github.com/SandeepXphere/BioEpoch/actions/workflows/build-android.yml).
2. Select the latest successful run.
3. Download the **BioEpoch-debug-apk** artifact ZIP and extract the APK.

The workflow produces a debug APK for testing, not a signed Google Play release.

## Next development milestones

- Reconcile the two missing itemized Compendium records against the source PDF.
- Add researched biographies, academic backgrounds and source bibliographies for all 115 pioneers.
- Add detailed breakthrough explainers, discovery-chain links and carefully reviewed impact classifications.
- Add verified geographic origins and discovery locations before building the global map.
- Add a full book reader and offline PDF storage after the author approves public hosting of the PDF.
- Prepare a signed release build and Play Store compliance package.

## Contact

- Email: bioepochofficial@gmail.com
- Instagram: [@bioepoch](https://www.instagram.com/bioepoch/)
- Telegram: [@BioEpochOfficials](https://t.me/BioEpochOfficials)
- X: [@Bio_epoch](https://x.com/Bio_epoch)

© 2026 Sandeep Ahuja · BioEpoch. Independent student-led educational project.


## Research desk and navigation update (29 December 2026)

- Added a curated **Research desk** linking BioEpoch's public destinations and selected institutional references from NHGRI, NCBI Bookshelf, OpenStax, Wellcome, NCERT and Cold Spring Harbor Laboratory.
- Added a vector adaptation of the **Golden Compass** emblem shown on the Foundation Era 2.0 cover as the shared site favicon and header mark; it is also referenced by the installable web-app manifest.
- Improved section navigation for narrow phones, tablets and desktop: the section drawer is available at every width, has clear open/close state, and uses a responsive grid on small screens.
- Added responsive resource cards and updated the offline cache version.
- External reference pages are curated links, not copied into the app. They may require an internet connection and should be consulted for source-level verification.


## Professional usability and reliability pass
- Refined section navigation into an accessible drawer across desktop, tablet and mobile.
- Added direct section hash navigation and browser history support.
- Corrected chronology sorting using parsed historical year values, including BCE.
- Kept workspace tools visible on narrow screens and improved focus-visible and reduced-motion behaviour.
- Reworked offline caching to use network-first navigation and cache-first static assets, avoiding HTML being returned as a missing CSS or JavaScript asset.
- Refined distinct dark, light and vellum themes.
