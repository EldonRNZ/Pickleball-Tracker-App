PICKLEBALL TRACKER - INSTALLATION

1. On GitHub create a PUBLIC repository named pickleball-tracker.
2. In the repository select Add file > Upload files.
3. Upload ALL FIVE files from this ZIP at the repository root:
   index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png.
   (README.txt is optional.)
4. Commit changes.
5. Settings > Pages > Build and deployment > Deploy from a branch.
   Branch: main; folder: / (root); Save.
6. Wait for the Pages URL to appear. Open that HTTPS URL in iPhone Safari.
7. Share > Add to Home Screen > Open as Web App > Add.
8. Launch from the Home Screen while online at least once.
9. Test in Airplane Mode. Score a test rally, close, reopen, check score.
10. Export a backup regularly. Match data stays only on that device.

UPDATES
Replace index.html and, for reliable offline updates, change CACHE version
in sw.js (for example from v1 to v2), then commit both. Reconnect the
phone to internet and reopen the installed app to fetch updates.

NOTE: This is a prototype. Test scoring, player rotation and offline storage
before relying on it for a live match. GitHub Pages hosts public app code;
do not upload match backup JSON files to the repository.
