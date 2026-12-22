# BioEpoch

**A chronological atlas of biological discoveries, pioneers and the evolution of life sciences.**

This repository hosts the BioEpoch project website and Android application build configuration.

## Project editions
- **BioEpoch Foundation Era** — first edition, 2025.
- **BioEpoch Foundation Era 2.0** — second edition, published 29 June 2026; 115 pioneers, 120+ breakthroughs, 14 subject timelines and 2,300+ years of chronology.

## Website
The site is deployed with GitHub Pages from the root of the `main` branch:
https://sandeepxphere.github.io/BioEpoch/

## Android
The Android project is in `android-app/`. GitHub Actions builds a debug APK and uploads it as a workflow artifact. A debug APK is for direct testing; Play Store distribution requires a separately signed release build.

## Creator
Sandeep Ahuja — Biomedical Science undergraduate, University of Delhi.

## Current repository note
The initial repository setup contains the public project landing page and deployment workflow. The original book PDFs, interior-page image gallery and full offline Android bundle are maintained in the prepared project package and must be transferred as binary assets before the repository can be considered the complete offline release.