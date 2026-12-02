THIT Shift Planner V1.4 — PWA

1. Extract the ZIP. Upload index.html, manifest.webmanifest, sw.js and all three PNG icons to the same folder on an HTTPS static website. Do not upload personal shift data.
2. GitHub Pages: create a public repository, upload these files to main, then Settings > Pages > Deploy from a branch > main / (root) > Save. Use the URL shown by GitHub.
3. iPhone: open URL in Safari > Share > Add to Home Screen > enable Open as Web App if shown > Add. Android: Chrome menu > Install app or Add to Home screen.
4. Open once online and allow the service worker to finish caching, then test offline.
5. Local testing: python -m http.server 8000 in this folder, then http://localhost:8000. Opening index.html directly does not enable PWA/offline installation.

The original V1.3 shift logic is retained. Settings are local to the browser/app and may not migrate to a new web address or home-screen app. No account sync. Actual iPhone/Android installation requires device testing.
