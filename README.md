# IV Medication Y-Site Compatibility Checker

An offline web app for GP clinics in Malaysia. It checks whether common clinic injectables can share an IV line (Y-site) or a drip fluid, and suggests a saline–administer–saline order.

## Use on iPhone / iPad
1. Open the GitHub Pages link in **Safari**.
2. Tap **Share → Add to Home Screen**.
3. After the first open it works fully offline.

## Files
- `index.html`: the whole app. Drug data (`DRUGS`), pair data (`PAIRS`), sources (`SOURCES`) and clinical scenarios (`SCENARIOS`) are at the top of the script.
- `sw.js`: offline cache. Change `CACHE` whenever the data changes so phones download the new version.
- `manifest.webmanifest` and `icon-*.png`: Home Screen app settings and icons.

## Medicines typed under "Other"
These are saved on each device (browser localStorage). Use **My added meds → Export (CSV)** to save the list to Google Drive › `iv compatibility`, then ask for a database update.

## Disclaimer
This is a reference aid for doctors only. Compatibility depends on brand, concentration and diluent, so check the product insert or ask a pharmacist when unsure.
