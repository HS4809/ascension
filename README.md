# ASCENSION: The System — v1.0.8

A local-first personal life RPG. No package installation, API keys, account, server database, advertising, external fonts, or paid dependencies are required to run the app. All executable UI and styles are in `index.html`; `manifest.webmanifest`, `sw.js`, and the two icons make up the installable web app shell.

## Install on your iPhone (free GitHub Pages)

1. Download and unzip the **public source** archive. Create a public repository called `ascension` at https://github.com/new (a free GitHub account is sufficient).
2. Upload the files inside the archive at the root of the repository, not a containing folder. Commit them to `main`.
3. In the repository choose Settings > Pages > Build and deployment > Deploy from a branch > `main` > `/ (root)` > Save. Once GitHub shows the deployed link, open it in Safari on your iPhone.
4. In Safari, use Share > Add to Home Screen > Open as Web App (if shown) > Add. Launch ASCENSION from the new icon.
5. Import your **private** starter JSON from the Files app using Initialize your System > Import starter / backup, or Settings > Data > Import / restore backup. Do the import in the installed app rather than assuming Safari and the installed app share storage. Confirm your name and scheduled missions are visible.
6. In Settings > Profile, choose a calorie target if you have one, review meditation/soaking timer lengths in Habits, and only change recovery/clearance settings when appropriate. You may export a backup immediately to verify the workflow.

**Never upload the private starter, personalized HTML preview, workout exports, or your backup files to the public repository.** The public app code has no personal history. Anyone with the public URL can load a separate blank instance, not your local device records. This is not an encrypted health-record store; backups contain personal information and should stay private.

Official instructions: https://docs.github.com/en/pages/quickstart and https://support.apple.com/guide/iphone/iphea86e5236/ios

## How it works

- **System:** player rank, level, progress, eight earned attribute mastery scores, today's missions, recovery status.
- **Quests:** daily configurable rituals, meditation/foot soak countdowns, historical date selection, PT/mission completion, daily nutrition/sleep metrics, optional pain and private note.
- **Training:** editable routines, per-set weight/reps and extras, autosaved unfinished sessions, PR detection, historical reference sets, workout history, weigh-ins and trend.
- **Calendar:** monthly view, PT dates and times, editable missions, weekly repeating missions (up to 52 weeks). Dates beyond the initial plan can be added here. No automatic calendar synchronization.
- **Vault:** milestone claims, titles, seven-day review, per-exercise best sets, a copyable summary.
- **Settings:** themes, targets, progression difficulty, habit editing and new habits, clearance flags, backups and feature-request backlog.

## Progression rules

XP is computed from dated completion records, not a mutable total. Ritual rewards are stored at completion, so editing a reward doesn't retroactively change that XP. The player may undo a dated completion. A single routine/day is normally worth 150 XP, scheduled PT is 100 XP, intentional rest is 50 XP, and an improved heaviest successful set (or more reps at the same heaviest weight) can earn 100 XP per routine/day. Failed sets don't count as PRs. Boss rewards are one-time (500 or 1,000 XP). No streak penalties. Rank promotion depends on level thresholds and breadth of earned attributes. Balanced level requirement = round up to the next multiple of 25 of `750 + 35*(level-1)`. Casual multiplies by 0.7; Hardcore by 1.6. Difficulty changes recalculate the level, so changing difficulty can change rank and level. These are game mechanics, not clinical assessments or population strength percentiles.

An optional private starter contains the individual player setup, history references and calendar. Import it locally; do not publish it. Past reference lifts are not recommended training loads. Review clearance and goals after import.

## Update and backup protocol

1. Export a backup from Settings > Data before every update, clearing browser data, or changing phones. Keep a copy in a private location. Local storage is origin- and browser-context-specific and may be evicted or removed by iOS; automatic cloud sync is not provided.
2. Share feature ideas via Settings > Backlog > Copy backlog for ChatGPT; share the current app source archive or repository link when requesting changes. Progress reports are available from Vault. Do not share private data unless you want it analyzed.
3. Keep the same Pages URL and repository path. Replace source files, commit, and wait until Pages reports the new deployment. Reopen the installed web app while online. Keep backups and Git history for rollback. For a release, increment `VERSION` in index.html and the cache identifier in sw.js. Network-first shell requests are cached for offline use after a successful online load.
4. Preserve localStorage key `ascension.data.v1` and schema 1 for compatible changes. If the data schema changes, implement explicit migration functions that preserve all existing records, retain a pre-migration backup, and test migration from prior versions. Do not reset local data during a code update. For rollback, revert the relevant Git commit and redeploy; if a schema change is incompatible, use your pre-update backup.

## Verification / known limitations

