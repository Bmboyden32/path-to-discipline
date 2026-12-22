FAITHFUL HABITS — Version 4.1 / Rebrand

UPDATE (existing installation)
1. In the current app, Settings > Export backup. Keep the JSON private.
2. Extract this update ZIP and upload all six files: index.html, sw.js, README.txt, manifest.json, icon-192.png and icon-512.png to the ROOT of your existing GitHub repository, replacing the previous versions. Do not upload this ZIP or your backup.
3. Commit directly to main. GitHub Pages republishes automatically.
4. Open the existing site while online. Close and reopen the installed app after publication. Check Settings > Data & privacy for VERSION 4.1. Do not clear browser storage or uninstall. The manifest and icons are updated. Keep the original repository URL and app identity to preserve progress. Android may retain the old launcher name/icon until Chrome refreshes the installed app metadata. Do not uninstall or clear data; back up first.

WHAT'S NEW
- Faithful Habits branding, refreshed icon, updated app title, introduction, backup and reminder names. Previously imported calendar events keep their old names unless edited or replaced; avoid duplicate reminders.
- Faith Focused: five palettes, custom accent and border, Christian cross art/watermark, light rays and devotional introduction.
- Dark RPG: four palettes, customizable wood frames, animated campfire or torchlit dungeon scene, RPG introduction.
- Adaptive: automatically follows system light/dark color scheme. Custom accent and frame retained per theme. Former Minimal, Midnight and Discipline migrate to Adaptive; Zen migrates to Faith Focused.
- Settings lets you preview or disable the introduction and disable celebration effects. Reduced-motion preferences are respected. Artwork is inline and works offline.
- Navigation: Today / Practice / Journal / Journey / Settings. Focus timer removed; previously earned focus XP and history are retained.
- Practice > Body > Build your training plan: goal, location, equipment, experience, duration, days/week, body profile, movement preference and readiness. Preview a session or save a future weekly plan. No automatic replacement of completed exercises without confirmation. The weekly plan assumes the same equipment; rebuild today's session as access changes. Manual editing is still available.
- Practice > Faith: NKJV, NIV, ESV, KJV, NLT, NASB, CSB, WEB. Open selected passage in Bible Gateway (internet required). No full translation text bundled. Reading timer, passage history, prayer and reflection remain local and work offline.

TRAINING GUIDANCE
The generator is a conservative, rule-based starter planner for generally healthy adults, not individualized medical or sports coaching. Age, gender, height and weight are optional; height and weight provide equipment-fit and scaling context. Training loads are not derived from these measurements. No calorie targets or weight-loss prescriptions. Pain, injury, pregnancy/postpartum, other health restrictions or age under 18 require individual guidance instead of the generated plan. Recovery sessions are optional. Begin gently; progress as tolerated.
Sources: ACSM 2026 resistance training guidelines https://acsm.org/resistance-training-guidelines-update-2026/ ; CDC adult activity https://www.cdc.gov/physical-activity-basics/guidelines/adults.html/ ; CDC activity and weight https://www.cdc.gov/healthy-weight-growth/physical-activity/index.html

REMINDERS AND PRIVACY
Existing Android Clock / Calendar reminders still work independently. Settings exports recurring calendar reminders and offers a notification test. No scheduled web push server. Data is stored locally in the same browser profile; no account or server uploads. Bible links send the selected passage and translation to Bible Gateway, not your notes or body profile. Backup files may contain personal data, so do not upload them to GitHub.

TEST STATUS
Version 4.0 JavaScript syntax checks and Chromium DOM tests with simulated localStorage passed, including V3 migration, saved XP, workout, prayer and journal records, theme changes, system light/dark changes, workout preview/apply, under-18 guard, translation selection and passage URL. Version 4.1 branding changes were syntax-checked; actual launcher metadata refresh has not been tested. Direct local navigation was blocked by the test environment. GitHub deployment, actual Android install/update, service worker/offline behavior, notifications and external scripture delivery need device verification.
