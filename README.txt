FAITHFUL HABITS 4.2 — Update notes

INSTALL / UPDATE
1. Export a backup from your existing app Settings.
2. Extract this ZIP. Upload index.html, sw.js and README.txt to the ROOT of your existing path-to-discipline GitHub repository, directly to main. Do not change the repository address, manifest or icons.
3. Open the existing published app after Pages deployment succeeds. Close and reopen or refresh in Chrome if old content remains. Do not clear site data.

WHAT'S NEW
- Faith Focused: clean cross without rays, live local clock, daily scripture, integrated intentions.
- Dark RPG: date and six scenes (campfire, dungeon, mountain pass, enchanted forest, castle at dusk, moonlit river), daily scripture, integrated quest board. Adaptive also has the unified list and verse.
- Each scheduled exercise is shown in Today; workout completion gets 20 XP once, and Bible reading also gets 20 XP once. Practice and Today share completion state. Old manually linked quest IDs are reused where possible. Rest days with no exercises have no workout quest. Logged runs appear in today's workout or fill actuals on a planned running task.
- Searchable reading plan and Bible book choices, chapter selector and optional verse range. Plans advance one selection per calendar day; you can override the passage. Seven default daily passages have locally embedded public-domain WEB verses. Other references use bible-api.com (only the reference is sent) with local cache and offline unavailable message; full translations continue to open in Bible Gateway.
- Training goals include strength, muscle gain, fat loss, maintenance, endurance, 5K (3.1 mi), 10K (6.2 mi), half marathon, marathon, hybrid, mobility and calisthenics. Optional profile values in inches and pounds; existing metric values convert once. Easy, Standard and Hard preferences, safety screening, equipment, duration and baseline-based weekly running sessions. Reassess the baseline after each week; this is not an end-to-end race plan or medical/pediatric program. Gains are goals, not predictions. Hard preference is capped for inexperienced users.
- Foreground GPS route trace, duration, miles and min/mile; permission required. Pauses when the app is hidden or you leave training. GPS may be inaccurate; manual entry available. Only distance, time and date are persisted, not coordinates. No screen-off/background tracking, Wear OS companion, watch sync or automatic reminder delivery. Use Android Clock or Calendar for reminders as before.
- Hidden achievements and milestones appear upon unlocking; previous logs and journal are preserved. Backup / restore uses the same storage key.

TRAINING SOURCES
ACSM 2026 position stand: https://pubmed.ncbi.nlm.nih.gov/41843416/
CDC adult activity guidance: https://www.cdc.gov/physical-activity-basics/guidelines/adults.html
NHS Couch to 5K: https://www.nhs.uk/better-health/get-active/get-running-with-couch-to-5k/couch-to-5k-running-plan/
AMA healthy running: https://www.ama-assn.org/public-health/prevention-wellness/what-doctors-want-patients-know-about-healthy-running
BAA marathon training (external reference, not copied): https://www.baa.org/races/boston-marathon/info-for-athletes/boston-marathon-training/
ISSN protein and exercise: https://pmc.ncbi.nlm.nih.gov/articles/PMC5477153/
Public-domain World English Bible: https://worldenglish.bible/ ; API https://bible-api.com/

TESTING / LIMITATIONS
Chromium interface tests with simulated localStorage and mocked Bible API, migration from a test 4.1 state, imperial conversion, synchronized exercise and Bible completion, scene switching, manual run logging and achievement display. Actual Android GPS, external Bible API availability, offline service worker and installation updates must be tested on device. No new subscription required. Keep backup before updating.
