Path to Discipline — Personal Android web app

INSTALL (free GitHub Pages hosting)
1. Sign in to github.com and create a new PUBLIC repository named path-to-discipline.
2. Extract this ZIP. Upload index.html, manifest.json, sw.js, icon-192.png,
   and icon-512.png to the root of the repository; commit the files.
3. Open repository Settings > Pages. Select Deploy from a branch, main,
   / (root), then Save. Use the HTTPS URL shown in Pages once published.
4. Open the URL in Chrome on Android. In the menu choose Install app or
   Add to Home screen. The app may also offer an Install button.
5. Open it once while online so offline resources can be cached.

DAILY USE
Settings: choose one of five distinct theme layouts, accent, name, start date, goal, journey length (ongoing, 30/60/90, or custom), and habits.
Today: complete quests for 20 XP each. Every 200 XP increases your level.
Journey: browse progress in 28-day blocks, milestones, achievements, and weekly activity. The app keeps tracking after any selected duration.
Focus: start/pause/reset your timer; completed sessions award 30 XP.
Journal: save mood, gratitude, reflection and tomorrow's intention.

REMINDERS (NO PAID SERVER)
Settings has three configurable times and exports an .ics calendar file
with daily events that repeat until removed from your calendar. To receive alerts
when the app is closed, create matching daily alarms in Android Clock
(easiest), or import the file into a separate Google Calendar using the
calendar web interface on a computer. Confirm notifications are enabled,
check the imported event's notification settings, and test one alert.
Do not import twice unless you remove the previous events. Changing times
in Path to Discipline does not automatically change Clock or Calendar events.
Enable/test app notification is a separate immediate notification test;
it does not schedule background reminders. Focus timer alerts require the
app to be open or resumed; use Clock if you need guaranteed background alarms.

PRIVACY
Your progress is saved in the browser's local storage, not in the public
repository. No accounts or analytics are built in. Back up using Settings >
Export backup. Clearing site data or switching hosting URLs can lose access
to local progress. Restore the exported JSON from Settings. Backup files
contain your journal and other private data; do not upload them to GitHub.

STATUS
Version 2.0. JavaScript syntax and simulated UI/state tests are included in the creation checks; real browser and Android testing remain necessary. No APK or push scheduling server is included.

UPGRADING
If you previously hosted RESET 66, replace the files at the same URL to retain local data. The app migrates the previous storage key. If using a new URL, export the old JSON backup and restore it in Settings. Existing themes and habits are retained; journey length defaults to ongoing. Remove old imported calendar events before importing the new repeating reminders.
