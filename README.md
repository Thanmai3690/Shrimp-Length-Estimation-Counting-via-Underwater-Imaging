# ShrimpVision Monitoring Dashboard

**Low-Cost Fixed Underwater Endoscopic Imaging System with an In-Tank Reference Scale**  
*Non-contact length measurement and growth monitoring of Vannamei shrimp*

---

## Overview

**ShrimpVision** is a non-contact aquaculture monitoring system and web dashboard designed to measure the body length of *Litopenaeus vannamei* (whiteleg shrimp) without netting, handling, or stressing the animals. 

Traditional manual sampling stresses the stock and introduces human measurement variance, while existing camera-based approaches often rely on stereo rigs, physical flow channels, or a single global pixel-to-millimeter conversion factor. Because lens distortion and camera angle cause scale to vary across a single underwater frame (varying by up to ~31% across a single object in testing), ShrimpVision pairs a single fixed USB underwater endoscope with an **in-tank reference scale** (colored lines spaced 20 mm apart) and computes **local mm/px scales** at both endpoints of the target object.

---

## Key Features (Built & Tested)

- **Live Endoscope Integration & Image Acquisition:** Connects directly to a USB underwater endoscopic camera (`640 × 480` capture resolution) with live preview, frame capture (with optional JPEG download), and image upload support.
- **Automated & Manual Reference Calibration:**
  - Automatically detects colored reference marks spaced at **20 mm intervals** on the tank background using color saturation and brightness thresholds.
  - Supports **Manual Calibration** fallback, calibration persistence across static frames, and clearing/re-calibrating marks.
  - Reports calibration diagnostics including **piecewise-linear along-strip model**, active mark span, scale range (`mm/px`), **worst leave-one-out error**, and **strip straightness (RMS)**.
- **Local-Scale Length Measurement:**
  - Computes local scale factors ($s_1$ and $s_2$ in $\text{mm/px}$) from the reference marks bracketing the user-selected endpoints ($P_1$ and $P_2$).
  - Calculates true length using $L = d \times \frac{s_1 + s_2}{2}$, where $d$ is the pixel distance between endpoints.
- **Traceable CSV Logging:** Exports measurement records containing timestamps, pixel distance, local scale values, calculated length (`mm`), calibration consistency status, and notes.
- **Shrimp Count & Multi-Module Dashboard UI:** Includes a dedicated Length Measurement workspace alongside dashboard views for Overview, Growth Estimation, Shrimp Detection, Water Quality, Growth History, Camera Monitoring, and Reports & Analytics.

---

## Hardware & Experimental Setup

- **Camera:** DDLC 2 MP HD 5m USB Underwater Endoscope (operating at `640 × 480` actual resolution; optimal focus at **8–10 cm** working distance, yielding a ~`72.12 × 52.40 mm` field of view and an average scale of `9.125 px/mm`).
- **Tank & Reference Scale:** Water-filled glass tank fitted with a fixed reference strip of alternating colored lines spaced precisely **20 mm apart** (up to 11 marks / 200 mm total span).
- **Host Processing Unit:** Standard laptop running the ShrimpVision web application.

---

## Validation Results (Non-Living Test Objects)

Initial underwater bench tests were conducted using standardized non-living objects placed over the 20 mm reference grid:

| Test Object | Pixel Distance ($d$) | Local Scales $P_1 / P_2$ ($\text{mm/px}$) | Measured Length | Calibration Status | 1 px Click Error |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Coin** | `139.2 px` | `0.1905 / 0.1967` | **26.9 mm** | Consistent | ~0.19 mm |
| **Plastic Fork** | `516.8 px` | `0.1974 / 0.2587` | **117.0 mm** | Consistent | ~0.23 mm |

---

## Tech Stack & Project Structure

Built with **React**, **TypeScript**, and **Vite**.

```text
ShrimpVision_Monitoring_Dashboard/
├── index.html
├── package.json
├── vite.config.ts
├── MEASUREMENT_GUIDE.md          # Instructions for reference strip calibration & measurement
├── public/
│   └── favicon.png
└── src/
    ├── main.tsx                  # Application entry point
    ├── App.tsx                   # Main dashboard layout & navigation views
    ├── index.css                 # Styling
    ├── useCamera.ts              # USB webcam / endoscope stream & capture hook
    ├── assets/
    │   └── shrimp-welcome.png
    └── measure/
        ├── MeasurePage.tsx       # Interactive calibration & endpoint measurement UI
        ├── detectMarks.ts        # Color/brightness segmentation for 20 mm tank marks
        ├── calibration.ts        # Piecewise-linear local scale & consistency calculations
        ├── count.ts              # Shrimp counting utilities
        └── storage.ts            # Local persistence & CSV export logic
