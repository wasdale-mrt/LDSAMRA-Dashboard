# LDSAMRA dashboard - start here

Public call-out statistics and map for the Lake District Search & Mountain
Rescue Association, updated every two hours from the LDSAMRA call-out log.
Repository: https://github.com/wasdale-mrt/LDSAMRA-Dashboard (public).
Website: https://wasdale-mrt.github.io/LDSAMRA-Dashboard/ (once switched on).

Set up 1 November 2026 by Lee Tunstall with Claude. Same pattern as
`wasdale-mrt/Wasdale-Stats`, but the source is the LDSAMRA workbook, not D4H.

## How it works

1. The statistics officer fills in `LDSAMRA_Call_out_log.xlsx` in the shared
   OneDrive folder `LDSAMRA - Statistics` (Lee's personal OneDrive for now).
   That is the only job. Nobody needs GitHub for this.
2. Every two hours a GitHub Actions job fetches the workbook with the OneDrive
   key, works out the figures, and publishes the dashboard. (Nightly only until
   12 Nov 2026. The "nightly job" below means this job, whenever it runs.)
   The page shows the date and UK time it last ran.
3. No laptop needs to be on.

The workbook is downloaded into the job's temporary folder, read, and deleted.
It is never committed, never uploaded and never published. Only totals and
the map points go on the website.

## What the dashboard reads from the workbook

It finds sheets and columns by **name**, not position. Moving sheets or
columns around needs no change here. Renaming any of these does:

| Sheet | Columns used |
|---|---|
| `Export – totals` | Year, MonthNo, Team, Metric, Value |
| `Export – detail` | Year, MonthNo, Dimension, Category, Value |
| `Callouts` | ID, Date, Time, Year, Month no, Location, Grid ref, Root cause, Activity |
| `Deployments` | Callout ID, Team |

The workbook's own formulas are a different matter: inserting or moving
columns inside the workbook can break its Summary and Export sheets. See the
handover notes in the private `ldsamra-stats` repository before rearranging.

## Decisions (1 Nov 2026)

- **All breakdowns are public and live**, including injury, medical, age band
  and sex (Lee's decision). They are counts only.
- **Air outcome, Team role and Handover are not shown.** (Handover taken off
  13 Dec 2026, Lee: it means little to the public.)
- **Headline is 999 calls** (819 for Jan-Oct 2026). The North Wales drone job
  on 29 June 2026 (Source = Other) is not a 999 call, so it is left out of
  that figure, as in the workbook. It still shows under "Who made the 999 call".
- **Time of day** is worked out from the Callouts sheet's Time column (C).
  The workbook's own export counts Jan-Aug 2026 twice; this avoids that.
- **Injured vs Avoidable**: Injured = Injured, Medical Emergency, Ambulance
  Assist, Body Recovery. Every other root cause is Avoidable (same as the old
  master workbook).
- **Map popups** show ID, month and year, place, cause, activity and teams.
  No exact date or time, no notes, no police references, nothing about the
  casualty.
- **Grey dots** on the 2026 map are call-outs from before September 2026,
  brought across from the old records, which kept root causes only as
  monthly totals. The page explains this.
- **Kirkby Stephen, January 2026, 4,495 team hours** is correct (a large
  search). Not a typo.
- Older years: main figures from 2019, team hours from 2024, breakdowns from
  2025, map from 2026.
- **Rescue 199 and Rescue 899 show as one bar, "Rescue 199/899"** (Lee,
  13 Dec 2026). Rescue 899 replaced Rescue 199 in autumn 2026. The workbook
  keeps the real aircraft on each call-out; `MERGE` in `tools/build_stats.py`
  adds them together, in every year. Add a line there to merge other names.
- **Split activities are joined again** (Lee, 13 Dec 2026). The workbook
  now records Climbing and Scrambling (and so on) separately, but 2025 and
  Jan-Aug 2026 only have the joined names, so the chart showed both. `MERGE`
  joins them: Climbing/Scrambling, Dog/Sheep, MTB/Road Bike,
  Orienteering/Fell Running, Hang Gliding/Paragliding; Water Related counts as
  Water Sports; Hill Walking/Skiing (winter) as Hill Walking (winter).

## Highest recorded year box (added 5 Nov 2026)

A box beside the other big numbers, and a dotted line on the running total
chart. Same idea as the Wasdale MRT stats page.

- **What it shows:** the full year before this one with the most 999 calls,
  that year's total, and "At this point in YEAR: X. This year: Y." Once this
  year is higher than that year's total, it says "This year (Y) has now gone
  past YEAR." instead.
- **Worked out each night** in `tools/build_stats.py` (`highest_year`), never
  typed in. A tie goes to the later year. A year only counts once December
  has figures.
- **For LDSAMRA as a whole only**, on 999 calls. Not per team (Lee, 5 Nov 2026).
- **"At this point" means to the end of the same month** as this year's latest
  figures (for example Jan-Oct in both years). Years before 2026 are stored as
  monthly totals, so a day-by-day comparison is not possible. This matches
  the other boxes.
- **Data starts in 2019.** No earlier year was busier (Lee, 5 Nov 2026).
- **The dotted line** is black (white in dark mode). It is not drawn when the
  highest year is last year, because last year's grey line is already there.
  The dashed red line is still the projection. The legend and the note under
  the chart name both.
- **No full years yet:** the box and the line are hidden.
- The box and line show only for the latest year, not when an older year is
  picked.

**Wording rules.** We want fewer call-outs, not more, so this must never read
like a goal. Never call it a "record", a "target" or something to "beat". No
progress bar and no "X more to go". Keep it neutral and factual. Anyone
changing the wording on the page should keep to this.

## Charts for the annual report (added 8 Nov 2026)

The nightly job also saves the dashboard's charts as pictures for the annual
report. The report builder (in the private `ldsamra-stats` repository) fetches
them from the website when you click **Build**. Nothing to save or load by hand.

- **Which charts, and in what order:** `site/report-charts.js`. One line per
  chart. Delete a line to drop a chart, move lines to change the order.
  Agreed list (Lee, 8 Nov 2026): the 2025 report's charts plus the extra
  breakdowns, but not Outcome or Handover.
- **How:** `tools/make_charts.py` opens the dashboard in a hidden browser in
  report mode (`index.html?report=2025`: one chart at a time, light colours,
  no buttons) and saves each chart as `charts/<year>/01_name.png`, `02_...`,
  with a `manifest.json` (captions, and which months the figures cover).
- **The latest year** (the one in B4) is drawn again on every run, so late
  team figures are picked up. It is on the website only, not kept here.
- **Finished years** are drawn once and kept in `charts/<year>/` in this
  repository, like `archive/`. So the report stays a fixed record. This
  happens the first night after B4 moves on. Report charts start in 2025,
  because the breakdowns do.
- **To draw a finished year again** (for example after changing the chart
  list): delete its folder in `charts/` on GitHub, then Actions > Nightly
  stats > Run workflow.
- **Two day-of-the-week charts** (Lee, 8 Nov 2026), on the website and in
  the report:
  - *Call-outs by day of the week*: each call-out counts once, however many
    teams went. From the workbook's export.
  - *Days with a call-out*: how many Saturdays (and so on) had at least one
    call-out. A day counts once, however many call-outs or teams. This is
    what the 2025 report showed (it added up to 301). Worked out each night
    in `build_stats.py` from the Callouts sheet's Date column, so it starts
    in 2026. Kept in `archive/` like the other breakdowns.
- Report mode is not counted in GoatCounter.
- Only totals are drawn, the same as the website shows.

## Page layout on phone, tablet and laptop (added 26 Dec 2026)

- **Jump buttons** (Top, Months, Teams, Causes, Map) stay at the top while
  you scroll, and mark the part of the page you are in.
- **"Last updated"** is under the title. If the figures are more than a day
  old, the page says so. The job runs every 2 hours, so that means it has
  stopped: check GitHub > Actions, and the OneDrive key.
- **Phone:** the big number boxes sit two by two, and the monthly table says
  "Swipe the table sideways" when it does not fit.
- **Tablet and laptop:** charts are packed closely, so a short one leaves no
  blank space beside a tall one. `packCards()` in `site/index.html` does this,
  so the order on screen can differ slightly from the order in the code.
- **Pop-up box on a chart:** tap a bar to open it. Tap it again, tap anywhere
  else, or scroll to close it.
- Report mode (`?report=YEAR`) is left alone, so the annual report pictures
  are not changed.

## "What's new" box (added 27 Dec 2026)

- Tells visitors what changed on the page, when, and who by. The list is in
  `site/changes.js`, newest first. **Add a block there with every change that
  visitors will notice.**
- Opens by itself once per visitor for each new change, for 30 days after its
  date. "See what has changed on this page" in "About these figures" opens the
  full list at any time.
- It is for changes to the page, not to the figures.
- What a visitor has seen is remembered on their own device only.

## Save a chart as a picture (added 10 Nov 2026)

Every chart on the dashboard has a small **Save PNG** button in its top
right corner, so a visitor can save just one chart.

- **Which charts:** every chart card. Not the map (its tiles belong to
  OpenTopoMap and cannot always be saved) and not the monthly figures table
  (Lee, 10 Nov 2026). The button hides itself on a card that says
  "Not recorded".
- **What the picture shows:** the chart as it is on screen (same year, month
  or measure picked), with its title, note and key, always in light colours
  on white so it prints and pastes well. Breakdown charts get a key saying
  which year and months are red and what the black line is.
- **Small footer** on every picture: "LDSAMRA · ldsamra.org.uk · Figures
  updated <date>", so a chart shared on its own still says where it came
  from and how up to date it is.
- **File name:** for example `ldsamra-root-cause-2026.png`.
- Made in the visitor's own browser. Nothing is sent anywhere.
- The code is in `site/index.html`, under "save one chart as a picture".
- Report mode (`?report=YEAR`) has no buttons, so the annual report
  pictures are not changed.

## A new year

The workbook's export sheets follow the yellow year cell on the Summary sheet
(B4). Each January:

1. Finish December's entries and team hours, and build the annual report.
2. Change B4 to the new year. Until then, the new year's call-outs are not
   counted on the dashboard, and a red box at the top says the figures are
   not final (the nightly log also warns). The box gives the number of team
   reports marked "Not in MREW" on Deployments for the old year, the teams
   they are from, and the "Exported on" date from MREW import. Reports marked
   Deleted from MREW are left out. It all updates from the workbook.

Nothing is lost when B4 moves on. Every finished year is saved by the nightly
job in `archive/<year>.json` (totals and map dots only, the same as the
website shows) and used whenever the workbook no longer has it. While the
workbook still has a year, the workbook wins and the saved copy is updated,
so late corrections are kept. To correct a year after B4 has moved on, set
B4 back to that year for one night, or edit its archive file.

## Files

| Path | What it is |
|---|---|
| `site/index.html` | The dashboard. Reads `data/stats.json` and `data/callouts.json`. Same look as the Wasdale stats page. Includes the Save PNG buttons. |
| `tools/build_stats.py` | The nightly script. Reads the workbook and writes the two JSON files. Prints counts only. |
| `tools/osgrid.py` | Turns OS grid references into map positions. Works offline. |
| `.github/workflows/nightly.yml` | The job. Every 2 hours at about 23 minutes past (GitHub can start it up to an hour late). Also runs by hand, or when files change. To go back to nightly, set the cron line to `"23 2 * * *"`. |
| `archive/` | Finished years, saved by the nightly job. Totals and map dots only. |
| `site/changes.js` | The "What's new" list: date, who and what. |
| `site/report-charts.js` | The list of charts for the annual report, in order. |
| `tools/make_charts.py` | The nightly step that saves the report charts as pictures. |
| `charts/` | Report charts for finished years, saved by the nightly job. |

Test without OneDrive, from the workbook's CSV exports:

```
python tools/build_stats.py --totals Totals.csv --details Details.csv
```

## The OneDrive key

The job reads OneDrive with **rclone**. Its settings file (with the key in it)
is saved as a GitHub secret called `RCLONE_CONFIG`. The remote inside it must
be called `onedrive`.

The key can read the whole of Lee's OneDrive, not just the one folder. It is
only ever used to fetch the workbook. Move to an LDSAMRA account when their
IT is sorted: make a new key, replace the secret, and update the `WORKBOOK`
path at the top of the workflow if the folder name changes.

### Renewing the key

Microsoft refresh tokens last 90 days, and the job does not save the
refreshed one, so the key lapses about 90 days after it was last made.
**Renew it every 2 months.** Made 1 Nov 2026, so first renewal by about
20 Dec 2026, then about every 2 months after each renewal. If it does lapse,
the nightly job fails and GitHub emails Lee. On the laptop:

1. Open the rclone folder, click the address bar, type `cmd`, press Enter.
2. Type `rclone config reconnect onedrive:` and press Enter. Sign in when the
   browser opens.
3. Type `rclone config file` and press Enter. Open that file in Notepad and
   copy everything.
4. GitHub > LDSAMRA-Dashboard > Settings > Secrets and variables > Actions >
   `RCLONE_CONFIG` > Update. Paste, then Update secret.
5. Actions tab > Nightly stats > Run workflow.

## Visitor numbers

The page counts visits with GoatCounter (free, no cookies, no personal data).
See them at https://ldsamra.goatcounter.com (Lee's login). Visits from
browsers with ad blockers may not be counted.

## Rules

- Never put the key, or any secret, in a file here.
- Never commit the workbook or any CSV export. `.gitignore` blocks `.xlsx`.
- No names, notes, police references or per-person casualty details anywhere
  in this repository or on the website.
- The Actions log is public: print counts only.

## Working with Lee (for a new Claude chat)

- Lee is dyslexic: plain words, short steps, British English.
- Spell instructions out in full every time.
- New to GitHub: every change ends with GitHub Desktop - a **Summary** line
  and a short **Description**, then **Commit**, then **Push origin**.
- Lee keeps to-dos in Google Tasks. When a job is agreed for later, end the
  reply with one line: "Add to Google Tasks: [short task name]".
