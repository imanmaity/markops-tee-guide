# My Week — Operator Runbook

Everything you need to run the app yourself, from the GitHub website. No terminal.

**The one button that fixes almost everything:** `Actions` tab → **Weekly schedule update** (left) → **Run workflow** (top-right) → branch `main` → **Run workflow**. That rebuilds the site from scratch and publishes it. When a run needs the shrink-guard override, this is also where the `force_publish` checkbox lives.

---

## 1. Post a room change or "to be announced" the parser can't fetch

Use this whenever the department's notice didn't reach the app — because they didn't email it, or they phrased it in a way the parser couldn't read (that's what put "TBA" on RMKT(B) yesterday).

**Where to put it:** the file **`data/manual_notices.txt`** in the repo. You edit it right on GitHub.

### Steps

1. Open **`data/manual_notices.txt`** → click the pencil (**Edit**).
2. Add your notice at the bottom. Two ways:

   **Directive (guaranteed — recommended):**
   ```
   @room RMKT B | 215 | 2026-07-16 | was T4
   @tba  S&DM B | 2026-07-16
   ```
   - `@room ABBR DIV | NEWROOM | DATE | was OLDROOM` — the `| was OLDROOM` part is optional.
   - `@tba ABBR DIV | DATE` — for a class whose room/time isn't announced yet.
   - Dates are `YYYY-MM-DD`. Rooms like `T5`, `215`, `309 F` all work (`309 F` shows as `309-F`).

   **Free text (paste the department's exact sentence):**
   ```
   RMKT(B) session scheduled today will be held in 215 classroom.
   ```
   Read by the same parser the emails use. If it doesn't appear after a build, the wording wasn't readable — switch that block to a `@room`/`@tba` directive, which never depends on phrasing.

   Separate multiple notices with a line that is exactly `---`. Lines starting with `#` are comments.
3. **Commit** the change (to `main`).
4. Go to **Actions → Weekly schedule update → Run workflow → Run workflow**.
5. When it finishes (~1–2 min), open the run's **Fetch latest schedule from email** step log. You should see a line like:
   `[manual-notices] 1 manual notice(s) merged; N change(s) total`.
6. Open the site and **hard-reload** (`Ctrl`+`Shift`+`R`, or an incognito window). The change appears as a coloured cell + a banner note at the top.

### If a manual notice doesn't show up
- The Actions log should say it merged (`N manual notice(s) merged`). If it says `0`, the block didn't parse → use a `@room`/`@tba` directive instead of free text.
- `ABBR`, `DIV`, and `DATE` must match a real class on a day it actually meets. The banner note shows regardless, but the coloured **cell** only attaches to a real class.
- Still old on screen? It's browser/CDN cache — see §3.

### When the change is over
Delete or `#`-comment its block in `data/manual_notices.txt` and run the workflow again. (Past-dated notices drop out of the current-week view on their own, so leaving last week's there is harmless — just tidy up when convenient.)

---

## 2. "Refuse to publish" — the wall from yesterday

**What you'll see:** an Actions run fails, red ✗, at the step **Refuse to publish if the import had errors**. The log contains something like:

```
**ERROR** — Build lost a large share of data ... meetings 475 → 291 (−39%)
```

**What it means (not a bug):** there's a safety guard that compares this build to the **last published** build. If the number of meetings/sections/etc. drops more than 25%, it refuses to publish — so a corrupted or half-empty roster can never silently wipe the live timetable. Yesterday the drop was **real and intentional**: Term IV is genuinely smaller than the previous term, but the guard was still comparing against the old, larger baseline.

**The fix — force one publish, which resets the baseline:**

1. **Actions → Weekly schedule update → Run workflow.**
2. **Tick** the checkbox *"Publish even if the shrink-guard detects a big data drop"* (`force_publish`).
3. **Run workflow.**

That publishes the smaller schedule **and** overwrites the stored baseline with the new number. Every automatic run after that compares new-vs-new, so the guard stops firing on its own — you only force it **once** per intentional shrink.

> **Important:** use **Run workflow** (which shows the checkbox), **not** *Re-run jobs*. Re-running keeps `force_publish` off, so it will hit the same wall.

**When NOT to force it:** if the drop is a *surprise* — you didn't expect the schedule to shrink — don't tick the box. The guard is probably catching a bad roster. Check the newest file in `rosters/` first (§4).

---

## 3. Site still shows the old version after a deploy

The build succeeded but the page looks unchanged. This is caching, not a lost build.

- **Hard-reload:** `Ctrl`+`Shift`+`R` (Windows) / `Cmd`+`Shift`+`R` (Mac), or open the site in an **incognito** window.
- GitHub's CDN can take up to ~10 minutes to purge after a deploy. If incognito shows the new version but your normal tab doesn't, it's just your browser cache.
- Sanity check it actually deployed: the footer/version stamp on the page updates every deploy, and the latest Actions run under **Publish to gh-pages branch** should be green.

---

## 4. Quick triage — where a red run failed

Open the failed Actions run and look at **which step** is red.

| Failing step | Most likely cause | What to do |
|---|---|---|
| **Self-test (parser sanity check)** | A change to `fetch_email.py` broke the parser | Revert that file to the previous version (its History → older commit → restore), or send me the log. Don't force past this — it protects the parser. |
| **Refuse to publish** with `... meetings X → Y (−Z%)` | Schedule genuinely shrank vs. the old baseline | If the shrink is expected: **Run workflow** with `force_publish` ticked (§2). |
| **Refuse to publish** with `0 meetings` or another `**ERROR**` | The roster spreadsheet didn't parse | Check the newest `.xlsx` in `rosters/` opens correctly and covers this week; re-upload a good copy, then Run workflow. |
| **Fetch latest schedule from email** | Mailbox/credentials hiccup | This step is best-effort and shouldn't fail the build; if it does, just Run workflow again. The app keeps the last good roster in the meantime. |
| Run is **green** but page looks wrong | Cache | §3. |
| Current week missing from the site | New roster file started mid-week | The pipeline is built to keep the live current week; if it's gone, Run workflow once, then check §4 row 3. Ping me if it persists. |

---

## 5. How it all fits together (reference)

**Pipeline (runs top to bottom on every build):**
```
fetch_email.py   reads admin email + data/manual_notices.txt  -> data/changes.json
build_dataset.py merges rosters/*.xlsx, runs the shrink-guard  -> data/university.db
export_json.py   merges changes.json into the published data   -> data/schedule_data.json
build_app.py     renders the site                              -> site/index.html
                 -> published by force-pushing site/ to the gh-pages branch
```

**What triggers a build:**
- An admin schedule/change email arrives (the Gmail watcher fires it automatically).
- Once every morning (~07:00 IST safety-net).
- You click **Run workflow** (manual).

Editing a file in the repo does **not** rebuild on its own — after editing `data/manual_notices.txt` you must click **Run workflow**.

**Key files:**
- `data/manual_notices.txt` — your manual room/TBA notices (§1).
- `rosters/*.xlsx` — the source timetables.
- `.github/workflows/update.yml` — the build recipe (has the `force_publish` input).
- Pages source: **Settings → Pages → Deploy from a branch → `gh-pages` / (root)`.**

**Things only I (or a careful edit) should touch:** `fetch_email.py`, `build_dataset.py`, `export_json.py`, `build_app.py`. If one of those needs changing, that's a "send me the log" moment — everything in §1–§4 above you can do solo.

---

## 6. Term V — electives (planning ahead)

Term V is different from Terms I–IV: students take **different subjects with different faculty**, so a timetable is now *per student*, not per division. Good news — the app already works this way. It never assumed a division shares subjects; it builds each student's schedule from the **enrolment list** (which roll numbers are in which section). So electives need no new app feature — they need the right data in the shape the pipeline already reads.

### What each elective section needs (same two things a division gets today)

1. **A grid slot** — the section appears in a timetable with its **day, time, room, and faculty**. That's what turns it into a class the app can show.
2. **An enrolled roll list** — a sheet listing the **roll numbers** in that section. That's what maps students to it.

If the Term V files provide both in the current format, they flow through with **zero code changes** (`build_dataset.py` merges every file in `rosters/`, so the elective timetable can be a separate file dropped in alongside the core one).

### What to collect from the department — and the ideal shape

You'll usually get electives as **two separate artifacts**. The closer each is to the "ideal" column below, the less reshaping anyone has to do.

| Artifact | What it is | Ideal shape |
|---|---|---|
| **Allocation** | Which student got which elective | One sheet: a **Roll No.** column + **one column per elective** (tick/subject code), *or* one row per `(roll, elective)`. |
| **Elective timetable** | When/where each elective runs | One row per elective section with **subject, section/group label, day, time, room, faculty**. |

When you ask for these, push for that shape — it's the difference between a clean drop-in and hours of manual joining.

### The one thing to watch (label format)

Today a section is written as `ABBR` or `ABBR(X)` where **X is a single letter** (`RMKT(B)`, `CB(A)`). If electives are grouped with **digits or multi-character codes** — `FD(1)`, `FIN-G2`, `ELEC(2)` — the current parser drops them silently. So either ask for **letter-based** group labels (`FD(A)`, `FD(B)`), or flag the format to me and I'll extend the parser. Knowing this *before* the department finalises labels is worth a quick email to whoever runs electives.

### When the files arrive (even a rough draft)

1. Don't hand-build anything. **Send me the allocation + elective timetable.**
2. I'll check whether they parse as-is. If yes, it's a normal roster drop into `rosters/` + **Run workflow**.
3. If they don't (the usual case — two files that need joining, or non-letter labels), I'll add a small **ingester** to the pipeline that turns "student → electives" + "elective → slot" into the sections, enrolments, and grid the app already consumes — self-tested against the real file, handed over paste-ready, with the client and everything downstream untouched.

### Term V readiness checklist

- [ ] Ask the electives coordinator for the **allocation** (roll ↔ elective) and the **elective timetable** (day/time/room/faculty per section).
- [ ] Request **letter-based** section/group labels (`FD(A)`, not `FD(1)`).
- [ ] As soon as a draft exists, send both files to me for a parse check — don't wait for the final version.
- [ ] After integration: spot-check by typing a few real roll numbers and confirming each student sees *their* electives (right subject, right faculty, right slot).

