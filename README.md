# BioEpoch — The Living Chronicle of Life Science

A student-led educational project documenting the people, ideas and turning points that shaped biology.

**Live website:** https://sandeepxphere.github.io/BioEpoch/  
**Android app build:** [GitHub Actions](https://github.com/SandeepXphere/BioEpoch/actions/workflows/build-android.yml)  
**Source repository:** https://github.com/SandeepXphere/BioEpoch

## About the project

BioEpoch began as a chronological learning resource for biological discoveries and scientific pioneers. It is developed by Sandeep Ahuja, a Biomedical Science undergraduate at the University of Delhi.

### Publications
- **BioEpoch Foundation Era** (2025): [Publication record](https://www.scribd.com/document/943995784/Bioepoch-Foundation-Era)
- **BioEpoch Foundation Era 2.0** (29 June 2026): [Google Books listing](https://books.google.com/books?id=XlH0EQAAQBAJ)

Edition 2.0 is described as featuring 115 pioneers, 120+ breakthroughs, 14 subject timelines and more than 2,300 years of chronology.

## Website features
- Responsive editorial-style layout for desktop and mobile
- Searchable sample chronology with subject filters
- Fourteen subject-area overview
- Publication, project story, roadmap and contact links
- Web app manifest and service-worker caching for the site shell after first successful visit

The timeline on the website is explicitly labelled as a curated sample, not the complete publication index.

## Android
The Android project is a native Android WebView wrapper for the hosted BioEpoch website. It requires an internet connection to load the current website. A debug APK is built automatically by GitHub Actions when Android project files change.

To get the APK:
1. Open [Android build workflow](https://github.com/SandeepXphere/BioEpoch/actions/workflows/build-android.yml).
2. Open the latest successful run.
3. Download the **BioEpoch-debug-apk** artifact.

This is a debug build for testing, not a signed Play Store release.

## Build locally
Requirements: JDK 17, Android SDK platform 35 and Gradle 8.7.

```bash
cd android-app
gradle assembleDebug
```

APK output: `android-app/app/build/outputs/apk/debug/app-debug.apk`.

## Project status and limitations
- The public site and Android wrapper are deployed from this repository.
- The Android wrapper currently displays the live website; it is not a fully offline book-reader app.
- Full book PDFs, authentic book-page scans and a complete 115-pioneer / 120+ breakthrough searchable database have not been included in this repository because source files were not available. The website does not pretend that its sample timeline is the complete archive.

## Contact
- Email: bioepochofficial@gmail.com
- Instagram: [@bioepoch](https://www.instagram.com/bioepoch/)
- Telegram: [@BioEpochOfficials](https://t.me/BioEpochOfficials)
- X: [@Bio_epoch](https://x.com/Bio_epoch)

© 2026 Sandeep Ahuja · BioEpoch. Educational project.