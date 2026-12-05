# LIGE WHOOP — iPhone installable app

This is the first working prototype of LIGE WHOOP. It is an installable Progressive Web App (PWA), not yet a native App Store app.

## Install on iPhone
1. Upload the contents of this folder to a static HTTPS host (GitHub Pages or Netlify are common options).
2. Open the resulting HTTPS website in Safari on your iPhone.
3. Tap Share (the square with the up arrow).
4. Choose **Add to Home Screen**.
5. Name it **LIGE WHOOP**, then tap **Add**.

Do not open `index.html` from the Files app if you want installation/offline support; service workers and PWA installation require a secure HTTPS website (localhost is the development exception).

## Current features
- WHOOP-inspired dark dashboard and navigation.
- Demo values clearly labelled as demo until personal readings are entered.
- Manual entry for heart rate, HRV, resting heart rate, steps, sleep duration and an optional activity score.
- Entries stored in the browser's local storage on this device.
- Basic offline cache after the app has loaded online once.

## Important limitations
- No automatic QWatch Pro/LIGE connection yet.
- No validated recovery or strain algorithm; displayed demo scores are fictional.
- Data is stored locally in this browser profile and is not backed up or synced.
- This is a personal tracking prototype, not a medical device or medical advice.

## Next integration step
Check whether QWatch Pro can export data (CSV/Excel), sync to Apple Health, or expose a documented Bluetooth data interface. iOS web apps cannot use Web Bluetooth; a native iOS app using Core Bluetooth may be needed for direct watch connectivity.
