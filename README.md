# 3-Day Training Tracker — Updated November 2026 Plan

This release replaces the exercise schedule with the user's latest three-day split and preserves the intensity and safety cues from that plan. It includes the McGill Big 3 primer, correct two-set lifting movements, cardiac conditioning and stretching, workout history, optional myo-reps, lengthened partials, and previous-week weight/repetition comparisons.

## Updating your existing installed iPhone app

1. Open the existing Home Screen tracker **before updating** and export a JSON backup into Files > iCloud Drive. This is critical in case iOS removes site storage or the update is interrupted.
2. Extract this ZIP on your computer. Upload the contents (`index.html`, `sw.js`, `manifest.webmanifest`, `icons/`, `.nojekyll`) to the **same GitHub repository and path** as your current tracker, overwriting the old files. Do not upload the ZIP itself. Commit your changes.
3. Once GitHub Pages redeploys, open your **existing** Home Screen app while connected to Wi-Fi, then close and reopen it to refresh its service-worker cache. If an old version is still displayed, open the hosted site in Safari, refresh it and reopen the Home Screen app. Do not delete your existing Home Screen app, as doing so can remove its stored logs.
4. Confirm that Day 1 starts with the **McGill Big 3 Primer**, that Day 2 includes the **Wide-Grip Chest-Supported Row**, and that Day 3 includes **Converging Chest Press**.
5. Confirm your past sessions under **History > Previous plan archive**. These older logs are read-only, and weights/reps from identical exercises can appear as previous values on the new plan. Old position-indexed records are not automatically assigned to new movements.
6. Set **Program start date** near the top. The app uses that week as Week 1 for the bilateral seated leg-extension weeks 1–4 versus week 5+ intensity rules. Its first default is the Monday of the week you first open the new release; correct this if you began earlier or will begin later.
7. Test a weight and rep, close/reopen the app, and check it saved. Export a new JSON backup.

## Fresh GitHub Pages installation

1. Create a public repository named `training-tracker` on GitHub.
2. Upload the extracted contents at the repository root.
3. Under **Settings > Pages**, choose **Deploy from branch**, branch `main`, path `/(root)`.
4. Open the published HTTPS address in iPhone Safari. Select **Share > Add to Home Screen > Open as Web App > Add**.
5. Open online first to cache the app, then try offline mode.

## Data storage and migration

- Existing users: the app continues to use the same localStorage key (`workout_tracker_3day_v3`) and IndexedDB database as the previous version. When a schema 3 database is found, it is migrated **once** to schema 4 by archiving its entire original position-indexed log and starting new position-independent logs using stable exercise IDs.
- The archive is available in the **History** tab and included in both the JSON backup and CSV export. Previous weights are used only when the mapped exercise is materially the same. A changed wide-grip row variation and an older ambiguous 'reverse curl or wrist extension' entry are intentionally *not* auto-matched.
- JSON import accepts both schema 3 and schema 4 backups. Import **replaces** existing data after confirmation. Export a backup of the existing data before importing.
- Workout history is on-device, not uploaded to GitHub or automatically synced with iCloud. Browser/app data may be cleared by iOS; export to iCloud Drive frequently.
- Safari tabs and installed Home Screen app icons can have separate data stores. Keep the same repository URL and Home Screen icon.
- This release uses service worker cache `training-tracker-static-v4` to pick up updated assets.

## Exercise display notes

- Day 3's combined entry `McGill Big 3 Primer + Hip-Hinge Back Extension` is displayed as **two consecutive items** so the three McGill movements have their own completion checks and back extensions keep two weight/repetition log fields. The prescribed sequence, 1-pyramid 8–10-second holds and 2×12–15 back extensions, remains unchanged.
- Leg-extension intensity progresses according to the configurable start date. Weeks 1–4: 2–3 RIR. Week 5+: 0 RIR plus 3–5 lengthened partials. The Set 2 partials input appears from Week 5 onward.
- Only one optional myo-rep exercise can be selected per workout. The tracker shows three 3–4 rep mini-set fields with 15-second rests.
- This software is a workout log, not a medical rehabilitation prescription. Stop or modify painful movements and follow your treating clinician’s guidance when appropriate.
