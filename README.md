# Spark Homes Repair Estimator

Mobile-first Progressive Web App for property repair walkthrough estimates.

## How to run
Open `index.html` in a browser, or host this folder with any static hosting service.

## Core features included
- Multiple saved projects
- Room add/remove support
- 100+ repair items from the provided pricing CSV
- Collapsible repair groups
- No Action Needed group review
- Quantity and per-project unit cost override
- Running total and progress tracking
- Photo capture/upload
- LocalStorage persistence
- ZIP export with Excel cost breakdown and photos
- PWA manifest and service worker
- Creative addition: Deal Analyzer with maximum offer calculator and automatic risk flags

## Libraries
- SheetJS XLSX for Excel export
- JSZip for ZIP export

## AI tool note
AI tools were used to assist with initial scaffolding, debugging, and implementation planning. The final code should be reviewed and tested manually.


## Branding update
This version includes the provided Spark Group logo and uses the orange/black Spark visual direction. The example app was reviewed as a reference for expected mobile polish, but this implementation remains original.


## Header behavior
The Spark logo starts large for brand presence and automatically shrinks into a compact corner header when the user scrolls.


## Header fix
The header now uses a compact optimized logo file so it does not stretch or break in local file preview.


## Logo fix
The logo is embedded directly inside index.html as a data URI, so it works even when opened locally from file://.

## Audit updates
- Corrected item grouping for Systems & Structure, Bathroom, Kitchen, Interior, and Exterior groups.
- Added Bedroom Closet and Living Area Lighting groups with custom allowance rows.
- Added true per-project line-item removal.
- Added global standard price updates from any line item.
- Added PNG PWA icons for Android/iOS install testing.


## Offline testing
Do not test offline from `file://`. Use `http://localhost:8000` or a hosted `https://` link.

Local test:
```bash
python -m http.server 8000
```
Open `http://localhost:8000`, refresh once, then check DevTools > Application > Service Workers and Cache Storage.
After the app has loaded once online, turn off network and refresh the page.


## Service worker reset instructions
If Chrome shows "trying to install", clear the old service worker:
1. DevTools > Application > Service workers > Unregister
2. DevTools > Application > Storage > Clear site data
3. Refresh the page online
4. Wait until service-worker.js shows "activated and running"
5. Check Cache Storage for spark-homes-estimator-v13
