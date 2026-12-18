DILL PICKLE CLUB TRACKER - UPDATE V2

GitHub repository: EldonRNZ/Pickleball-Tracker-App
Publishing branch previously selected: EldonRNZ-Pickleball-v1

1. Back up your existing match in the installed app (Backup > Export backup).
2. Extract this ZIP on your PC.
3. Open your GitHub repository, select the publishing branch.
4. Replace/upload ALL SIX files in the repository ROOT:
   index.html, sw.js, manifest.webmanifest, icon-192.png,
   icon-512.png, dill-pickle-logo.png.
   If prompted, confirm overwriting the existing filenames.
5. Commit changes. Wait for GitHub Actions Pages deployment to succeed.
6. Open the installed iPhone app while online; close and reopen if needed.
7. Verify the new main menu and logo. Then test Airplane Mode.

This update keeps the existing match localStorage key, and adds a separate
saved-player list key. Backups now include both match and player list.
Do not upload private match backups to the public GitHub repository.

If your GitHub upload interface does not overwrite existing files, open each
existing file, click Edit, paste replacement contents and commit; use Add file
for the new logo. Keep the published branch and folder unchanged.

This is a prototype; test scoring, storage and offline behavior before match use.
