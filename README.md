# cascademed.github.io

The Cascade website: apps, support and privacy policy, served at https://cascademed.github.io/ by GitHub Pages.

- `index.html`: home, `#privacy` and `#support` in one page. The app list and the privacy app table are edited there.
- `app-ads.txt`: AdMob publisher record. It must stay at the root.
- `cascade/`: one link for Cascade that sends each phone to its store (`?stay` shows the page), its preview picture, and
  `delete-account/` (the address given to Google Play).
- `privacy/`: a plain copy of the `#privacy` section. The two must stay identical.
- `robots.txt`, `sitemap.xml`: for search engines. Add each new page to the sitemap.
- `ecg/`: one link for ECG Tutor that sends each phone to its store (`?stay` shows the page).
- `assets/`: logo and icons (originals in the Apps folder, `_Brand/`); `shots/` are app screens from
  `Cascade/docs/store/captures/android-phone`.

The ABG Tutor privacy policy lives in the separate `app-policies` repository.
Keep the effective date current when the policy changes.
