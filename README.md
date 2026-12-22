# BioEpoch — The Living Chronicle of Life Science

BioEpoch is a student-led educational digital atlas documenting the people, ideas and milestones that shaped biological science.

- **Live website:** https://sandeepxphere.github.io/BioEpoch/
- **Android builds:** https://github.com/SandeepXphere/BioEpoch/actions/workflows/build-android.yml
- **Source code:** https://github.com/SandeepXphere/BioEpoch

## Current digital atlas features

- Responsive mobile-first interface with dark and light themes.
- Searchable historical chronology and fourteen-subject map with subject-area filtering.
- Pioneer profiles with contribution summaries and external reference links.
- Biology glossary with searchable definitions.
- Learning lab with short knowledge-check quizzes and explanations.
- Personal library: save/unsave profiles and milestones locally on the device.
- Export saved record IDs as a JSON file.
- Progressive Web App manifest and service-worker caching for core application files.
- Android application wrapper with a custom launcher icon, loading progress, browser-style back navigation and a connection-error retry screen.

## Collection size and editorial scope

The current digital starter dataset contains **26 pioneer profiles, 30 historical milestones and 20 glossary terms**. These records are a curated starter collection, not the complete content of the print publications.

BioEpoch Foundation Era 2.0 (published 29 June 2026) is described in its publication materials as containing 115 pioneers, 120+ breakthroughs, 14 subject timelines and more than 2,300 years of chronology. The full publication database, original book PDFs and page scans have not yet been imported into this repository. The site deliberately distinguishes the available digital starter dataset from those publication totals.

## Publications

- **BioEpoch Foundation Era** (2025): [Publication record](https://www.scribd.com/document/943995784/Bioepoch-Foundation-Era)
- **BioEpoch Foundation Era 2.0** (29 June 2026): [Google Books listing](https://books.google.com/books?id=XlH0EQAAQBAJ)

## Android app

The Android app is a native Android WebView shell that loads the hosted BioEpoch web application. It needs an internet connection for the first visit and for current online content. The web app's service worker can cache its core files after they have loaded successfully, allowing the web interface and bundled starter dataset to reopen offline in supported browsers/WebViews.

A debug APK is automatically built by GitHub Actions when Android project files change:
1. Open [Android build workflow](https://github.com/SandeepXphere/BioEpoch/actions/workflows/build-android.yml).
2. Select the latest successful run.
3. Download the **BioEpoch-debug-apk** artifact ZIP and extract the APK.

The workflow produces a debug APK for testing, not a signed Google Play release.

## Run locally

Requirements: JDK 17, Android SDK platform 35 and Gradle 8.7.

```bash
cd android-app
gradle assembleDebug
```

APK output: `android-app/app/build/outputs/apk/debug/app-debug.apk`.

## Next development milestones

- Import the complete verified pioneer and breakthrough index from the source publications.
- Add individual subject collections and detailed discovery essays with source references.
- Add full-text book reading and offline PDF storage once the original PDF files are available.
- Add a native reading experience, bookmarks, notes, reading progress and accessibility options.
- Prepare a signed release build and Play Store compliance package.

## Contact

- Email: bioepochofficial@gmail.com
- Instagram: [@bioepoch](https://www.instagram.com/bioepoch/)
- Telegram: [@BioEpochOfficials](https://t.me/BioEpochOfficials)
- X: [@Bio_epoch](https://x.com/Bio_epoch)

© 2026 Sandeep Ahuja · BioEpoch. Independent student-led educational project.