JavaScript syntax and browser UI interactions were checked with Chromium at a 390 px mobile viewport; normal navigation was blocked by the test environment's browser policy, so the interactive tests used an injected HTML page and simulated local storage. The tests covered initial dashboard, quest completion/undo and saved data shape, 15 PT events, a saved workout, custom habit, backup serialization validation, and timer pause/cancel. A real iPhone installation, service worker/offline behavior, native file picker, download, and live GitHub deployment were not verified. iOS timer sounds or background notifications are not promised; timer uses an end timestamp and updates when reopened. No AI API, automatic meal database, automatic PT/soccer clearance, health integrations, physique-photo storage, or native notification system are included. The app uses localStorage (not IndexedDB) in this release, with manual JSON backups. A future version should improve import validation, keyboard/modal accessibility and large-history storage. This release is a functional foundation, not a medically validated training program.


## v1.0.1
Added editable ritual frequency (daily, Saturday only, or every day except Saturday). Existing backups without frequency receive the corrected defaults while retaining historical completion records. XP economy unchanged.


## V1.0.2 Iron Arc
New sessions earn 600 XP (one per routine/date); PRs earn 50 for full-rep improvement at a previously logged load or 100 for a higher load, maximum 200 per session and no duplicate PR award per routine/date. RP, drop sets and partials are notes only, not extra XP. Clean form is self-reported, not verified. Weekly 200 XP is calculated from all eligible scheduled gym missions completed in the Monday–Sunday week; changing the plan or clearance can change this calculated reward. No bonus for empty plans. Holidays: US federal holidays and observed dates, plus Christmas Eve and New Year's Eve, and weekends are gym rest days. PT and personal rituals remain available. Existing hidden holiday gym missions are skipped, not deleted; actual past workouts can still be logged with confirmation. The private starter reschedules Thanksgiving arms to Friday, skipping legs that week, and removes Christmas Eve and New Year's Eve gym missions. Daily defaults now 140 XP; prior custom habit values and logged XP preserved. Balanced level requirement = 1350 + 75 × (level − 1); difficulty multipliers as before. A new curve can change a previously displayed level, but XP history is preserved. Back up before updating.

## V1.0.4 – Hunter Intelligence
Optional weekend training earns normal XP and can satisfy an equivalent weekday mission in the same Monday–Sunday week. Weekend missions never create additional mandatory requirements. Holidays remain scheduled rest days. Stats includes period filtering, dated exercise trends, reported baseline estimates, workout balance, weight logs, rank gate tracking and boss status. Rank gates are based on training/PT days, active weeks, and improved lifts (2.5% estimated strength increase vs baseline) OR additional consistency weeks. Existing XP and source data are unchanged; new rank rules may affect rank display. No external analytics service or AI.

## V1.0.4: Flexible weekly dungeons
Gym sessions are no longer assigned dates. The weekly checklist accepts chest/back, arms/shoulders and cleared legs in any order Monday–Sunday; PT stays dated. The prior calculated weekly bonus history is snapshotted on migration. The active week is created on first visit and saved on actions; completed weekly objectives earn 200 XP once. A previous week that was never initialized does not receive a new flexible weekly bonus automatically. Rank thresholds are unchanged pending approval of new strength gates.

## 1.0.5 — Rank ladder
Stats and Vault now display expandable requirements for every rank. The next promotion opens by default. Promotion thresholds, starting rank, XP, and storage schema are unchanged. Specific strength-trial gates remain proposed.

## 1.0.6 — Promotion Trials & PT tracker
B/A/S/SS now require the minimum level, cumulative training/PT days and active weeks, plus three of four full-rep strength trials including weighted pull-ups and a pressing lift. Targets (bench ×1, pull-ups added ×6, DB curl per hand ×8, dips added ×6) are B 205/20/35/55, A 225/35/40/70, S 245/50/45/90, SS 275/70/50/110 lb. D/C keep introductory criteria and the credited starting rank is preserved. Earlier promotions must pass sequentially; previously displayed higher ranks may change under the new gates. No time deadline or need to test maxes; defer unsafe attempts. Targets are not clinically validated prescriptions. During recovery legs remain optional even when clearance is recorded, with normal 600 XP for a logged session. PT and leg training can earn separate XP on the same day; rank consistency counts a unique date only. Calendar PT tracker shows all appointments and permits reversible completion on or after the appointment date (+100 XP each, no duplicate award from other screens). Today's PT can also be marked complete on System; Quests retains existing toggles. Existing XP and logs remain unchanged.

## V1.0.7 — Knowledge Arc
- Book reading: existing daily quest retained at 10 XP, optional 20-minute default timer.
- Financial growth research: new daily quest, 15 XP, optional 15-minute default timer, Discipline attribute.
- Quests includes a date-based learning journal with book title, pages, minutes, takeaways, finance topic, study time and optional next action. Weekly recorded page and finance-minute totals and recent history included. Journal saving alone awards no XP; existing daily quest completion and timer flows prevent repeat awards.
- Existing backups migrate on load; past XP, habit settings (except the default Reading label/timer), workouts and PT records are retained. Finance notes are private local data; full backup contains them, but routine progress report does not.

## V1.0.8 — Launch candidate

Financial literacy is a self-paced 15 XP daily habit without a time target, financial outcome targets or bosses. Optional notes and topics remain available. Prior journal data and XP are preserved.
