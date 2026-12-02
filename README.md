# Manifest Reader — Distinct Locations per Trip

A simple browser-based tool to upload a freight manifest (CSV) and extract the **distinct locations per trip**.

## Features
- Upload any CSV with trip stops
- Auto-detects trip ID and location columns
- Normalizes locations (city+state or full location string)
- Shows distinct count and full list per trip
- Includes sample data

## How to Use
1. Open the live page (GitHub Pages)
2. Click **Load Sample** to try it, or upload your own CSV
3. Click **Process Manifest**

### Expected CSV Columns
- `trip_id` (or TripID, Trip, etc.)
- Location info: `location`, `city` + `state`, `address`, or `stop`

## Live Demo
Once GitHub Pages is enabled, the app will be available at:
https://SilentDev3.github.io/manifest-reader-distinct-locations/

## Enable GitHub Pages
1. Go to the repository **Settings** → **Pages**
2. Under **Build and deployment**, set Source to **Deploy from a branch**
3. Select **main** branch and **/(root)** folder
4. Save — the site will be live in 1–2 minutes
