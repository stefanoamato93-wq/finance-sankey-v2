# Personal Finance v2 (reads Firebase)

Version 2 of the Personal Finance Sankey. Same pages and charts as v1
(`finance-sankey-web`, which keeps running untouched), but the data moves from the
Google Sheet to **Firebase** (Google sign-in + Firestore). Build plan and phase
status: `Personal Finance\finance-v2-plan\PLAN.md`.

**Live:** https://stefanoamato93-wq.github.io/finance-sankey-v2/

## v2 status and what differs from v1

| Phase | State |
|---|---|
| 0 Firebase project `finance-stefano` (Auth Google, Firestore eur3, Spark plan) | done 24 Oct 2026 |
| 1 Skeleton + Google sign-in (this repo) | done 24 Oct 2026 |
| 2 Import from sheet | done 24 Oct 2026 |
| 3 Read Firestore instead of the sheet | done 24 Oct 2026 |
| 4 Expense tracker v2 writes Firestore (repo `expense-tracker-v2`) | built 25 Oct 2026 |
| 5 Cutover: **Data â†’ Switch to Firebase for good** (`fsCutover()`: last import, then `meta/settings.cutover=true`; the sheet stays online as a backup, untouched) | button added 25 Oct 2026 |
| 6 Live prices without the sheet (below) | done 25 Oct 2026 |
| 8 FIRE page, Monte Carlo (below) | done 25 Oct 2026 |

### Versions and changes 1-9 Nov 2026 (v2.20 - v2.65)
Every push bumps `APP_VER` in `index.html` by 0.01; the version shows under the account icon.
Update this README in the same commit as each change. `git log` has the one-line history.
- **Self-update (v2.36):** reloads when a newer version is live (on open and on return).
- **Data (v2.51):** full Firestore read when the offline copy has fewer months than before.
- **Plan page:**
  - OK / NOT OK box for this year, flags for other years, settings under the table (v2.21, v2.34).
  - Total target per year = FIRE minimum save unless overridden (override tag + undo); spare / cut
    worked out against it (v2.22-v2.26). Buffer in â‚¬ next to safe and total rates (v2.45).
  - This year's column = actual so far + plan, same data as Trends per label (v2.37-v2.39).
  - Highlight changes = next 12M plan vs last 12M, up or down, income too (v2.32-v2.33).
  - Phone: Month / Year switch, one value column (Act/Plan or Year), 12M avg last, tap a plan
    number to edit in a keypad sheet, extra tools behind ... (v2.28-v2.31, v2.54-v2.55).
  - **This-month tick (v2.65):** the white tick = where each label should be by today, from how
    its money was spread over the month in the last 12 months (needs are front-loaded). Fewer than
    3 months with money -> falls back to day / days in month. Group and total rows weight each
    label's % by its plan. Green / yellow / red are judged against the tick. Hover shows â‚¬ and %.
  - **Î” since the 1st (v2.66):** on the first open of a month (after the cloud plan settles) the
    plan is copied into `PLAN.base` = {mi, at, m:{"k|g|l|d":{mi:value}}}, months from that month on;
    it is saved with the plan in Firestore. Each plan cell shows a small â–²/â–¼ change vs that copy
    (green = better savings: income up or expenses down; red = worse). Rows deleted or renamed
    count in their label / group / total sums. A chip shows this year's savings change. The
    **Î” since <day>** pill turns it on / off (localStorage `fs2-plan-delta-v1`).
    **Î” start from archiveâ€¦** (behind â‹¯) reads an Archive file made earlier this month
    (`window.FS2_SNAP.plan`) and makes it the baseline; a plan from another month is refused.
  - Look (v2.66): one rounded table card sized to the table, row lines only, no category colour
    bars, soft year tint instead of violet, pill buttons, + and row tools show on hover (laptop).
    Laptop tools: Î”, Undo and â‹¯; Fold/Expand/Collapse/actual/Highlight/archive sit behind â‹¯.
  - Savings targets: "so far" counts this month as the bigger of actual or plan (v2.52).
  - SALARY RISE counts as safe income everywhere (v2.57).
- **Trends page:**
  - Bars stack by labels / details like R12M when an entry is picked (v2.47); a tapped month
    opens its own detail, plan for planned months (v2.48).
  - Exclude checklist for labels, categories and details (v2.58).
  - **&#8634; Reset** pill next to Exclude (v3.56): back to the standard view (all years,
    Overview, R12M and FIRE off, From / To cleared, nothing excluded).
  - **Range (v2.59-v2.64):** tapping a year shows only that year, Jan-Dec (or to the last month
    with data). **From / To** = year + month drop-downs, shared by month bars and R12M and kept
    when R12M is switched on or off. Max 144 months: if wider, To stays and From moves up.
    â€¹ â€º move the range by one month. In R12M each point still sums its full 12 months.
    Month names on the x-axis, thinned on wide ranges (year under Jan); savings % labels thin
    out the same way, last month always labelled (v2.61). The old 12M..144M width box is gone.
- **v2.67 (phone Plan):** this month's Î” shows inside the Act / Plan cell (the phone month view of
  this month has no separate plan column); the Î” pill stays visible outside â‹¯; the edit sheet
  slides up only when it opens (it re-ran its slide-up on every key and looked like it blinked).
- **v2.68 (phone Plan):** the tool chips are gone from the phone toolbar. One **âš™ Options** button
  opens a bottom sheet (`planOptsHtml()`, state `planOpts`) with big tap rows: Î” since <day> (with
  the savings change), Î” start from archive, Highlight changes, <month> actual, Expand all,
  Collapse all, Undo; under them the Savings targets and Forecast settings boxes. On the phone
  those two boxes no longer sit under the table. The laptop layout is unchanged.
- **v2.69 Î” month / Î” year:** besides `PLAN.base` (month start) the plan keeps `PLAN.baseY` =
  {y, at, m}, made on the first open of a year from that month's copy (so = plan of 1 Jan). The
  plan only changes inside the app, so the first open of a month / year IS the plan of the 1st:
  no archive needed (the archive button stays for a one-off fix). 2026 has no Jan copy: its year
  start is the November one. Mode `planDlM` ('m' / 'y' / '' off, localStorage `fs2-plan-dmode-v1`);
  laptop pills **Î” month** / **Î” year** (tap the active one = off), phone: two rows in Options.
- **v2.70 Î” on the stock vests (RSU):** the RSU line is computed, so each start copy also keeps
  `px` (AMZN EUR close before the 1st, `amznMonthBase`) and `rsu` {l: vests, n: part kept}.
  `planBaseRsu()` rebuilds the start RSU per month and the line, Work income and Savings show
  its â–²/â–¼. Copies made before v2.70 get `px` = close before 1 Nov and the vests as they are now
  (so the Î” is the price move); "Î” start from archive..." also takes the vests from the archive.
- **Compare:** opens as T12M a year ago -> T12M now, Expenses waterfall, Avg/m on (v2.42-v2.43);
  delta and % go from the first period to the second (v2.41, v2.44); â‡† swap button (v2.56);
  this month counted with mixMonth() when the Plan pill is on (v2.40).
- **Query:** Download Excel (.xlsx) of the current view (v2.28); bulk Set value for ticked rows
  with undo, and a Depreciations editor per object (v2.46).
- **Net Worth:** Next vests chip = future AMZN vests x live price x stock kept after tax (v2.49-v2.50).
  Years of Life Paid shows the current value next to the title (v2.53).
- **Auto rows:** month-end rows in whole euros; depreciation stops at 0; TFRTaxes takes the date of
  the newest TFR entry (1 Nov, v2.35).

### Edit a transaction, phone layout, account menu (27 Oct 2026)
- **Query â†’ Transactions: tap a row to edit it.** A box shows date, value, account, label,
  detail, type, group and category 2 (each with suggestions from the data). **Save** writes only
  that row (`FS2Data.putTx`, one `tx.<id>` field like expense-tracker-v2; a new month moves it
  with `moveTx`); **Delete** removes it (`delTx`). A new label / detail copies type, group,
  category 2 and the hidden columns (asset class, variable, liquidity, ...) from the newest row
  with the same label + detail (Net Worth columns: only from a row of the SAME account, worked out at
  Save; fix 27 Oct 2026 after DEBTS/Nico moved into Cash). Works after the cutover only, like Month-end. Code:
  `qEditFind()` (finds the row in `FS_MONTHS` by day, account, label, detail, value),
  `qEditTemplate()`, `qEditOpen()`.
- **Bulk delete (Query, Transactions):** Select, tick rows (or Tick shown), Delete. Safety: at most
  100 rows and never over 5 % of all rows per delete (no select-all), layer 1 = confirm with count,
  total and months, layer 2 = type DELETE <count> exactly; the rows are kept on this device and
  Undo last delete writes them back. Code: qBulkDelete(), qBulkUndoRun(). One-off repair
- **Automatic monthly rows (28 Oct 2026, after the cutover):** each open, for every month from the
  cutover month to today, `autoRows()` / `autoRowsPlan()` add (1) on the 1st a copy of every
  Depreciation row of the month before (car -50, iPhone -20, Apple Watch -10, iPad -10, ...),
  unless the month has one for that object; `settings.depMonth` marks months done, so an edited or
  deleted row stays so and the next months copy the change; (2) TFRTaxes = -15 % of the TFR added
  that month (ACCOUNT TFR, DETAIL TFR, value > 0), whole euros, dated like the TFR row, one row
  `tfrt<hash>` topping up any TFRTaxes already there; `settings.autoTfr[month]` = TFR sum used, so it
  is redone only when that month's TFR changes. Rechecks every 15 s while open.

  fixDetailAccts() puts CREDITS / DEBTS rows back in their account holding.
- **Trends shows the plan for the rest of this year** (Plan pill off): real Jan..this month + Plan page
  months to Dec, tagged +Plan, so 2026 matches the Plan page outlook. The to-the-day last-year bar is
  left out in the year view then (it would compare a full-year outlook with a part year).
- **This month = the bigger of real so far and plan, per category** (mixMonth(), Plan outlook, Trends with
  and without the Plan pill): a planned spend not yet paid still counts, so a plan edit for this month
  moves the outlook; the Plan box so far stays real only.
- **Tabs on phones:** short names (Worth, Cash, Trends, Compare, Years, Query, Plan, FIRE),
  natural widths, never cut or overlapping; the bar scrolls sideways only on a very narrow
  screen and keeps the open tab in view. The **Savings** tab is now called **Trends**
  (hash stays `#savings`).
- **Account button** (round icon, top right): email, uid, Copy uid, database state and Sign
  out live in its menu instead of the header line.
- **FIRE wording:** hero = **Minimum save X** vs **Your plan Y**, "of income, today â†’ FIRE age".
  Both are ONE average over every month from today to the FIRE month (income + pension âˆ’
  spending, one-offs left out), not a yearly figure. Dropped "100 dice rolls, not a promise",
  shorter fact labels and chart note; parameter hints are hidden on phones.
- **Plan on phones:** narrower name column and cells, tool buttons wrap under the message, the
  savings-targets and vest tables scroll inside their box instead of running over the page.
- Check: `_verify_mobile.py` (untracked, headless Edge, fake Firebase): tabs, account menu,
  edit / move / delete, FIRE text, nothing wider than the screen.

### Monthly archive (25 Oct 2026)
- **Archive** button in the header (next to Data): downloads `finance-v2-archive_YYYY-MM-DD_HHMM.html`,
  one file with this page's code and today's data inside (every month, settings incl. FIRE and
  forecast, the plan, today's live prices). Open it any time later in a browser: no sign-in, no
  internet, the app exactly as it was. `archBoot()` runs first in the file: the clock is set back
  to the archive moment (so "this month", the plan start and the FIRE ages are as they were),
  storage is private to the file, prices are frozen, and the data layer is read-only (edits work
  on screen but are never saved; nothing reaches Firebase or the sheet). A yellow banner says
  "Archive of <date> Â· read-only".
- The button turns yellow, **"Archive (due)"**, when no archive was taken this calendar month
  (`settings.archiveAt`, shared by phone and laptop). Keep the files in a folder of your choice.
- Code: `archHtml()` (page source + snapshot), `archBoot()`, `archDownload()`. Check:
  `_verify_archive.py` (untracked, 2 headless Edge runs: build an archive, then open it alone).
### FIRE page (Monte Carlo, 25 Oct 2026)
Tab **FIRE** after Plan. Question: if I stop working at the FIRE age, does the money last to
the target age? Handoff and design: `finance-v2-plan\PLAN-fire.md`. Runs on its own in the
browser: it reads only Firebase data (net worth, plan, forecast settings), never the sheet.

- **Savings % at the top** (`fireSaveNeed`): the savings rate to keep until FIRE so that no more
  than 100 % âˆ’ target (10 %) of the scenarios are broke before the check age (90, setting
  "Savings check age"). Savings rate = (income + pension âˆ’ spending) Ã· (income + pension) over
  the months before FIRE, one-offs left out; only the spending before FIRE moves (binary search),
  spending after FIRE and the dice stay. Shown next to the plan's own rate (green = enough).
- **Hero:** success rate (share of the 100 scenarios never broke before the target age), net
  worth today, gain share today, median at FIRE age, the Avg line (every year at the mean), the
  earliest FIRE age that reaches the target (`fireSolveAge`), state pension a month.
- **Chart (log scale, like the sheet):** your real month-end net worth so far (white), all 100
  scenarios (one colour each), median (thick green), Avg line (dashed), the followed scenario
  (thick yellow). Markers Today / FIRE / Pension, x axis = year (age). Values â‰¤ â‚¬ 10K sit on the
  bottom line. "Real â‚¬" (default, today's money) or nominal. Hover / touch = month, age,
  P10 / median / P90 (or the actual value in the past).
- **Follow one scenario:** pick 1 of the 100 (list sorted worst â†’ best, or Worst / Median /
  Best). Table per year (`fireTrace`, same steps as the engine): return, start, growth, work
  income, pension + passion, expenses, tax on sales, end, gain share.
- **Cards:** broke before 60 / 70 / 80 / 90 / 100, success if you stop today, and in 1 year.
- **All 100 scenarios** table (folded, sortable, tap a row to follow it).
- **Parameters** (folded groups that stay open after an edit, saved on every change, 300 ms
  debounce, to `meta/settings.firej` v2 + `fs2-fire-v1`): birth month (1993-01), FIRE age 45,
  target age 100; start net worth = the Net Worth page (read-only), gain share today (blank =
  from your entries); **mean return = the yield in Forecast settings (Plan page, 8 %), read-only**;
  spread 20 %, floor âˆ’80 %, cap +80 % (as the sheet),
  Normal or fat tails, dice number (seed, "New dice"), "Bad first 5 years", spread by age;
  **income growth = the salary rise in Forecast settings**, read-only; passion income + end age, **state pension from 72 = 60 % of
  today's monthly salary** (BASE in the plan this month, or a typed salary), grown with
  inflation from today, paid even if you stop working early; spending after FIRE 100 %,
  one-offs (year + EUR in January; negative = money in); tax 26 % on the gain share of what is
  sold (max 60 %); success target 90 %. Always 100 scenarios. Inflation from Forecast settings.
- **Engine rules** (pure functions, `fireInputs` â†’ `fireReturns` â†’ `fireRun` â†’ `fireStats`):
  start = Net Worth page value + the tax on its gains (gross), cost base = gross Ã— (1 âˆ’ gain
  share today). The gain share then rises by itself as the money grows (savings add cost base,
  growth adds gain). To the plan end the incomes / expenses are the forecast's (`fcForecast`);
  after it the plan's last year as a monthly average, income Ã— (1+growth) and expenses Ã—
  (1+inflation) each January. From the FIRE month: no work income, expenses Ã— the after-FIRE
  factor, passion income. One random yearly return per scenario and year (mulberry32 +
  Boxâ€“Muller), monthly factor (1+R)^(1/12). Savings are invested; a shortfall is sold grossed
  up for 26 % Ã— the gain share. Net worth â‰¤ 0 = broke. Shown values = net worth âˆ’ 26 % of its
  open gains (same as the Net Worth page).
- **Check vs the sheet (step 9):** sheet-like inputs gave a mean net worth at 45 of about
  â‚¬ 1,9â€“2,0M vs the sheet's "FU average" â‚¬ 2,29M, and 80â€“84 % success vs about 96 %. Expected
  gap: other dice, monthly steps, and the sheet's â‚¬ 7.089 / â‚¬ 3.709 are "at horizon" amounts.
- Tests: `finance-v2-plan\tools\test_fire.js` (20 Node tests incl. the year-by-year trace
  matching the engine) and `_verify_fire.py` (headless Edge, untracked).
- Removed after Stefano's review (25 Oct 2026): returns heat strip, coloured cards, 500 / 1000
  scenarios, safe withdrawal rate, start net worth override, pension typed in EUR with a
  min-years rule.

### Plan view to 2030 (forecast step 7, 25 Oct 2026)
- **Plan** pill next to K (Cash Flow, Savings, Compare, Years Paid): adds the planned months
  from next month to Dec of the plan's last year. The current month stays real.
- `planToData()` turns the plan rows into DATA / DETAIL rows: incomes and expenses as typed,
  RSU vests as income leaf `STOCKS`, `SALARY RISE` (Work income), `INFLATION` (group Other).
  `pvApply()` swaps them in for months â‰¥ `META.planFromMi`; `PV_REAL` keeps the real data,
  which is what the cache stores. Off (default) = every page exactly as before.
- Savings page with the Plan pill: the **current month is the plan too** (`pvSavData()`, Savings
  only; the month view tags it "Plan", shows its savings % points like any whole month, the tooltip
  says "(plan)", and drops the to-the-day bar next to it). Other pages keep
  the current month real.
- **"Puoi ancora spendere" box (v4.07, 24 Dec 2026):** right under the OK / NOT OK line of the
  Plan (phone and computer), a box that opens and closes (closed by default, state kept in
  `fs2-left-open-v1`). Headline = this month's expense plan minus actual so far, summed per
  label with each label floored at 0 (an over label does not eat the others, same as the
  month counting max(actual, plan) per label). Inflation is left out (plan only). Inside:
  one line per detail with money left or spent past plan (detail, label, left, actual / plan).
  v4.08: left, actual and "/ plan" are three aligned columns, every value on one row.
  v4.10: fixed garbled characters (e.g. 'Â·', 'â‚¬', 'âœ•') across the app; the Shares held box shows ·, € and the ✕ remove button again.
  v4.11: Plan page (computer): a 'Months' button next to Expand / Collapse in the top-left cell opens or folds the months of every year at once (▸ Months = all closed, ◂ Months = some open).
  v4.12: Plan table: a ▲/▼ change under a number takes no height, so the main number stays on the same line as the cells without a change.
  v4.13: fix of v4.12 (the change spilled into the next row on short rows): cells with a change get an empty spacer above the number as tall as the change, so the number stays centred and the change stays inside its row.
  v4.14: replaces the v4.13 spacer (rows had two heights, 58 vs 36 px): the change takes no height again and, while any change is shown, every Plan body row is 48 px, so all rows match and the change fits inside its row.
  v4.15: Plan (computer): numbers you can type in (input boxes) now line up on the right with the computed numbers (the box's 4px padding + 1px border is pulled out with a -5px margin). Phone unchanged.
  v4.16: Plan (phone): in the Act / Plan cell the ▲/▼ change now takes its own line between the number and the bar (before it took no height and the bar covered it). Rows stay 48 px. Computer unchanged.
  v4.09: the headline also shows "X €/giorno · N giorni" = left / days left in the month
  (today included); hidden when nothing is left.
  Over budget: a red chip "Oltre budget +Y · N voci" in the closed box, red border, over
  details listed first (worst first), then the rest biggest to smallest. With nothing left
  the headline says "Budget finito".
- **Plan width follows open columns (v4.06, 20 Dec 2026):** on the computer the Plan card is
  `width:fit-content`: 940px when all years are closed, wider as months open, up to the window
  width (then it scrolls). A ResizeObserver keeps the title bar (Avg/m, K) the same width.
- **Plan full window on the computer (v4.05, 20 Dec 2026):** on screens wider than 680px the Plan
  title bar and table drop the 940px cap and fill the window width; the table box is as tall as
  the window (100vh - 250px) instead of 74vh. Phone layout unchanged.
- **AMAZON account merged into CREDITS (v4.04, 20 Dec 2026):** the 44 old AMAZON rows were
  moved in Firestore to account CREDITS (acd/c3 CREDITS, ac 6, ILLIQUID, 3_HARD), with
  `acdf` = `Amazon` and transfer detail `T` -> `Amazon`. Their expenses and incomes keep
  label/detail, so Cash Flow and Sankey still count them (e.g. Technology paid from credits).
  The CREDITS / DEBTS drill-down line is now `acdf` when set, else `Amazon` for an EXPENSES
  row on CREDITS, else DETAIL. New Amazon top-ups in the tracker: use detail `Amazon`.
  Backup of the old rows: `Personal Finance\backups\amazon-rows-before-credits_2026-12-20_0945.json`.
- **Net Worth chart Yearly view (v4.03, 20 Dec 2026):** a `Y` button next to `%` and the
  dates icon switches the chart between months and years (saved per device, key
  `fs2-nwyear-v1`). Net worth line: one point per year end (Dec), plus the first month of the
  window, today and the window's last month; forecast and money-put-in lines follow. `%` chart:
  one point per year; the line is the return on invested at year end, the bars become
  "Yearly %" = sum of that year's month gains / (value at the year's start + money put in
  that year); the current year uses the "This year" chip. Dec points are labelled with the year.
- **Cash Flow Custom period (v4.02, 12 Dec 2026):** the period menu has `Custom`. Dragging ONE
  handle of the range bar (in any mode) switches to Custom and moves only that end (if both
  handles sit on one month, the drag direction picks the end). In Custom the band keeps its
  width and slides, a tap on the track moves it to end there, and Year / Month move its end.
  Sankey sizing uses the reference of the same length (1 month = Month, up to 12 = T12M,
  longer = All time). The period line under the bar (`#periodLabel`) is gone; the month
  labels above the bar show the range.
- **Query dates on phone (v4.00, 12 Dec 2026):** the Year and Month menus sit in their own
  pill group `#qYM`, next to the presets `#qPresets`. On phone (<=680px) each group fills one
  full row, so the presets and Year | Month never run past the screen edge.
- **Edit transaction lists on phone (v4.00, 12 Dec 2026):** iOS shows a `<datalist>` only as
  keyboard hints. On touch (`hover:none`) `txPickWire()` drops the `list` attribute and gives
  each list box (Account, Label, Detail, Type, Group, Category 2, Asset, Transfer to, Its asset)
  its own list `.txpick` on tap: all values, filtered while typing; Detail shows only the details
  of the Label in the box. Tap = fill the box (fires input + change). Laptop keeps the datalist. v4.01: the list opens scrolled to the value already in the box.
- **Net Worth privacy eye (v3.99, 11 Dec 2026):** a line eye icon next to "Net worth" in the
  hero card blurs ONLY the hero number (`.big.blur`, CSS blur). Tap again to show it. Saved per
  browser in `fs2-nwpriv-v1`. Chart, chips and tables are not touched.
- **Cash Flow current month = end-of-month plan (v3.98, 11 Dec 2026, always, pill or not):**
  when the period includes the month in progress, the Sankey, the cards, the detail panel and
  its trend use `cfSrc()`: per label the bigger of actual so far and plan (`mixMonth()` /
  `mixDetail()`, same rule as Plan and Trends). Past months stay actual. The period label adds
  "Â· <month> as plan (end of month)".
- Marks: Savings bars faded + "Plan" / "+Plan"; Compare pickers "(plan)" and a "Â· Plan" column
  header; Cash Flow period label "Â· Plan from â€¦"; Years Paid = forecast net worth / T12M
  expenses, dashed after Now. Saved per browser (`fs2-planview-v1`).
- Plan menu extras: "Add an extra once a yearâ€¦" (+amount on one month every year),
  HOLIDAYS planned as one row, Salary rise % (BASE + TFR) in Forecast settings.
- Plan page **"Oct 26 actual"** column (after Last 12M): this month's actual so far / plan
  per row, group and total (`planActual()`, real data only). Bar = actual / plan, white tick =
  today's pace; expenses green under pace, amber past it, red over plan; income blue.
  Hide / show button in the tools row (`fs2-plan-month-v1`).
- Plan page **"2026 targets"** box (top): safe savings target (20 % default) and total
  savings target (0 = none), saved as `forecastj.tSafe / tTot`. Bars for safe and total
  savings: fill = year outlook (actual Jan..this month + plan for the rest), white tick =
  target, dot = actual so far. "On / off track: X spare (or spend X less) by Dec, Y a month".
  Table per year to the plan end (`ytYears()`), rates green at or above target, red below.
  Each year has its own safe / total target (`forecastj.tYears[YYYY] = {s, t}`, edited in its
  row; grey dashed = the default), plus "Spare / cut" = safe income Ã— (1 âˆ’ target) âˆ’ expenses.

### Live prices, gains and tax (phase 6, no Google Sheet)
- **Shares held** box under the Net Worth tables: account, asset, ISIN, shares (decimals
  allowed), price. Edit and **Save**; stored in `meta/settings.holdingsj`. Seeded once with
  the sheet's LIST tab (`HOLD_SEED`). Account / asset must match your entries (DEGIRO / VWCE).
- **Prices:** onvista.de public API, `GET api.onvista.de/api/v1/instruments/{FUND|STOCK}/ISIN:<isin>/snapshot`
  (no key, CORS open, read-only). `pxPick()` takes the Xetra EUR quote, else the first EUR
  quote. A stock answers on STOCK, an ETF on FUND; `priceOf()` tries both. A failed price
  leaves that holding at its value from your data. Refreshed every 5 min.
- **Gains** (`nwGains()`), per VARIABLE holding, V = live value or its balance:
  all time = V âˆ’ money put in (all rows except APPRECIATION); this month / this year =
  V âˆ’ balance before the period âˆ’ money put in during it. Checked 25 Oct 2026 against the
  sheet's NETWORTH table: same to the cent. Rows carry `inflow` next to `flows` for this.
- **CAPGAIN** (tax on gains) = 26 % (`TAX_RATE`, conservative, Stefano's choice) of each
  variable holding's positive all-time gain. Replaces the sheet's CAPITALGAIN value.
- No GOOGLEFINANCE / gviz call is made any more for prices. Test: `py _verify_v2_live.py`.

### Where the data comes from (phases 2-3)
- **Firestore** `users/{uid}/months/{YYYY-MM}` = `{txj:"<JSON of {id:Tx}>", n, updatedAt, source}`,
  one doc per month (106 docs, biggest ~50 KB). The rows are ONE JSON string, not a map:
  a map indexes every field of every row and the first import failed with "Transaction too
  big" (25 Oct 2026). Imports commit in batches of up to 3,000 rows. Rows saved by
  expense-tracker-v2 sit next to it as `tx.<id>` fields, deletes as `del.<id>`; `data.js`
  reads `txj + tx âˆ’ del`. Tx short keys: `d` date, `a` ACCOUNT, `v` VALUE, `l` LABEL,
  `dt` DETAIL, `acd` ASSETCLASSDETAILS, `ac` ASSETCLASS, `var`, `liq`, `ty` TYPE, `av`
  AVAILABLE, `c1`/`c2`/`c3` CATEGORY1-3, `acdf` ASSETCLASSDETAILSFORM, `o` row order in the
  month, `live:true` on the CAPGAIN / ApprecTaxes row.
- **Read path:** `fsFetch()` merges the months already in the Firestore offline cache (free)
  with the months changed on the server since the newest `updatedAt` seen (one "changed
  since" query: a warm open costs ~1 read). Once a week it re-reads all months
  (`fs2-fsfull-v1`). It then rebuilds the DB tab as CSV text (`fsCSV()`, same 21 column
  names) so `aggregate()`, `parseTx()` and every page are unchanged. `fetchDB()`,
  `bootCheck()` and `fetchTx()` now call it (fingerprint prefix `X:`); the Query page uses
  the same months (no second read). The old sheet readers stay in the file
  (`bootCheckSheet`, `fetchTxSheet`, `fetchSlim`, `fetchFull`) for the test shim only.
- **Live updates (25 Oct 2026):** after boot, `fsWatch()` opens a Firestore listener on the
  **recent months** (doc id >= 2 months back, `D.watchChanges(fromYm, cb)`, the same way
  expense-tracker-v2 watches). Each snapshot hands over those months' rows; a month whose rows
  changed gets `rev + 1` (part of the fingerprint) and `takeDB(fsAnswer())` redraws every page,
  Query included. Works across devices and across tabs (pending writes of another tab count;
  server timestamps read as estimates). Hidden tab or range-bar drag: the redraw waits.
  Older months still arrive with the 10-minute poll. Cost: ~3 reads when it opens, then 1 per
  change. (A first try that listened on `updatedAt > newest` never fired for tab-to-tab
  changes, because those first arrive as pending writes without a server time.)
- **Import (sheet is still the truth):** `fsImport()` reads the DB tab as **gviz JSON**, not
  CSV, because the CSV export rounds VALUE to whole euros (10 rows carry cents). Skips the
  sheet's blank formula rows (year 1899 / #N/A). Deterministic ids (hash of
  month | row in month | account | value | label | detail); a month is rewritten only when its
  content hash changed (`meta/settings.importHash`), as a full overwrite. Runs by itself on the
  very first open (empty Firebase) and in the background when the last import is older than
  12 h; **Data** button in the header opens the panel with the source, the last import report
  and **Import from sheet now**. Disabled for good once `meta/settings.cutover` is `true`.
- **Live prices:** unchanged, still read from the sheet (`LIST`, `NETWORTH`) until phase 6.
- **Plan page:** saved locally (instant) and to `users/{uid}/plan/current` (debounced 800 ms),
  so phone and laptop share it. `planCloud()` after boot: newer cloud plan wins; newer local
  edits are pushed up; a fresh auto-seeded plan never overwrites the cloud; first time, v1's
  plan in the same browser (`finance-sankey-plan-v1`) is copied (v1 untouched).
- **Parity (24 Oct 2026):** Net Worth, Savings, Compare and Years Paid show the same text as
  v1; yearly income / expenses match to the cent. Two known, intended differences: v1's
  Cash Flow year list has a stray "1899" (from the blank rows, v2 drops it) and the Query
  all-time total can differ by â‚¬1 (v1 rounds each row, v2 keeps cents). Report:
  `finance-v2-plan\reports\import-2026-10-24.md`. Check: `_verify_v2_parity.py` (untracked).

- **Sign-in gate:** `#gate` covers the page until Firebase reports a signed-in user,
  then `FS2.start()` runs v1's `boot()`. Popup sign-in; falls back to a full-page
  redirect where popups are refused. The header shows the email, the **uid** (with Copy,
  needed once for the Firestore rules) and **Database: OK / locked**.
- **Data layer `data.js`** (ES module): the only file that calls Firebase. Interface:
  `signIn, signOut, onUser, loadMonths(sinceMs), loadCachedMonths(), writeMonths(map),
  loadPlan, savePlan, getSettings, setSettings, checkAccess`, also on `window.FS2Data`. Firestore is opened
  with the persistent multi-tab offline cache. SDK pinned in one constant (`SDK`,
  Firebase JS **13.1.0**).
- **`firebase-config.js`**: the web config. Not a secret; security is Google sign-in plus
  the owner-uid rules (`finance-v2-plan\firestore.rules`). Since 25 Oct 2026 `authDomain` is
  `stefanoamato93-wq.github.io`: the Firebase sign-in helper (`/__/auth/handler`) is
  self-hosted on the root site (repo `stefanoamato93-wq.github.io`, folder
  `Kiro Playground\github-root-site`). With `finance-stefano.firebaseapp.com` phones failed
  the redirect sign-in with "missing initial state" (storage split between two sites).
- **Fake/test mode:** `?fake=1`, or `window.FS2_FAKE = {...same interface...}` set before
  the main script, skips the gate and data.js and boots at once (headless tests run from
  `file://`, where Firebase cannot load).
- **localStorage keys** use the `fs2-` prefix instead of `finance-sankey-` (e.g.
  `fs2-cache-v2`, `fs2-plan-v1`), so v1 and v2 can share the github.io origin without
  overwriting each other.
- **Icons (since v3.91):** `favicon.svg` (rounded deep-teal tile, three rising bars and a
  green up-trend arrow), `icon-192/512/180.png` = full-bleed version (art at 82%, maskable safe),
  rendered with headless Chrome by `Kiro Playground\_scratch\icons\make_icons.py`.
  The `<link>` tags carry `?v=3.91` so Chrome drops its cached tab icon; bump it on the next
  icon change. `manifest.webmanifest` ("Personal Finance").

The rest of this README is v1's, still accurate for the pages and charts (key names
now carry the `fs2-` prefix).

---

# Personal finance (v1 notes)

A single, self-contained web page that renders a money-flow **Sankey diagram**
and a detailed **assets & liabilities table** from a Google Sheet. No build step,
no dependencies, no data stored in this repo â€” it reads the sheet live in the
browser.

**v1 live:** https://stefanoamato93-wq.github.io/finance-sankey/

## Pages (one block per page, added 9 Oct 2026)
Title (**Personal Finance**, title case; section titles too), then a tab row with seven
pages. Only the page on screen is shown **and drawn**:

| Tab | Hash | Content |
|---|---|---|
| **Net Worth** | `#networth` | Hero card (net worth, `LIVE HH:MM`, trend sparkline, investment gains) + **Assets & Liabilities** tables (side by side on wide screens, stacked on phones, totals on top, collapsed by category). **By category / By account** switch above the tables (v3.43; pill toggle with a sliding green thumb since v3.45): By account groups the rows per account (total per account), each row inside names its category; liabilities stay in their own table; the choice is saved per device (`fs2-nwview-v1` in localStorage). Live rows (v3.46) end their grey line with the all-time gain: live value minus money put in (rows without APPRECIATION), e.g. `+12.345 (+18,2%)`, green/red; shares moved in from another account count as money put in. Investment gains cards (v3.53): count VARIABLE holdings plus any holding with an APPRECIATION row (e.g. Real Estate); the 26% CAPGAIN tax stays on VARIABLE holdings only. By category view (v3.49): a category holding such rows (e.g. Stocks, Pension Fund) shows its all-time % just left of its amount (v3.50; was next to the name) = sum of their gains / sum of money put in. Pension Fund rows, and since v3.51 (cache bumped to `fs2-cache-v4` in v3.52 so old snapshots without the `appr` flag are rebuilt) any holding with at least one APPRECIATION row (e.g. Real Estate), show the same all-time gain on their grey line and in their category % (v3.48): value minus money put in, so only gains booked as APPRECIATION count. The live line always stays on one line (v3.47): `nwFitLive()` shrinks its text from 11px down to 8px until it fits, also on window resize. Order (v3.44): assets groups high -> low by value, so negative groups (e.g. Amex Platinum) sit at the bottom; liabilities largest debt first. **Table | Area** switch (v3.60, own pill next to the grouping pill, saved in `fs2-nwmap-v1`): Area draws a treemap (`nwSquarify()`) of the assets only (no LIABILITIES, no negative groups), one rounded block per category, or per account when By account is on, so the same asset on two accounts is never shown twice. Groups under 0,3% of assets are joined into one grey 'Other' block (v3.63; 1% in v3.61, 3% before). Block size is the real value, with a floor of 0,8% of the area per block (v3.63, 2,5% in v3.62; v3.61 used value^0.6, which made 1% look like 10%), so small groups keep room for name, value and %; the numbers shown stay the real ones. Blocks use the site's dark cards tinted by `NW_MAP_HUE` (site green first) with a 3px gap, so sizes are close, not exact. Each block shows name, value, % of assets and (category view) the all-time gain %. Hover (laptop) shows a tooltip, a tap writes the details in the line under the map. Expand all / Collapse all are hidden in Area. |
| **Cash Flow** | `#cashflow` | Period controls, range bar, Income / Expenses / Savings / Safe savings cards, the money-flow **Sankey** and its detail panel. |
| **Savings** | `#savings` | **Cash Flow vs Savings** chart (see below); clicking a month in its month view opens the **Month detail** overlay. |
| **Compare** | `#compare` | **Period Comparison** with a drill-down **waterfall** of the changes (see below). |
| **Years Paid** | `#life` | **Years of Life Paid** (see below). |
| **Query** | `#query` | **Query** of past transactions, modelled on the sheet's QUERY tab (see below). |
| **Plan** | `#plan` | **Income & Expenses** plan: editable per group > label > detail, by month to Dec of the end year (default 2030), with stock vests, inflation and forecast settings (see below). |

- **Navigation:** desktop = a sticky tab row under the title (the Cash Flow controls
  stick right under it, `--tabsh`); phone (<=680px) = a fixed bottom tab bar with seven
  equal tabs (10.5px labels since the Plan tab was added), so the Cash Flow controls stick
  at the top as before. Tabs set the URL
  hash with `history.replaceState` (bookmarkable, no back-button clutter); opening a
  URL with a hash, or changing it, opens that page (`hashchange`).
- **Last page remembered:** a bare URL reopens the page used last
  (`finance-sankey-page-v1` in localStorage), otherwise Net Worth.
- **Lazy drawing:** every renderer returns early while its page is hidden
  (`pageOn(p)`). `showPage(p)` closes the hover preview / tooltip / detail panel, shows
  the page, draws it and restores that page's own scroll position. The Sankey and the
  net worth tables redraw on entry (a few ms); the Savings, Compare and Years Paid charts
  skip the redraw when nothing they show changed (signature checks). Dragging the range
  bar now redraws only the Sankey and its cards.
- **Shared state:** exclusions made on the Sankey, Avg/m and K apply on every page.
  The **Avg/m | K** toggles are one element (`#toggles`) that moves into the page on
  screen: the controls row on Cash Flow, the section header elsewhere. Avg/m is hidden
  on Net Worth and Years Paid, where it changes nothing. The "N excluded Â· Include all"
  pill stays on Cash Flow; Compare and Savings show their own "N excluded" notes.
- `buildNetWorth()` always keeps the live net worth (`NW_NOW`) current, even while Net
  Worth is hidden, so the Years Paid "Now" point is right without visiting Net Worth.
- Code: `PAGES`, `PAGE`, `pageOn()`, `syncPageUI()`, `renderPage()`, `showPage()`,
  `measureSticky()` / `onScrollSticky()`. `build()` = range + `buildSankey()` (Cash Flow
  only) + the guarded charts. Check: `_verify_pages.py [shot]` (untracked).

### Plan (Future Expenses, editable, to Dec 2030) â€” added 24 Oct 2026
An editable plan of future spending, the app-only replacement for the sheet's own plan.
It does **not** touch the Google Sheet: the plan lives **only in this browser**
(`finance-sankey-plan-v1` in localStorage). Nothing is sent anywhere.

- **Rows:** Total expenses, then Needs / Wants / Liberality / Taxes / Other, each label
  (sorted by its last-12-month spend), and each detail under a label (tap the label to
  open). A label with a single detail of the same name is edited on its own row.
- **Columns:** `Last 12M /m` (the real average per month over the last 12 complete
  months, for reference), then one column per year from this year to 2030. Tap a year
  header (or **Show all months**) to open its 12 months; **Fold all years** closes them.
  The name column and the header row stay put while scrolling.
- **Editing:** every month cell and every folded-year cell is an input. Accepts `1.200`,
  `1200`, `1,2K`, `â‚¬ 950`; the sign is ignored (amounts are spend). A year cell spreads
  its total evenly over its months (rounding on the last). Enter / â†“ / â†‘ move down / up
  the same column, Esc drops the typing. Totals update on every change.
- **Row tools (`â‹¯`):** Repeat the focused month to Dec 2030 Â· Same amount every month Â·
  Grow by % each year (each month = same month a year earlier + p%; the first year stays)
  Â· Set to zero Â· Delete row. **`+`** on a group adds a label, on a label adds a detail.
- **First open:** every detail is filled with its last-12-month average per month
  (rounded to tens; refund-only rows left out). **Restart** does this again.
- **Undo** (30 steps), **Export** (JSON download, the backup) and **Import** (loads an
  exported file; Undo brings the old plan back). K applies to the shown values.
- Code: `PLAN_KEY`, `planSeed()`, `planRef()`, `renderPlan()`, `planInit()`,
  `planMenuAct()`, `planAdd()`. Check: `_verify_plan.py [shot]` (untracked).

#### v2 Plan: incomes, stock vests, inflation, settings (25 Oct 2026)
- **Incomes too.** Rows carry a kind `k: 'I' | 'E'` (plan `v: 2`; a v1 plan is migrated on
  load, `k` missing = `'E'`). On top: **Savings** (income âˆ’ expenses, red when negative),
  **Total income** with *Work income* / *Non-work income* (one row per income leaf, seeded
  with its last-12-month average, rounded to tens), then **Total expenses** and the expense
  groups as before. A v1 plan gets its income rows once (`incSeeded`), without moving its
  `at`, so a newer cloud plan still wins. `+` on an income group adds an income label.
  `STOCKS` (past vests) is not seeded: the stock plans below replace it.
- **Forecast settings** box on top of the page (`meta/settings.forecastj`, merged with
  `setSettings`, copy in `fs2-forecast-v1`): `{v, inflation, yield, endYear, inflationFrom,
  rsuNet, rsu:[{date:"YYYY-MM", shares}]}`. Inflation % (default 2), Yield % (default 8,
  used by the net worth forecast), Stock kept after tax % (default 53). Bad values are
  refused with a note. `fcNorm()` cleans whatever is stored.
- **Plan length:** `planEnd()` = Dec of `endYear` (default 2030). **Add YYYY** adds a year:
  every row gets the new 12 months at its December amount (`planExtendRows()`, months already
  there are kept). **Remove YYYY** shortens the plan; the amounts stay and return if the year
  is added again.
- **v3.97 (10 Dec 2026) - Query chips match whole words:** a search chip now matches a whole word in account, label, detail, type, group or category 2 (`T` finds the value T, not every name with a T in it). Text still being typed matches anywhere (`q.part`), so the list keeps filtering live.
- **v3.96 (10 Dec 2026) - Query search AND / OR:** two pills **AND | OR** (`#qWMode`, `q.wmode`, saved) next to the Query Search box. AND (default) = every chip must match; OR = any chip is enough. The summary joins the words with "or" in OR mode.
- **v3.95 (9 Dec 2026) - phone: full category names:** the phone value column is 27% wide (was 38%) and the category gains are 10.5px, so Pension Fund and Emergency Fund fit next to `+x% Â· +y%/y` without "â€¦".
- **v3.94 (9 Dec 2026) - category gains in the name cell:** v3.93 put `+37,7% Â· +12,9%/y` in the fixed-width value column, so on the phone the amount was cut (400â€¦ / 48.7â€¦). The gains now sit at the right end of the category NAME cell (flex, `margin-left:auto`), and the value cell holds only the amount.
- **v3.93 (9 Dec 2026) - category XIRR on the same line:** the category row reads `+37,6% Â· +11,2%/y` on one line, same size, instead of the XIRR small under the all-time %.
- **v3.92 (9 Dec 2026) - XIRR on category rows:** in the By category table, each closed category row (Stocks, Pension Fund, Real Estate, Emergency Fund...) shows its yearly yield under the all-time %, small (`grpPctX`, class `cgx` / `cgy`): one XIRR on all its holdings joined (`xOf`, same as the row XIRR). Faded when held under 1 year. The Area map keeps only the all-time %.
- **v3.91 (9 Dec 2026) - new app icon:** rising bars + green trend arrow on a deep-teal tile (Chrome tab, home screen, install). Icon links cache-busted with `?v=3.91`.
- **v3.90 (8 Dec 2026) - one size for all grey lines:** `nwFitLive()` fits each live / gain line, then gives all of them the smallest size found (open rows only), so short lines (e.g. VALL, Trade Republic) are no longer bigger than the rest.
- **v3.89 (8 Dec 2026) - no 1px cut:** `nwFitLive()` shrinks the grey line until it fits exactly (it allowed 1px over, which showed a `â€¦` on the Priamo Pension Fund line).
- **v3.88 (8 Dec 2026) - live line uncut on phone:** at 680px or less the `shares Ã— price` part of a live row's grey line (`.qp`) is hidden, so `LIVE Â· VWCE Â· +60.145 (+49,7%) Â· +13,9%/y` fits without the `â€¦` cut. Laptop keeps it.
- **v3.87 (8 Dec 2026) - XIRR next to the all-time gain:** the XIRR chip on Assets & Liabilities is gone (the switch is back to By category | By account; a saved 'xirr' view opens By category). Instead every table row that shows an all-time gain `+x (+y%)` (live holdings, Pension Fund, rows with APPRECIATION) adds ` Â· +z%/y` = that row's own yearly yield (XIRR), on its own account's flows (so VWCE on Degiro and VWCE on Directa each have theirs). Held under 1 year = dimmed, with a tooltip. The **All time** chip in Investment gains adds the XIRR of all those rows together. Helpers `nwXirrOf(inflows, V, nowD)` -> `{x, yrs}` and `nwXirrTag(r)`; `nwYieldBox()` is kept in the code but no longer shown.
- **v3.86 (8 Dec 2026) - Trends search on phone:** at 680px or less the Search box gets its own full-width row above the selects, and the selects share the row below.
- **v3.85 (8 Dec 2026) - Trends search:** a **Search** box (`#cfFind`, magnifier icon) at the end of the Trends picker row (`#cfpath`). Typing part of a name lists every picker entry that holds it (totals, macro categories, labels, details, Food / Non-food), accents and case ignored, up to 30 rows: names that start with the text first, then higher levels. Each row shows its colour dot and its path (e.g. `Needs â€º HOUSING`) so details with the same name are told apart. Tap a row, or arrows + Enter, to plot it (same `cfPick(key)` as the selects, so the three selects follow); Esc clears. Helpers `cfFindRender()` / `cfFindGo(key)`.
- **v3.84 (8 Dec 2026) - Query Type All / None:** two pills after the Type checkboxes (`#qTypeAll`): **All** ticks every type, **None** unticks them all; the pill lights up when that state is set.
- **v3.83 (8 Dec 2026) - Query Month pick:** a **Month** dropdown (`#qMonth`, Jan-Dec) after the Year dropdown in the Query date presets sets the 1st to the last day of that month. It uses the year shown in Year, else the year of From, else this year. When one whole month is set, Year shows its year and Month its month, so changing Year keeps the month (e.g. Oct 2026 -> Oct 2025). Month back to 'Month' sets the whole year. Helpers `qMonthRange()` / `qMonthOf()`.
- **v3.82 (8 Dec 2026) - "Monthly %" label off the line:** in the `%` chart the gap between the % line and the monthly bars grows from 6 to 16 (viewBox units), and the "Monthly %" label sits in the middle of that gap, so it no longer covers the line when the line dips low.
- **v3.81 (8 Dec 2026) - Phone chips really on one line:** the v3.78 phone padding lost to the later desktop rule (`.nwtools .nwview button{padding:5px 14px}`), so the two switches still stacked. The phone rules now use `.nwview.nwview` (higher specificity): 2px track, 5px 9px chips, 11.5px text. At 390px wide: Category | Account | XIRR and Table | Area share one line.
- **v3.80 (8 Dec 2026) - XIRR order back to yield:** rows are sorted by XIRR, best first; assets held under 1 year (e.g. Vall) go to the end, best first among them. Replaces the v3.76 time-held order. "All together" stays last.
- **v3.79 (8 Dec 2026) - Cleaner XIRR list:** no card inside the card. Each row: name and XIRR on one line, then one grey line (time held, all-time % "total", accounts) that wraps and is never cut, then a thin 4px bar. Asset names drop the exchange prefix (LON:IUSE -> Iuse). The bar scale uses only assets held 1 year or more; under 1 year the % is grey and the bar faded. "All together" is a bold row with a thicker top line (class `ytot`, not the global `.tot` card style).
- **v3.78 (8 Dec 2026) - Phone toolbar on one line:** on phones (<=680px) the chips read Category | Account | XIRR (`.lg` / `.sm` spans) with tighter padding, so Table | Area sits on the same line; Expand all / Collapse all go to the next line, half width each (`.nwall-br` line break).
- **v3.77 (8 Dec 2026) - XIRR chip:** the Yearly yield box moved to a third chip in the group switch: **By category | By account | XIRR** (`nwView='xirr'`, saved in `fs2-nwview-v1`; the thumb is one third wide, `.nwview.three`). XIRR shows only the yield box: no table or Area map, no Table | Area switch, no Expand / Collapse, no Shares held box. By category and By account no longer show the box.
- **v3.76 (8 Dec 2026) - Yearly yield order:** rows are sorted by time held, longest first (first money put in), not by XIRR. "All together" stays last.
- **v3.75 (8 Dec 2026) - XIRR per asset, all accounts joined:** the Yearly yield box has one row per asset (ASSETCLASSDETAILS, or the category when blank), whatever the account: money put in on every account and the values are added up month by month, then one XIRR on the joined flows. A move of the same asset between two accounts cancels out. The grey line lists the accounts (e.g. Degiro + Directa). Only exception: pension funds (PENSION FUND in category, asset or account) keep one row per account.
- **v3.74 (8 Dec 2026) - Yearly yield (XIRR) box on Net Worth:** a box under the tables / Area map (both views) ranks every asset that grows in value, best first: the same rows that show an all-time gain (live holdings and holdings with APPRECIATION rows, e.g. Real Estate, Pension Fund). Each row: asset name, account, time held, all-time %, a soft green bar (red if below 0) and the XIRR per year. Last row: all of them together. XIRR (`nwXirr`, bisection -99%..+1000%) = the yearly rate at which every month's money put in (every row except APPRECIATION, `h.inflow`, put in the middle of its month) grows to the value today (live value, or the balance). Money taken out counts as plus. Under 1 year the row says "under 1 year" (the yearly rate swings a lot); no answer = "-". Built by `nwYieldBox()` in `buildNetWorth`.
- **v3.73 (6 Dec 2026) - Month pace: green line, full screen on the phone:** the actual is one plain green line (`#7fd0a3`, 2px) with the same soft green fill under it as the Net Worth % line; no amber and no end dot (the first tile still says ahead / behind the usual path). On the phone the sheet fills the whole screen, the chart takes the room left (measured once when the sheet opens, `planPaceH`, so the address bar never redraws it), and nothing scrolls: a swipe on the sheet is blocked so the page behind does not move.
- **v3.72 (6 Dec 2026) - Month pace: static + pick a category:** the Month pace sheet is one node kept across the table's timed redraws and only rewritten when its content changes, with no slide-in or transitions, so it no longer blinks or jumps. A dropdown on top picks All expenses, one macro group (Needs, Wants...) or one label (Housing, Groceries...); chart and tiles then use only those plan rows, their actual from the table and their day line from the transactions of those labels (`planPaceCurve` now also keeps `actBy`, per label). The pick is saved on the device (`fs2-plan-pace-sel-v1`).
- **v3.71 (6 Dec 2026) - Month pace sheet + same colour at plan:** (1) Plan, Act / Plan bars: a row that has reached its plan exactly (not over) is now always green. Before, Rent 675/675 was amber and MonthlyFee 60/60 green only from rounding against the white tick. Colours: green = under the usual pace or plan reached, amber = ahead of the usual pace for this day, red = over the month's plan, blue = income; no bar = no plan and nothing spent this month. (2) New small chart button (line icon, left of the gear) opens the **Month pace** sheet: this month's expenses day by day (green line, amber when ahead) against the **usual path** (faded blue) = every expense plan row x how its label was spread over the month in the last 12 full months (`planPaceCurve`, the same habit as the white ticks; straight line for a label with no habit), plus a faint line at the plan total. Tiles: spent so far vs usual by today, usual by today (% of plan), month end if the rest goes as usual (spent + plan - usual by today) vs plan. Totals are the table's Total expenses actual and plan; the day line comes from the transactions and ends on the table's actual.
- **v3.70 (5 Dec 2026) - % chart under the number:** in the `%` view the chart has an empty band on top, so the net worth number and LIVE time (top left) no longer sit on the % line, mainly on the phone. The % chart is a bit taller (160px phone, 230px laptop) so the line keeps its size.
- **v3.69 (3 Dec 2026) - Monthly return bars:** in the `%` view, a thin band under the line shows one bar per month with that month's own return: gain = end value - start value - money put in that month, % = gain / (start value + money put in), the same maths as the "This month" chip (the current month uses the chip itself, live prices). Green up, soft red down (`#7fd0a3` / `#e58a8a`, as the gains chips), own scale with a faint 0 line and a small "Monthly %" label. Dragging highlights the month's bar and adds "month +x,x%" to the label row.
- **v3.68 (2 Dec 2026) - Net worth % toggle:** a small `%` button next to the chart dates button swaps the net worth chart for the return on money invested, month by month: (value - money put in) / money put in, for the invested holdings only (same set as the Investment gains chips: VARIABLE or with APPRECIATION rows). The line starts at the first month with a gain or loss (and at least 1.000 put in), has a dashed 0% line, shows past months only, and its last point equals the "All time" chip (live prices). Drag shows month, %, gain and money put in. On/off is saved per device (`fs2-nwpct-v1`, off by default); the chart dates panel still sets the window.
- **v3.67 (2 Dec 2026) - Trends current year faded:** the yearly bars draw the current, not finished year (2026) in the faded plan style also with the plan off (`pvCur` in the cash-flow chart); it keeps its "YTD" tag.
- **v3.66 (2 Dec 2026) - Years Paid plan fix:** with the Plan pill on, the T12M expenses count this month as the bigger of real so far and plan per label (`pvSavData` / `mixMonth`), like Trends and Plan. Before, the half-done month stayed in the T12M as real only, so the line jumped up when it left the window (end of 2027).
- **v3.65 (30 Nov 2026) - Area short names:** a one-word name that does not fit ends with a dot (Oth., Spl.).
- **v3.64 (30 Nov 2026) - Area fixes:** both views draw only positive asset rows, so By category and By account totals match; negative rows (e.g. a credit card) are listed under the map with the net total as in the table. On a phone the minimum block is ~47x47 px; tiny blocks show only a short name (`nwShort()`: initials, else first letters) and no value.
- **v3.63 (30 Nov 2026) - Area closer to real:** minimum block 0,8% (was 2,5%), Other only under 0,3%; a name too wide for its block shows its initials (Emergency Fund = E.F.).
- **v3.62 (30 Nov 2026) - Area sizes:** blocks use the real value again, with a 2,5% minimum so small labels fit.
- **v3.61 (30 Nov 2026) - Area detail:** Other only for groups under 1%; block size = value^0.6 so small groups are readable; small blocks also show their %.
- **v3.60 (30 Nov 2026) - Area redesign:** Area is now its own Table | Area pill; blocks follow By category / By account (no repeated assets), small groups joined into Other, rounded dark tinted blocks in the site style.
- **v3.59 (30 Nov 2026) - Area labels:** the small line of a block shows category + account (e.g. Stocks Â· Directa).
- **v3.58 (30 Nov 2026) - Net Worth Area view:** By category | By account | **Area** pill; Area draws a
  treemap of the assets (category blocks, holdings inside, size = value, tap for details).
- **v3.57 (30 Nov 2026) - Next vests uses actuals:** a vest month that already has real Work income > STOCKS
  (from `PV_REAL` or DATA) counts as taken and is left out of the Net Worth Next vests chip.
- **v3.56 (30 Nov 2026) - Trends Reset:** `#cfReset` pill before Exclude sets cfRoll/cfFire off,
  cfDrill/cfR0/cfR1 null, cfWinN 12, clears cfOff and closes the list, then cfPick('') (Overview).
  Net Worth **Next vests (net)** chip now counts only assigned vests (rows with `planned:true` left out).
- **v3.55 (30 Nov 2026) - laptop Options panel wider:** 780px (was 460px, capped at the
  window width), buttons in 3 columns, no sideways scroll on the panel; the savings-targets
  and vest tables keep their cells on one line ("20,0 %") and scroll inside their own box
  only if the window is still too narrow.
- **v3.54 (30 Nov 2026) - vest dates and planned vests:** each vest row in Options / Settings
  > Forecast settings picks its date with two dropdowns, month (Jan-Dec, `data-fc="vdm"`) and
  year (from last year, or the oldest vest, to the plan's end year, `vdy`). The old
  `<input type="month">` could not be changed on every browser. **Add a planned vest (not yet
  assigned)** (`addpvest`) adds a row stored as `{date, shares, planned:true}` for a grant not
  given yet: italic, with a dashed "planned" tag. It counts like any other vest (shares x AMZN
  price x part kept) in the Plan, Trends, Net Worth "Next vests" chip and FIRE; set its month,
  year and expected shares, remove it with âœ•. `fcNorm()` keeps the `planned` flag.
- **v3.42 (27 Nov 2026) - XEON:** the Emergency Fund at DIRECTA is the ETF XEON (LU0290358497). `renX()` turns asset EMERGENCY FUND on DIRECTA into XEON (rows via `renRow()`, renamed by `renAutoFix()` on the first open; Shares held; live cache); the group stays EMERGENCY FUND. So it shows like the stocks: "LIVE Â· XEON Â· shares Ã— price". Live holdings show their ticker in capitals (XEON, VWCE).
- **v3.41 (27 Nov 2026):** Net Worth group rows drop the CSS ALL CAPS, so they read in Title Case ("Pension Fund"). The rename ran at 09:28: 636 of 12,515 rows in 61 months, Net Worth per group unchanged (book 471.246,21 before and after), `holdingsj` and `listsj` updated, 0 rows left.
- **v3.40 (27 Nov 2026) - account and group rename:** names change in the data and on screen.
  | Before | After | Fields |
  |---|---|---|
  | DIRECTASTOCKS, DIRECTAFUNDS, DIRECTA | DIRECTA (assets told apart by Asset class detail: VWCE, VALL, AMZN, EMERGENCY FUND, CASH) | account `a` |
  | TRSTOCKS, TRADEREPUBLIC | TRADE REPUBLIC (VWCE, CASH) | account |
  | REALESTATE | REAL ESTATE | account, `c3`, `acd` |
  | PENSIONFUND / EMERGENCYFUND | PENSION FUND / EMERGENCY FUND | `c3`, `acd`, `acdf` |
  Cash at Directa and Trade Republic sits in the Cash group (`c3` CASH, `acd` CASH); a broker row's
  `acdf` is set to its real asset. Map in `REN_ACCT` / `REN_NAME`, rows in `renRow()` (pure).
  **Backup / Rename** box: **Dry run** (nothing written) lists the rows per change and Net Worth per
  group before / after, at book value and with live prices (`renPlan()`, `renReport()`); **Rename now**
  needs a backup from the same box in the last hour, rewrites the changed months whole
  (`writeMonths`), updates `holdingsj` (same account + asset added up), `listsj`, `extraj`,
  `ruleoverj`, clears `rulesj` (the tracker relearns it) and sets `settings.renameAt`. After that,
  `renAutoFix()` renames any row an old app version still writes with an old name (every 20 s when
  the months change). The live-price cache (`fs2-live-v1`) is read under the new names
  (`renLiveHold()`). `HOLD_SEED` uses the new names. One-off, 27 Nov 2026; the backup taken before it is in
  `Personal Finance\_backup\2026-11-27_pre-rename\`. The old Google Sheet and FullDB.xlsx keep the old names.
  **Title Case on screen:** `tcase()` capitalises every word (Net Worth groups and accounts,
  Query account names, the edit and depreciation boxes): "Pension Fund", "Trade Republic".
  **Query > Edit transaction:** with an asset typed (or the account unchanged) the Net Worth columns
  come from a row of the same account AND asset (`qEditAssetTemplate()`); an asset new to the
  account takes that asset's usual columns elsewhere (DIRECTA + CASH -> Cash). **Transfer to** has
  an **Its asset** box, and a transfer to the same account is allowed when the asset differs.
- **v3.39 (27 Nov 2026) - Backup / Rename:** Account menu > **Backup / Rename** > **Download backup** saves every month doc as stored (txj, tx, del), `meta/settings`, `plan/current` and `amex/benefits` as one JSON file (`finance-backup_YYYY-MM-DD_HHMM.json`, `FS2.data.exportRaw()` in data.js; timestamps as `{_ts: ms}`). The same box holds the one-off account rename (see below).
- **v3.38 (26 Nov 2026) - push test:** no app changes; version bump only, to check pushing works from the new laptop.
- **v3.37 (25 Nov 2026) â€“ RSU this month by hand:** the month in progress can be set on the
  RSU row (laptop: box in this month's column; Act/Plan cell or phone: tap opens the keypad
  sheet with chips Actual / Stock plans / Plan now). Stored as `PLAN.rsuOv = {mi: â‚¬}` (synced
  with the plan; only the current month counts, older keys ignored). `fcRsuByMi(..., noOv)`
  applies it everywhere (Plan, Trends, Net Worth); start copies (`planBaseRsu`) skip it, so
  the Î” shows the change. Empty box (or picking the Stock plans amount) = back to automatic.
  Undo covers it (`planUndoOv`). Use case: a stock sale booked as actual Extra > Stocks.
- **RSU** (read-only line in Work income): for each vest, shares Ã— live AMZN EUR price Ã—
  the part kept. Price = the `â€¦|AMZN` holding's live price, else one onvista read
  (`amznPrice()`, ISIN US0231351067). Stefano sells the shares at once, so it is cash income.
  The last good price is kept in this browser (`fs2-amzn-px-v1`, 30 Oct 2026), so a reload
  draws the vests at once instead of 0 on the Trends bars (STOCKS); the live read still runs,
  retries on failure (5 s, 15 s, 45 s, 2 min, 5 min) and redraws the open page when the price
  lands or moves (`amznSet()`; before, only Plan / Net Worth redrew and Trends stayed at 0).
  Vests before this month show as `past` and count nothing.
- **INFLATION** (read-only line, own group): for every month, all planned expenses Ã—
  ((1 + rate)^years âˆ’ 1), one step every January after the year of `inflationFrom`
  (this year = 0, next year = 2 %, then 4,04 %â€¦; `fcInflF()`). Base amounts stay flat.
  Incomes are not inflated.
- Code: `fcNorm`, `fcGet`, `fcSave`, `planEnd`, `planExtendRows`, `fcInflF`, `fcRsuByMi`,
  `amznPrice`, `planMigrate`, `planSeedInc`, `fcBoxHtml`, `fcField`, `fcAct`.
  Checks: `node ..\finance-v2-plan\tools\test_forecast.js` (pure helpers),
  `py _verify_forecast.py` (untracked, headless Edge: migration, incomes, RSU, inflation,
  settings saved, add / remove a year).

#### Forecast to the plan's end (25 Oct 2026)
- **Engine** (pure `fcForecast(nw0, mi0, mi1, rows, fc, price)`): starts from the live net
  worth today (`NW_BASE`, the hero value) and runs from **next month** to Dec of the end year
  (the current month stays real). Each month: save = planned income + RSU âˆ’ planned expenses
  âˆ’ INFLATION; growth = net worth Ã— ((1 + yield)^(1/12) âˆ’ 1), so 8 % a year compounds to
  exactly 8 %; first draft: the **whole** net worth earns the yield (Stefano's choice). No
  tax on future gains yet (today's CAPGAIN is already in the start value).
- `fcRefresh()` keeps `FORECAST` (one entry per month: inc, rsu, exp, infl, save, nwStart,
  growth, nwEnd) and `FORECAST_FP` (moves only when the net worth, plan rows, settings or
  AMZN price move), called from `buildNetWorth()`. The plan is loaded / seeded for it even
  if the Plan page was never opened (`planEnsure()`).
- **Net Worth sparkline:** the line continues to Dec of the end year as a **dashed, faded**
  forecast after a dotted "now" line; the scrubber reads `Forecast Â· Mon YYYY Â· value` there;
  the right label reads `Oct 2026 â†’ Dec 2030 forecast`. The hero number stays the live value.
- **Money put in line (v2.71, 11 Nov 2026):** a soft gold line (`#f2c46d`) under the green
  net worth line, past months only. It is the same running sum without the `APPRECIATION`
  rows (`h.inflow`) and without live price gains, so the gap between the two lines is the
  appreciation. A small legend sits top-left; the scrubber adds `put in â‚¬X` and a gold dot.
- **Chart dates âš™ (v2.72, 11 Nov 2026):** a small âš™ after the right label opens From / To
  (month + year dropdowns) and Reset. The window can sit in the past, span today, or be
  forecast only. Saved on the device (localStorage `fs2-nwrange-v1`, month indexes; null =
  start of history / end of forecast). The âš™ turns gold while a custom range is set.
- **Money put in, forecast (v2.73, 11 Nov 2026):** the gold line now runs to the forecast
  end, dashed. Each future month adds the forecast's `save` (planned income + salary rise +
  RSU âˆ’ planned expenses âˆ’ inflation) and leaves out its `growth`, so the gap to the green
  dashed line is the expected appreciation. The scrubber shows `put in` there too.
- **Money put in, month in progress (v3.29, 16 Nov 2026):** the current month's point
  counts income / expenses / taxes as `mixMonth` does (per label the bigger of real so far
  and plan), like Plan and Trends. Before, mid-month costs booked with the salary not yet
  paid made the gold line drop (e.g. Oct 336.931 â†’ Nov 333.791). Transfers stay real.
- **Bigger laptop chart (v2.74, 11 Nov 2026):** above 680px wide the sparkline is 96px tall
  (was 58px) and up to 720px wide (was 520px). The phone size is unchanged (46px).
- **Chart dates icon (v2.75, 11 Nov 2026):** the âš™ emoji is replaced by a small 11px
  line calendar icon (inline SVG, muted, gold when a custom range is set).
- **Trends FIRE line (v2.88, 13 Nov 2026):** the Trends savings % band (bars view and Rolling
  12M view) has a dotted gold straight line at the FIRE minimum save (`FIRE_NEED`, the total
  savings % to keep), labelled "FIRE xx,x%" on the left (`fireLine()`). The % scale always
  includes it. If the FIRE page was never opened, `fireNeedRefresh()` works it out and redraws
  Trends. No line when FIRE has no answer.
- **v3.18 (14 Nov 2026):** Query Select mode: "Set label" / "Set detail" (`qBulkSetText`), on
  only when every ticked row has the same label / detail. Each row then takes type, group,
  category 2 and Net Worth columns from the newest matching row, like the single edit. Same cap,
  confirm and undo as Set value ("Undo last edit").
- **v3.30 (20 Nov 2026): expense -> transfer in the edit box.** When Type is `TRANSFER`, a
  **Transfer to** box shows (account suggestions). Fill it and Save: after a confirm, the edited
  row plus the other side are written in one write - a copy on that account with the opposite
  value (id `tr`+`fsHash(rowId|account)`, so saving again overwrites it, never doubles it). Its
  Net Worth columns come from the target account (same label + detail first, else its newest
  row): `txMirrorRow()`. Leave the box empty to change only the one row, as before.
- **v3.31 (20 Nov 2026):** the Transfer to box also shows when Type is filled by a new label
  (code sets the value, no input event on Type): the check runs after any change in the box.
- **v3.32 (21 Nov 2026):** Net Worth keeps the last live prices seen on the device
  (localStorage `fs2-live-v1`) and shows them at once on open (`LIVE.cached`), instead of the
  booked values and then a jump. While `loadLive()` runs, a small spinning ring (`i.lvspin`)
  sits before the LIVE time under the net worth; it goes away when prices land or the check
  fails. The Capgain rebuild and the auto-open appreciation box still wait for fresh prices.
- **v3.36 (23 Nov 2026):** K view: `fmt()` always shows 1 decimal (`5,0K`, not `5K`). The
  "is it zero" checks on bar labels accept `0,0K` too (`/^-?0(,0)?K?$/`).
- **v3.35 (23 Nov 2026):** Trends yearly bars: the current year tagged "+Plan" (real so far
  plus planned months) is drawn in the same faded plan style as an all-plan year
  (`lyOp` / `lyTx` now also take `pvPart`), because the year is not complete.
- **v3.34 (23 Nov 2026):** Plan page: the top-left table cell (was "Category") holds one
  toggle button (`.pcat`, phone and laptop): "â–¾ Collapse" while any group or detail is open,
  else "â–¸ Expand". It fires `detclose` / `detopen` on press, like before. Expand all /
  Collapse all are no longer rows in the âš™ Options sheet.
- **v3.33 (21 Nov 2026):** the yellow "Showing last loaded data (from ...) â€” refreshingâ€¦" line
  (`#dataBadge`) is gone: `showBadge()` returns at once. Cached data still paints first.
- **v3.19 (15 Nov 2026):** FIRE hero row **"Returns drawn"** (`res.rs`, worked out in `fireCore`,
  so in the worker): over every scenario-year of `R`, the average and spread the dice really drew,
  vs the set mean / spread (averaged over the years, so the age steps count), the growth you keep
  (geometric mean, `exp(mean ln(1+r))-1`) and the share of years stuck at the floor / cap. Shows
  how the floor / cap and fat tails move the real numbers away from the set ones.
- **v3.20 (15 Nov 2026):** Trends bar charts: the FIRE dotted line now runs only from the first
  bar's left edge to the last bar's right edge (it used to span the whole chart width). The R12M
  line chart is unchanged (its line already ends at the first / last point).
- **v3.21 (15 Nov 2026):** Trends bar charts: the FIRE dotted line runs from the first to the last
  savings point (bar centres, LY bar left out) with a gold dot (r 2.6, like the savings line) at
  each point. No "FIRE x%" text on any Trends chart (the % stays in the line's hover title).
- **v3.22 (15 Nov 2026):** Trends picker: **Food** and **Non-food** (keys `C2|FOOD`, `C2|NONFOOD`)
  at the end of the Expenses group. CATEGORY2 cuts across the macro groups, so they have no
  label level under them; R12M / bars stack their labels like a macro group. `aggregate()` keeps
  `META.c2Of` (expense label -> FOOD / NONFOOD from CATEGORY2); `c2Of()` falls back to FOOD for
  FOOD / GROCERIES / RESTAURANTS and NONFOOD otherwise (old snapshots, slim loads without
  CATEGORY2), so the snapshot cache key did not need a bump. Taxes are in neither. They honour
  label and macro-group exclusions.
- **v3.23 (15 Nov 2026):** Header: **Data / Archive / Month-end** moved from under the title into
  the account menu (round button, top right), as the first row. A tap on one closes the menu
  (capture listener). `#acct` is now absolute on the title row, so the empty row under the title is gone.
- **v3.24 (15 Nov 2026):** Net Worth chart: the forecast lines are continuous (no dashes) and differ
  by colour only: net worth forecast teal `#5fc4d6`, money-put-in forecast orange `#e8935a`.
- **v3.25 (15 Nov 2026):** both forecast lines more faded: stroke-opacity .9 -> .5.
- **v3.26 (15 Nov 2026):** phone Plan, **Savings %** row = **plan only** (no actuals, also in the
  current month's Act / Plan cell and in the year column), safe on top / total below, each with its
  change in % points vs the starting plan: Month view vs `PLAN.base` (1st of the month), Year view
  vs `PLAN.baseY` (1 Jan). Always on, independent of the Î” month / Î” year option (`pcTdPlan`,
  `dSumS`). Laptop unchanged.
- **v3.27 (15 Nov 2026):** Savings % change (`dpp`, phone and laptop) always has 1 decimal
  ("â–² 2,0", not "â–² 2"); no change shows a plain "0,0" (no arrow) instead of being hidden,
  whenever a starting plan is there to compare with.
- **v3.28 (15 Nov 2026):** laptop Plan, Savings % row: "51,1% â–² 11,6" ran into the next cell and the
  last column's change went under the scrollbar. Now the change is 9px with a narrow space after the
  arrow, and the % cells have 2px / 4px side padding, so value + change fit the 74px column.
  Columns keep one fixed width (Stefano: "always the same"); the change sits in a fixed 26px slot,
  so every % lines up, and the cell clips (overflow hidden) instead of spilling into the next one.
- **v3.17 (14 Nov 2026):** Plan 12M avg counts all past spend, like Trends (`refX`): spend on
  details with no plan row goes to the label's "(not in plan)" line (created if needed, or the
  label's single row); labels with no plan row at all go to NOT IN PLAN.
- **v3.16 (14 Nov 2026):** Plan Savings % values: 1 decimal, normal weight (not bold).
- **v3.15 (14 Nov 2026):** FIRE hero "Pension from 72" adds "; a pizza costs â‚¬ X" (a â‚¬ 10
  pizza today grown with inflation to the pension year), for scale.
- **v3.14 (14 Nov 2026):** Plan table fills the frame (`.planscroll` width auto, table
  min-width 100%), so its right edge lines up with the OK box and the âš™.
- **v3.13 (14 Nov 2026):** Savings % cells: safe on top, total below (muted), each with its
  own small change; values below âˆ’99% show "<âˆ’99%"; no more sideways scroll. Total rows a bit
  smaller (13px, 700). OK / NOT OK box sits inset from the frame with a soft gradient.
- **v3.12 (14 Nov 2026):** Savings % row uses the same `tr.tot.big` look as Total income /
  expenses, and shows the change vs the start plan (Î” month / Î” year, `PLAN.base`) under each
  cell in % points, safe / total (â–² green, â–¼ red).
- **v3.11 (14 Nov 2026):** Plan table: the â‚¬ Savings row is gone; a "Savings % (safe / total)"
  row closes the table (`savPc`; safe = CF_SAFE income minus expenses, per column, 12M avg and
  this month's actual too). Total income / Total expenses rows (`tr.tot.big`) are bigger and
  brighter. Phone and laptop.
- **v3.10 (14 Nov 2026):** Years Paid: today's value moved from the title onto the chart,
  under a ringed dot at the last actual month (the plan end keeps its own label).
- **v3.09 (14 Nov 2026):** FIRE splits the start money. `NW_STILL` (set in `buildNetWorth`) =
  OBJECTS + CREDITS + CASH (`FIRE_STILL_CATS`): no return, used only once the invested part runs
  out (`fireRun`, `fireBroke`, `fireTrace`). Invested = `B.gross` (net worth + gains tax) minus
  still; all gains sit in it. Hero and Start settings show invested / still.
- **v3.08 (14 Nov 2026):** phone Cash Flow keeps the full Sankey shape again: item bars at
  both ends, with no names. Tap an item bar to open it. The group rows next to them carry
  the labels and still open the list; the selected group's items get a white outline.
- **v3.07 (14 Nov 2026):** phone Cash Flow (`renderVert`) stops at the groups: income
  groups on top, Needs / Wants / Liberality / Taxes at the bottom, no leaf bars. End-row
  labels take the first free line (thin leader line when moved), so they never overlap.
  Tapping a top or bottom group (`cfVSel`) lists its items under the chart (`#skList`:
  colour, name, â‚¬, % of income); tap again or âœ• to close; a row opens the item panel.
  Middle nodes still open their panel.
- **v3.06 (14 Nov 2026):** Years Paid is no longer in the top tab row. It is the second tab
  inside Trends (`.subtabs`: Cash flow = page `savings`, Years paid = page `life`); the
  Trends tab stays lit on both. `#life` links still work.
- **v3.05 (14 Nov 2026):** FIRE chart is log axis only (Log pill gone, `FIRE_V.lin=false`);
  no state pension when the FIRE age is below `FIRE_PENSION_MIN_AGE` (45 = 20 years of work),
  shown as "none (FIRE < 45)"; "New dice" has no emoji; the chart note under the FIRE chart is
  gone; the 2 last run-out cards read "Broke, stop now / stop +1y" and card titles never wrap;
  phone FIRE inputs (birth month) stay inside the box. Cash Flow on a phone (<=680px,
  `cfVert()`) draws the Sankey top to bottom at screen width (`renderVert` inside `render`):
  leaf names upright, middle nodes name + value above the bar, redrawn on resize. Trends
  yearly bars: every year keeps its savings % label (smaller font, every other one a line
  further out when tight).
- **Pension pay includes TFR and food tickets (v3.04, 14 Nov 2026):** the pension base in
  `fireBase` now counts all Work income rows (BASE, bonus, TFR, FOODTICKETS...) except STOCKS /
  RSU rows, plus RSU vests; the salary rise applies to BASE and TFR, as in the forecast.
- **Pension hint in steps (v3.03, 13 Nov 2026):** the pension hint now reads in nominal â‚¬, step
  by step: total pay in the plan's last year (a year and a month; `B.salNom`, `B.salY` from
  fireBase) -> pension % of it that year -> grown with inflation to the pension year.
- **Nominal â‚¬ (v3.02, 13 Nov 2026):** FIRE always shows nominal â‚¬ (`FIRE_V.real` forced false),
  not today's â‚¬. The hero "Pension from 72" shows the nominal monthly amount at that age.
  Inputs (total pay, passion income) are still typed in today's â‚¬.
- **FIRE clean-up (v3.01, 13 Nov 2026):** the "Today's â‚¬" pill is gone; FIRE always shows
  today's â‚¬ (`FIRE_V.real` forced true). Parameter hints no longer quote fixed numbers that can
  differ from the boxes (spread, worst / best year, pension %, tax, target); the tax texts use
  the real rates (P.tax, TAX_RATE). Phone: smaller hero numbers (21px), only net worth /
  earliest stop age / pension in the facts, the 7 run-out cards in a tight 4-column grid,
  smaller New dice, hover label and year table.
- **Log / normal axis (v3.00, 13 Nov 2026):** a **Log** pill next to "Today's â‚¬" on the FIRE
  chart (`FIRE_V.lin`, saved with the view; on = log as before). Off = normal axis from 0, the
  top fitted to the 75 % band and the real history (the 95 % band runs off the top, clipped).
- **Pension on total pay (v2.99, 13 Nov 2026):** the pension base (`B.salary` in `fireBase`) is
  no longer BASE in the first plan month. It is total work pay over the plan's LAST 12 months
  (Dec of the plan's end year back 12 months, so it moves when a year is added on the Plan
  page): every Work income row except TFR and FOODTICKETS, + the salary rise on BASE, + RSU
  vests, per month, brought back to today's â‚¬ with inflation. The pension then grows with
  inflation from today as before. "Salary today" is now "Total pay (monthly, today's â‚¬)".
- **Pension hint (v2.98, 13 Nov 2026):** the "Pension = % of today's salary" hint follows the
  typed % and shows the salary used and the monthly pension in today's â‚¬ and the start age
  (it was a fixed "60 %" text). It warns when no salary is found (BASE missing this month).
- **FIRE in the background, 10000 runs (v2.97, 13 Nov 2026):** the FIRE maths runs in a Web
  Worker built from the pure functions (`fireWorker()`: fireRng, fireZ, fireInvN, fireReturns,
  fireRun, fireBroke, fireStats, fireInputs, fireSim, fireOk, fireSolveAge, fireSaveNeed,
  fireRows, fireHeatOrder, fireCore + ymMi / FIRE_Q10 / FIRE_QUICK). The worker sends a quick
  1000-run answer first (under 1 s), then the full 10000 (about 6 s on the laptop). The hero is
  dimmed (`.busy`) until the full one lands; a newer ask kills the old job. No worker = 1000
  runs on the page. `fireBroke` is a fast broke counter (no net worth kept, stops at the limit)
  used by the solvers, the dice are rolled once and reused (fireOk / fireSolveAge take R), and
  the minimum-save search stops at 0.02 %. Normal returns use Latin hypercube dice (each year
  shares out the whole curve; stress years the worst 10 %); fat tails keep the mirror dice.
  Test (synthetic plan): min save across 6 dice moved 21-30 % at 1000 runs, 24-26 % at 10000.
  **New dice** sits at the top right of the page (`.fidice`), no longer in Returns.
- **Mirror dice (v2.96, 13 Nov 2026):** `fireReturns` pairs scenarios: each odd scenario uses
  the previous one's yearly draws flipped (z -> -z), antithetic sampling. Same 1000 runs and
  speed, but the minimum save and success rates move less with new dice. With "Bad first 5
  years" on, those 5 years are drawn fresh for both. A given dice number now gives different
  numbers than before v2.96.
- **No dotted line (v2.95, 13 Nov 2026):** the dotted average-return line is gone from the FIRE
  chart (and from its scale). The hero's "Average path" number stays.
- **FIRE bands only (v2.94, 13 Nov 2026):** the FIRE chart always shows the 50 / 75 / 95 % bands;
  the per-scenario lines and the Bands pill are gone (faster). `fireStats` now also returns
  q025 / q125 / q875 / q975, used by the chart and by the hover label, which reads
  "P50 x Â· 50% aâ€“b Â· 75% câ€“d Â· 95% eâ€“f". A picked scenario still draws as one gold line.
  The dotted white line = one run at the average return every year (not P50; it sits higher
  because ups and downs lower the median growth).
- **FIRE 1000 scenarios (v2.93, 13 Nov 2026):** 5000 was too slow; FIRE_DEF.n is now 1000.
  Everything else from v2.92 stays (Bands default, 100 samples for picker / table / lines).
- **FIRE 5000 scenarios (v2.92, 13 Nov 2026):** FIRE now runs 5000 scenarios (FIRE_DEF.n), so
  the minimum save and success rates stop jumping with each new dice (100 left the 90 % target
  to ~10 scenarios). Bands is the default view. The picker, the scenario table and the
  lines view use 100 samples spread evenly worst -> best (`res.order`; the full order is
  `res.orderAll`); Worst / Median / Best pick from those.
- **FIRE cards + Bands (v2.91, 13 Nov 2026):** the last two "When does the money run out?" cards
  now show broke % like the others ("Broke if I stop today" = 1 - res.today, "... in 1 year" =
  1 - res.in1; they showed the success rate before). A **Bands** pill on the FIRE chart
  (`FIRE_V.ci`, saved with the view) swaps the scenario lines for 50 / 75 / 95 % confidence
  bands (P25-P75, P12.5-P87.5, P2.5-P97.5) with the median and average lines on top.
- **Query Year pick (v2.90, 13 Nov 2026):** a **Year** dropdown after "Last Y" in the Query date
  presets (`#qYear`) sets 1 Jan - 31 Dec of the picked year. It lists every year from the first
  transaction (TX_MIN) to this year, newest first, and shows the year when such a range is set.
  Since v3.83 a **Month** dropdown next to it picks one whole month (see v3.83).
- **FIRE pill (v2.89, 13 Nov 2026):** the line is now a **FIRE** on/off pill next to R12M on
  Trends (`#cfFire`, `cfFire`), off by default, kept on the device (localStorage fs2-cf-fire-v1).
- **Laptop Plan tools behind âš™ (v2.87, 13 Nov 2026):** the laptop Plan toolbar now shows only the
  Saved note, the Î” savings chip (when on) and the small âš™. Every tool (Î” month / Î” year, Î” start
  from archive, Highlight changes, actual, Expand / Collapse all, Show all months, Undo) and the
  settings (savings targets, forecast / vests) are in the same Options panel as the phone
  (`planOptsHtml`), opened as a box at the top right (`.popts.dsk`). The old pills, "âš™ Settings"
  and "â‹¯" buttons and the settings block under the table are gone.
- **Plan row fills (v2.86, 13 Nov 2026):** groups, labels and details have three clearly
  different neutral fills (group #24324f, label #141c2e, detail #070b13; year columns a bit lighter).
  Still no per-category colours.
- **Phone 12M avg (v2.85, 13 Nov 2026):** the 12M avg column on the phone Plan page is centred
  with 8px right padding, and the Plan table's scroll bar is hidden, so it no longer covers the numbers.
- **Plan taps (v2.84, 13 Nov 2026):** a tap anywhere on a group or label name cell (not only the
  small arrow) opens / closes it; + and other buttons in the cell keep their own action. The phone
  Options button is now a small icon-only âš™ (12px, aria-label "Options").
- **Chart dates reset (v2.83, 12 Nov 2026):** the saved chart range moved to localStorage
  fs2-nwrange-v2, so dates picked before (e.g. on the phone) are dropped once and every device
  opens on the new default.
- **Chart default dates (v2.81-v2.82, 12 Nov 2026):** the net worth chart now opens on Jan 2018
  to Dec of NEXT year (forecast months included; v2.81 stopped at Dec of this year). The dates panel still
  sets any other range, and Reset goes back to this default.
- **Plan settings button (v2.80, 12 Nov 2026):** on the laptop the Savings targets and Forecast
  settings (stock vests) boxes no longer sit under the Plan table all the time. A 'âš™ Settings'
  button in the tools row shows or hides them (closed by default, saved per device in
  localStorage fs2-plan-set-v1), like the phone's Options sheet.
- **No drag hint (v2.78-v2.79, 12 Nov 2026):** the idle 'drag the line' hint is gone. v2.78 added
  small white year labels on the chart; v2.79 removed them again at Stefano's request.
- **Taller chart, no legend (v2.77, 12 Nov 2026):** the net worth chart takes the whole hero
  card width (190px tall on the laptop, 130px on the phone). The net worth number and the
  LIVE time sit on top of the chart, top left, with no background (clicks pass through to
  the scrubber). The Net worth / Money put in legend is gone. Plan on the phone: every body
  row is the same height (46px) and long names stop at 2 lines.
- **Capgain by month (v2.76, 11 Nov 2026):** the tax on gains (CAPGAIN / ApprecTaxes) was
  one row in Jan 2018 (~-33K), so the early net worth looked negative. Data â†’ "Spread
  Capgain by month" writes one row per month (ids `cg`+YYYYMM): minus the change in
  26% Ã— the positive gains (balance âˆ’ money put in) of every VARIABLE holding at that
  month end. This month uses the live tax, so today's total stays the same. Order: Archive
  file downloaded â†’ old rows + date saved in `settings.capgainUndoj` (and localStorage
  `fs2-capgain-undo-v1`) â†’ new rows written â†’ old rows deleted. "Spread again" re-runs up
  to today (same ids). "Undo: back to one row" deletes every `cg` row and writes the
  original row(s) back unchanged. The live Capgain overlay on Net Worth is unchanged.

### Query (past transactions, filters, ranked views, drill-down)
The **Query** page, added 10 Oct 2026, modelled on the sheet's `QUERY` tab (its criteria
column, the Sum / Average cells, and the ALL TRANSACTIONS / GROUPED BY MONTH / LABEL /
DETAIL / ACCOUNT / TRENDS / FIELD OCCURRENCES blocks).
- **Data:** one row per DB transaction (date from `YEAR` / `MONTH` / `DAY`, `ACCOUNT`,
  `LABEL`, `DETAIL`, `TYPE`, `CATEGORY1`, `CATEGORY2`, `VALUE`), read the first time the page
  opens with a second gviz query without `group by` (`txURL()`: `select A,B,C,H,J,K,P,R,S,I`,
  VALUE last; ~0,9 MB, ~68 KB gzipped, 12.910 rows on 10 Oct 2026). `txOk()` checks the answer
  (every header, VALUE last, plain numbers); if it fails, the full export is read and the
  letters re-learned into `finance-sankey-txcols-v1` (`learnCols(head, TX_COLS)`). The sheet's
  blank formula rows (no year, `TYPE` `#N/A`, no VALUE) are skipped. `TAXES` rows with
  `DETAIL` `ApprecTaxes` count as **Appreciation**, as in the Sankey (not cash flow).
- **Cache and refresh:** the rows are kept in localStorage (`TxCache`,
  `finance-sankey-tx-v1`, strings in one table + a flat number array, ~0,4M characters), so a
  return visit draws at once. **Since 18 Oct 2026 the rows follow the DB fingerprint**
  instead of their own 10-minute poll: the cache records the DB state they were read after
  (`txDb`), and while that matches the data on screen (`txCurrent()`, `sameFp()`) the ~1 MB
  read is skipped. They are re-read only when a DB check finds new data (and the Query or
  Savings page is on screen, Savings uses them for its to-the-day comparison bar), or when
  the cached copy has no match yet. A DB check that confirms the same state also confirms the
  rows (`txSnapAt`), via `syncTx()`. While a DB check is in flight the rows wait for it, so
  the two reads never race. Same content = nothing redrawn. Nothing else is sent anywhere.
- **Filters** (collapsible panel; collapsed it shows a one-line summary). No instruction
  text on the page (removed 10 Oct 2026, the controls explain themselves):
  - **Dates:** From / To date pickers (day precision, both included, swapped if reversed)
    plus presets `All | This M | Last M | YTD | T12M | Last Y` (T12M = the 12 complete months,
    like elsewhere); the matching preset lights up.
  - **Type:** `Income | Expenses | Taxes | Transfer | Apprec.`, default the cash-flow three.
  - **Search** = words as chips. Typing filters live (200 ms pause); Enter or comma turns the
    typed words into chips, each with an `Ã—`; Backspace in the empty box removes the last chip.
    While typing, up to 8 **suggestions** (labels, details, accounts containing the text,
    matching start first, then most used, the match highlighted) drop down; tap one (or arrow
    keys + Enter) to add it as one chip. Since v3.96 the **AND | OR** pills pick the rule: AND = every chip must appear; OR = any chip is enough. Since v3.97 a chip matches a whole word only; text still being typed matches anywhere. With AND, every chip must appear (substring, any case) in the
    row's account, label, detail, type, group or category 2.
  - **Pickers** (added 10 Oct 2026, replaced the typed `%` / `!` / comma syntax): one button per
    field, **Label, Detail, Account, Group, Category 2**, showing `Any`, the picked value,
    `HOLIDAYS +2`, or `Not T` (red). Green when set, an `Ã—` clears it. A tap opens the picker:
    a popover under the button on desktop, a bottom sheet over a dimmed page on a phone. Inside:
    `Only | Except`, `Clear`, a `Find` box, then every value still reachable under the OTHER
    filters, biggest `|sum|` first (picked ones on top) with a hint (a label's group, a detail's
    label), its count and its sum. Ticks apply at once (the picker stays open), `Pick shown`
    ticks everything Find leaves, Enter in Find toggles the first match, `Done` / Esc / a tap
    outside closes. The lists cascade (Label HOLIDAYS -> Detail lists the trips). A picked
    value with nothing left under the other filters stays listed, greyed, so it can be unticked.
    Groups and category 2 read as words (`Needs`, `Work income`, `Non-food`); details keep the
    sheet's spelling.
  - **Amount:** `All | Out | In` (negative / positive values), Min â‚¬ and Max â‚¬ on the
    **absolute** amount (`1.000`, `1000`, `12,5` and `1k` all work; a box that does not parse
    turns red and is ignored), and quick minimums `â‰¥100 | â‰¥500 | â‰¥1K` (tap again to clear).
    Out + â‰¥500 = every transaction of -500 or less.
  - **Reset** clears every criterion and the drill trail (types back to the cash-flow three),
    keeping the view and the sorts.
- **Cards:** Sum (sub-line `in X Â· out Y` when both signs are present, else the date range),
  Transactions (count, with the number of labels and details), Average (per transaction)
  and Per month (sum / calendar months of the date window, clamped to the data).
- **Views** (pills with their row counts; on a phone "Transactions" reads "Tx"):
  - **Transactions:** Date, Label, Detail, Account, Value (signed, green / red), newest first;
    300 rows, then `Show 500 more`. Values are always in full euros (K would turn them to 0K).
  - **Months / Labels / Details / Accounts:** rank, name (labels show their group, details
    their label, as a muted hint), Count, Avg, Sum, a bar (one scale per view) and Share (of
    the same-sign total). A **Total** row on top.
  - **Sort** (select, or click a header): grouped views `By size` (default: `|sum|`, so with
    expenses the most negative month / label comes first and with income the most positive),
    `Negative first`, `Positive first`, `By count`, `By average`, `By name` (Months: `By date`,
    newest first); Transactions `Newest first`, `Oldest first`, `By size`, `Negative first`,
    `Positive first`. Clicking Sum / Value cycles size -> negative first -> positive first.
- **Drill-down:** a row click (or Enter) adds its value as a criterion and opens the next
  view: **Months -> Labels -> Details -> Transactions**, **Accounts -> Labels**. A level whose
  field is already pinned to one exact value is skipped (Label HOLIDAYS set: a month opens its
  Details). The previous query goes on a back stack: a `â€¹ Back` pill and a crumb trail
  (`Months â€º Nov 2025 â€º HOLIDAYS â€º Weekend`, any crumb jumps back there), and Esc steps back
  (not while typing in a field; with a picker open, Esc closes it first). A drill sets the
  matching picker, so its button shows the value. The criteria, view and sorts are kept in
  localStorage (`finance-sankey-query-v2`: `words`, `f[field] = {sel, not}`, `sign`, `min`,
  `max`; the old v1 key with the typed syntax is deleted); the trail is not.
- **Toggles:** K applies to the cards and every sum; Avg/m is hidden (Per month is a card).
  The Sankey exclusions do **not** apply here: the criteria are explicit.
- The view pills and the sort stay on screen while scrolling a long list (sticky `.qbar`).
- **Phone:** the picker buttons go two per row (Category 2 full width), boxes use 16px text so
  iOS does not zoom on focus, the date pickers and Min / Max share the width, the quick
  minimums fill a row, pickers open as a bottom sheet with larger rows (the Find box is not
  auto-focused, so the keyboard does not cover the list), Count / Avg move under the name
  (`12 tx Â· avg -40 Â· Wants`), and the transactions show `Detail Â· Account` under the label.
- Reconciled 10 Oct 2026 against a Python reference built straight from the sheet CSV:
  8.121 cash-flow transactions, sum 366.711; top expense month Nov 2025 (-5.764), top income
  month Nov 2024 (32.669).
- Code: pure `parseTx()`, `qNum()`, `qAmountFn(sign, min, max)`, `queryRows(tx, q)` (rows +
  the cascading picker lists with count / sum / hint, one pass with a bit per criterion),
  `queryGroup(rows, by)`, `querySort()`, `querySortTx()`, `txURL()`, `txOk()` (all in the test
  shim); `fetchTx()`, `refreshTx()`, `ensureTx()`, `TxCache`, then `q` state, `qIndexTx()`
  (detail spellings + suggestions), `qInit()`, `syncQControls()`, the search chips
  (`qAddWords()`, `qSuggRender()`), the pickers (`qOpenPop()`, `qRenderPop()`, `qPopSync()`,
  `qPlacePop()`, `qClosePop()`), `qDrill()`, `qBack()`, `renderQuery()`.
  Check: `_verify_query.py [shot]` (untracked, 79 checks incl. pickers, chips, amount).

### Years of Life Paid (net worth / T12M expenses)
A monthly line chart, the **Years Paid** page. Added 9 Oct 2026.
- **Metric:** `years = month-end net worth / expenses of the 12 months ending that
  month`, i.e. how many years the current net worth would pay at the last 12 months'
  spending. One point per month, from the first month with 12 months of cash-flow
  history (`META.minMi + 11`, Dec 2018) to the **last complete month**, so the last
  T12M expenses equal the Expenses card in the default T12M view (Sep 2026: 460.166 /
  52.960 = 8,7 years). Net worth is the same month-end series as the hero sparkline
  (running sum of every holding, earlier rows carried into the opening balance), so
  early points can be negative (Dec 2018: -2,8).
- **Now point:** when live prices are in (`LIVE`), one extra point at the end = live
  net worth (the hero value) / the T12M expenses of the last 12 complete months, drawn
  as a ring. Without live prices the line ends on the last complete month.
- **Expense flags:** the `Expenses` pill in the section header opens a checkbox list
  under the chart, one row per expense label with its T12M amount, grouped by macro
  group in Sankey `ORDER` (Needs, Wants, Liberality, Taxes) and Stable_Order inside a
  group. A group checkbox flags / unflags all its labels (indeterminate when mixed);
  `Select all` / `Select none` act on every label. A note on top shows `Counted X of Y
  Â· T12M <period>`, and the pill reads e.g. `Expenses 16/17` while some are off. Flags
  are kept in localStorage (`finance-sankey-ylp-off-v1`, the list of labels NOT
  counted), so they survive a reload. All labels count by default.
- **Exclusions:** an entry excluded from metrics in the Sankey (label or macro group)
  is out of this chart too; in the flag list it shows struck through and locked, and
  Select all / none leave it alone. "Include all" in the controls row brings it back.
- **Toggles:** window-independent (ignores the range bar, signature check like the
  other charts, so dragging does not rebuild it). K applies to the tooltip and the
  flag amounts; Avg/m changes nothing (the value is a ratio of years).
- **Display:** y axis in years (1 / 2 / 5 steps, `0y` line stronger), one x label per
  January, last value labelled at the right end (`8,7y`). Hover / tap snaps to the
  nearest month: a dot on each series and a tooltip with years paid, net worth and T12M
  expenses (+ per month), each with its colour swatch, plus "N expenses not counted"
  when flags are off. No legend.
- **Background series (added 10 Oct 2026):** behind the years line, shapes only (the
  values are in the tooltip, there is no second axis):
  - **Net worth** (blue `YLP_NW` area + thin line), on a â‚¬ scale whose zero sits on the
    years zero line and sized so the whole series fits (`kNw` = the larger of max net
    worth / top of the axis and min net worth / bottom of the axis). Since years =
    net worth / expenses, both cross zero in the same month.
  - **T12M expenses** (orange `YLP_EX` thin line + very light area), on its own scale:
    the peak sits at `YLP_EXP_H` = half of the positive height, so the trend reads as a
    band under the other two. Both follow the expense flags and the Sankey exclusions,
    like the years line.
- **No red for negatives:** each series keeps its own colour below zero too (a red
  below-zero variant was tried on 10 Oct 2026 and reverted at Stefano's request). Drawn at the frame's
  real pixel width, redrawn on resize. Phone: the flag list is one column.
- Code: pure `ylpSeries(data, holds, minMi, lastMi, off, excluded)` (exported in the
  test shim) returns `[{mi, nw, exp, years}]`; `renderYlp()` draws the chart and the
  flag list; `NW_NOW` (set in `buildNetWorth()`) carries the live net worth.
  Check: `_verify_ylp.py` (untracked) compares every month against a Python
  reference computed straight from the sheet CSV, plus flags, groups, Select all /
  none, persistence, Sankey exclusions, K, tooltip, the live Now point, and the
  background series (one point per month, drawn behind the line, net worth on the same
  side of zero as the years line, expenses peak at half height, no red anywhere).

### Period Comparison (A vs B, what went up and down)
A diverging change chart in table form, the **Compare** page, with a waterfall on top. Added Oct 2026.
- **Two periods**, each picked with a type + anchor select in the section header
  (`#cmpModeA` / `#cmpA` vs `#cmpModeB` / `#cmpB`):
  `T12M` = 12 months ending on the anchor month, `YTD` = January to the anchor month,
  `Year` = a calendar year (the current year runs to today), `Month` = the anchor month.
  Anchors run from the current month back to the start of the data (a T12M never starts
  before the first month). Nothing after the current month is counted.
- **Defaults:** A = T12M on the last complete month (Oct 2025 - Sep 2026 on 5 Oct 2026),
  B = the 12 months before it. Changing A's type resets both sides: B takes the same
  type, one year earlier (Month: the month before; Year: A = last complete year, B = the
  year before). Changing B's type re-defaults B against A; anchor picks stick.
- **Rows:** totals on top (Income, Expenses, Savings, Safe savings; the savings rows
  carry `A% vs B%` of income / of safe income as a sub-line), then the Sankey groups in
  `ORDER` (Work income, Non-work income, Needs, Wants, Liberality, Taxes, ...),
  **collapsed by default**. Tap a group for its labels, tap a label marked â–¸ for its
  DETAIL sub-categories (only labels with more than one). Expand all / Collapse all
  above the table. Rows zero in both periods are hidden. Leaf names are shown as in the
  Sankey (upper case).
- **Columns:** change bar (right = went up, left = went down), Î” = A - B, % change vs B
  (`new` when B is zero, `>999%` above that), then the A and B values with a short period
  header (`Oct 25â€“Sep 26`, `Janâ€“Sep 26`, `2025`, `Sep 26`). **Colour = good or bad for
  savings**, not direction: income / savings up and spend down are green, the opposite
  red. Totals have their own bar scale; groups, labels and details share one.
- **Sort:** the `By Î”` pill (on by default) orders labels and details inside each group
  by the size of the change; off = Stable_Order (same as the Sankey).
- **Toggles:** independent of the range bar. `Avg/m` divides each period by **its own**
  month count (months with data), so periods of different length compare (headers then
  read `/m`); `K` applies. Exclusions: totals and group rows drop excluded entries,
  excluded rows stay listed but greyed, with an "N excluded" note above the table.
- **Phone:** the A / B columns move under the name as `A vs B`, the selects share the
  width, no sideways scroll.
- Code: pure `periodSums(data, detail, f, t)` and `comparePeriods(data, detail, pa, pb,
  excluded)` (both in the test shim), plus `cmpRange()`, `cmpAnchors()`,
  `cmpDefaultA/B()`, `syncCmpControls()` and `renderCompare()`. `renderCompare()` runs
  from every `build()` but only redraws when its inputs change (signature check), so
  dragging the range bar does not rebuild it.
- Reconciled 5 Oct 2026: A = 101.468 income / 52.960 expenses, equal to the T12M cards.
- **Waterfall (added 24 Oct 2026):** above the table, a waterfall shows how period B
  became period A. Top level: **Savings B** (blue) -> one floating step per Sankey group,
  sized by its **effect on savings** (income up or spend down = step up, green; the
  opposite = step down, red) -> **Savings A** (blue). Dashed lines join the steps.
  - **Drill down:** tap a group step (blue label) for its labels (group B -> label
    changes -> group A, green / red = good / bad for savings as in the table); tap a
    label that has DETAIL sub-categories for those. A breadcrumb (`SAVINGS â€º WANTS â€º
    HOLIDAYS`) goes back up. Drilling also opens the same rows in the table. Keyboard:
    steps are focusable, Enter / Space drills. Hover shows `A vs B -> effect`.
  - Follows the period picks, `By Î”` (on: steps by size of change; off: Sankey order),
    Avg/m, K and exclusions (excluded entries are left out, like the totals). Zero
    steps are hidden; past 12 steps the rest fold into `Other (n)`; if DETAIL does not
    add up to its label, an `Unsplit` step closes the gap.
  - **View switch (24 Oct 2026):** `Savings | Income | Expenses` pills left of the
    breadcrumb (`cmpWfTop`). Expenses = total expenses B -> one step per expense group
    (spend up = red step up) -> total expenses A; Income likewise with income groups.
    Drilling works the same from any view; the breadcrumb root names the view.
  - **Values always shown:** each bar keeps a slot of at least 46px; when the bars do not
    fit, the chart scrolls sideways (`.wfscroll`) instead of shrinking or hiding values.
    `#cmpwfsvg` sets `width:auto` to beat the global `svg{width:100%}`.
  - Narrow slots: labels slant, values shorten to `96,7K`.
  - Code: pure `wfSteps(start, end, items, bySize, cap, isZero)`, state `cmpWf = {g, l}`,
    built inside `renderCompare()` (`wfHtml`, `#cmpwfsvg`); width is in the signature and
    the resize handler calls `renderCompare()`. Check: `_verify_wf.py [html] [shot]`
    (untracked; start + steps = end at every level, ends equal the table, drill + crumbs,
    Avg/m, K, range bar has no effect).

### Cash Flow vs Savings (yearly bars + savings-rate lines)
One column per calendar year, **actuals only**: first year of data up to the
current month (rows dated after today are ignored, no forecast years). The current
year is labelled `YTD` under its year; any other part year shows its month count.
- **Comparison bar, to the day (added 17 Oct 2026):** a faded reference bar sits a bit
  right of the current period (one slot + 0.2 of a slot of extra gap, `LYG`) and covers
  the **same days one period back**, cut at today's date:
  - **Year view:** last year 1 Jan to today's date, `2025` / `YTD` next to `2026` / `YTD`
    (on 17 Oct 2026: 1 Jan - 17 Oct 2025). Its savings-rate points are hollow and **not
    joined** to the lines; a click drills into last year.
  - **Month view of the current year** (when the current month is on screen): last month
    from the 1st to today's day, capped at its length, `Sep` / `1â€“17` next to `Oct` / `MTD`
    (on 31 Mar the February bar is 1-28). No rate point (same rule as MTD) and no click,
    since the Month detail shows whole months; hover / tap shows the tooltip.
  - Tooltip heads `2025 YTD (1 Janâ€“17 Oct, last year)` / `Sep 2026 1â€“17 (last month,
    same days)`. Follows the picker (series mode), exclusions, Avg/m (divided by its own
    months) and K. A past year's month view has no comparison bar.
  - **Data:** the sheet totals (`DATA`) are monthly, so the window is summed from the
    **transactions** (the Query page's `TX`, which carries the day): pure
    `cfDayData(TX, loDk, hiDk)` returns DATA / DETAIL-shaped rows with the same cash-flow
    rules as `aggregate()` (checked key by key against a whole month). The Savings page now
    loads TX too (`ensureTx()` from `renderCashBars()`, cached copy first; since 18 Oct 2026
    it is only re-read when the DB fingerprint moves, see the Query page "Cache and refresh").
    The bar is only drawn once TX was confirmed after the window's end (`txSnapAt`: the cache
    stamp, each successful read, and each DB check that finds the same sheet state as the
    rows), so an old cached copy never shows a short window; it appears when the background
    check lands (`refreshTx()` / `syncTx()` redraw the chart, `txVer` / `txSnapAt` / today are
    in the chart signature).
  - Code: in `renderCashBars()` the row is built with `cashFlowByYear()` on the
    `cfDayData()` rows, appended to `rows` flagged `ly` (with `lo` / `hi` as yyyymmdd) and
    placed by `pos()` at `lyAt`; `cfSeriesByYear()` reads the same rows for the picker
    (`serOf()`). The current bars (YTD / MTD) still come from `DATA`.
  - Check: `_verify_cfly.py [shot]` (untracked, 30 checks: sums vs TX to the day,
    position, rate points, Avg/m, series, drill, no click in month view, exclusions,
    stale-TX gate, `cfDayData` vs `DATA`).
- **Bars up = income**, stacked **Safe** (Base + TFR + Food tickets, dark green),
  **Stocks** (mid green), **Other** (every other income, light green). Total on top.
- **Bars down = expenses**, stacked **Needs / Wants / Liberality / Taxes** (dark to
  light red; an "Other exp." tier appears only if the sheet has one). Total below
  in red. Taxes are included, so the totals match the Expenses card and the Sankey
  (the original sheet chart this replicates left them out, about 1 point of rate).
- **Lines** in their own band above the bars, with their own % scale:
  **Saved % income** = (income - expenses) / income (solid, label above) and
  **Saved % safe** = (safe income - expenses) / safe income (dashed, label below).
- **Toggles:** `Avg/m` divides each year by the months of that year present in the
  data (same rule as the detail panel's Yearly trend), `K` applies to every label.
  Rates do not change with Avg/m. Like the Yearly trend it ignores the range bar.
- **Exclusions count:** an entry excluded from metrics (income or expense leaf, or a
  macro group, same `deselected` keys as the Sankey) drops out of the bars and both
  rates; "Include all" restores it. `renderCashBars()` runs from every `build()` but
  only redraws when data, exclusions, Avg/m, K or the width changed (signature
  check), so dragging the range bar does not rebuild it.
- **Drill-down picker (`#cfpath`, a row under the chart title, 17 Oct 2026):** replaces
  the old single 117-entry select. One short select per level, `â€º` between them, and
  each level lists only the children of the level above:
  1. **Category** (`#cfSel1`, 12 entries): `Overview` (the stacks + savings % lines),
     then Income (Total income, Safe income, Work income, Non-work income), Savings
     (Savings, Safe savings, which can go negative and then draw downwards in red),
     Expenses (Total expenses, Needs, Wants, Liberality, Taxes).
  2. **Label** (`#cfSel2`): appears once a macro category is picked. `All needs` (= the
     category itself) first, then its labels. Totals have no level 2.
  3. **Detail** (`#cfSel3`): **only on demand.** Appears for a label with more than one
     DETAIL sub-category as a dashed, muted `+ Detail` select; it only lists the details
     when opened. Once a detail is picked it turns green and its first entry becomes
     `All housing` to step back. Income leaves never have a level 3.
  Any entry other than Overview plots one bar per year, and **the savings % lines
  disappear**. Changing a higher level drops the levels below it (Needs â€º HOUSING â€º Rent,
  then Wants on level 1 = all wants). Picked levels turn green. Labels and details use the
  Stable_Order rank. On phones the path stays on one row (the selects shrink, the open list
  still shows full names). Avg/m and K apply; the tooltip shows the value and its share of
  that year's income (Safe savings: of safe income); a macro group is named plainly
  (`Needs`, was `All needs`).
  - Exclusions in series mode: totals honour every exclusion, a group honours the
    exclusions of its own leaves (not of itself, since you picked it), a label or a
    detail ignores exclusions. Avg/m month counts never change with exclusions.
  - Code: pure `cfSeriesByYear(sel, DATA, DETAIL, lastMi, excluded)` (exported in
    the test shim) returns `{year: value}`; `buildCfOptions()` rebuilds the tree
    once per data load (`CF_OPTS` = key -> label / colour / share base, `CF_L1` = the
    level-1 entries per optgroup, `CF_KIDS` = key -> child keys, `CF_UP` = child ->
    parent) and keeps the pick across refreshes when it still exists. `cfSel` is still
    the one picked key (the deepest level), so the chart, R12M and Month detail code
    read it unchanged. `cfPathOf(key)` walks `CF_UP` to the top, `renderCfPath()` draws
    the three selects from `cfSel`, `cfPick(key)` is the single entry point (one
    `change` listener on `#cfpath`). Since v3.85 a **Search** box (`#cfFind`) at the end
    of the row finds any entry by name and calls `cfPick(key)`. Check: `_verify_cfpath.py [shot]` (untracked, 40
    checks: level contents, show/hide per level, the `+ Detail` ask state, step back,
    sibling switch, category = sum of labels and label = sum of details every year,
    refresh keeps the path, Month detail opens the picked detail's label, R12M, phone fit).
- **Month drill-down (added 5 Oct 2026):** click a year (touch: tap shows the
  tooltip, a second tap on the same year drills; keyboard: Enter) to see that year's
  months as the same bars, Jan..Dec in 12 fixed slots (missing months stay blank,
  the in-progress month is labelled `MTD`). Works in Overview and with any picker
  entry, honours exclusions and K; Avg/m changes nothing (a month is one month).
  The savings % lines become monthly rates: their scale stops at -100% so one bad
  month does not flatten the band, and the in-progress month gets no point (its
  rate is noise early in the month; the tooltip still shows it). A green
  `â€¹ YYYY` pill left of R12M (or Esc) goes back to the years; turning R12M on
  leaves the drill. The year tooltip ends with a muted "Click for months" hint.
  Code: `cfDrill` state; `cashFlowByYear()` and `cfSeriesByYear()` take a `bucket`
  that may return `null` to skip a row (`mi=> year(mi)===Y ? mi : null`).
  Check: `_verify_cfdrill.py` (untracked): months sum to the year (2024: 143.076 /
  36.891), back pill, touch double tap, Esc, R12M reset, series mode.
- **Month detail (added 10 Oct 2026):** in the month view, clicking a month (touch: a
  tap; keyboard: Enter) opens the **Month detail** overlay with that month's income and
  expenses in full. Independent of the picker and R12M (those stay year-level). It holds:
  - **Four cards** on top: Income, Expenses, Savings, Safe savings (same definitions and
    red-when-negative rule as the Cash Flow cards; the Savings sub-line is the % saved).
  - **A table** of every income group and expense group (Needs, Wants, Liberality, Taxes)
    with their labels, **biggest first**: value, a bar (one shared scale, the biggest
    non-excluded label is full width), and the **share of that month's income**. A label
    that has a `DETAIL` breakdown opens its sub-categories on tap (â–¸), shown as indented
    muted rows (same drill-down pattern as the net-worth table), biggest first with their
    own bar and share; a group header collapses its labels. Expenses are separated from
    income by a heavier rule. A label is drillable when its DETAIL breakdown **adds
    something**: `comparePeriods()` carries the details when the period has more than one
    distinct sub-category, OR a single one whose name differs from the label. So a lone
    DETAIL equal to the label (Groceries -> Groceries, Food, Restaurants, ...) is not
    drillable, but a single named one is (Holidays -> Weekend in Sep, -> Argentina-Jan27
    in Oct), which is why Holidays now expands every month, not only when there are two or
    more trips. `renderMd()` then shows the arrow for `l.details.length > 0`.
  - **Navigation:** `â€¹` / `â€º` (or the â† / â†’ arrow keys) step month by month, clamped to
    the data; the chart behind follows the year. **`Cash Flow â€º`** opens that month in the
    Cash Flow Sankey (sets Month mode + the range window, switches to the Cash Flow page).
    Closes with Close, Esc, a click outside (except on the Avg/m / K pills), or a page
    switch. The entry picked in the chart's drill-down path is highlighted (gold); if it was a
    DETAIL, its label opens.
  - Honours exclusions (greyed rows, out of the totals, an "N excluded" note in the
    subtitle) and K; Avg/m does nothing (one month). Built from the pure
    `comparePeriods()` with the same month as both periods; `renderMd()` runs from every
    `build()` so a data refresh, an exclusion or a K toggle updates the open overlay.
  Code: `mdMi` state, `openMd()`, `renderMd()`, `mdGo()`, `openMonthInCashFlow()`,
  `closeMd()`, overlay `#mdetail`. Check: `_verify_mdetail.py` (untracked): cards vs a
  Python per-month reference, label/detail expand, group collapse, prev/next + arrows,
  K, exclusion, the Cash Flow jump, Esc and page-switch close.
- **R12M pill (right of the chart title):** swaps the yearly bars for a **rolling 12-month
  stacked area chart** with one point per month, from the first month of data to the
  **last complete month** (so the last point equals the T12M cards, e.g. Sep 2026 =
  101.468 income / 52.960 expenses). Each point = sum of the last 12 months, so 2018
  ramps up from zero; with **Avg/m** it is that sum / 12. Translucent ("blended")
  layers with a solid edge, y grid with values, one x label per year. What is
  stacked follows the picker:
  - Overview: income tiers up (Safe / Stocks / Other), expense groups down, plus the
    rolling Saved % income (solid) and % safe (dashed) in a band above, last value
    labelled at the right end.
  - Total income, Safe income, an income group: its income leaves.
  - Total expenses, a macro group: its labels.
  - **Stack order = Sankey order:** macro groups in `ORDER` from the zero line up
    (Needs at the bottom, then Wants, Liberality, Taxes; Work income below
    Non-work income), Stable_Order inside each group (biggest at the bottom of its
    group). When several groups are stacked (Total expenses / Total income / Safe
    income) each layer is tinted with its Sankey group colour (Needs blues, Wants
    oranges, Liberality purples, Taxes reds), darker at the bottom of the group, so
    the groups read as blocks; a single group or a label's details use the palette.
    **Every label keeps its own layer**: small ones are no longer folded into an
    "Other (n)" layer (removed Oct 2026, `CF_ROLL_MAX` is gone); only layers that are
    zero over the whole axis are dropped. With one group, colours come from the
    12-colour palette, then golden-angle hues. Past 12 entries the tooltip lists the
    layers two per line so it stays on screen.
  - A label: its DETAIL sub-categories.
  - An income leaf, a detail, Savings, Safe savings: one signed area.
  Exclusions follow the picker rules above. Hover / tap snaps to the nearest month
  with a guide line; the tooltip lists every layer (value and % of the stack; in
  Overview the income, expense and savings split with both rolling rates). Pure
  helpers `cfRollLayers()` and `rolling12()` are exported in the test shim; the
  yearly helper `cfSeriesByYear()` takes an optional `bucket` (`mi=>mi` for monthly).
- **No legend.** The colour keys show only in the hover (desktop) / tap (phone)
  tooltip: a swatch per tier, the solid / dashed line keys next to the two rates,
  plus total and safe savings and an "N excluded" note. Tap elsewhere hides it.
- Drawn at the frame's real pixel width (`viewBox` = measured width, redrawn on
  resize), so text stays legible on phones without a sideways scroll; value labels
  shrink only when they would not fit their column.
- Code: pure `cashFlowByYear(DATA, lastMi)` (exported in the test shim) plus
  `renderCashBars()`; tiers and colours in `CF_SAFE`, `CF_INC`, `CF_EXP`. To change
  what counts as safe income, edit `CF_SAFE` (DB `DETAIL` names, upper case).

Every page stays hidden until the data has loaded, so no empty box shows next to the
skeleton (hero, table rows, controls, range, cards, Sankey).

**One shared column.** The hero card, the tables frame, the range bar, the
Income/Expenses/Savings row and the Sankey frame all use the same 26px left margin
and **940px max width**, so their left and right edges line up. The
totals row is a **4-column grid** (`.totals`: Income / Expenses / Savings / Safe
savings) with equal-height cards (reserved sub-line height); four across on phones
too, with tighter type (9px labels, 14.5px values).

**Sparkline scrubber:** the trend line (`#sparkbox`) is draggable. Mouse: hover
anywhere on it; touch / pen: tap or drag horizontally (`touch-action:pan-y`, so a
vertical swipe still scrolls the page). It snaps to the nearest month, draws a
guide line and a dot on the curve, and the middle of the label row shows
`Mon YYYY Â· value` (otherwise a muted "drag the line" hint). Leaving with the mouse
clears it. Values match the sheet's MONTHLYVIEW "NET WORTH (END OF MONTH)" row
(e.g. Jan 2018 âˆ’31.338).

**Investment gains strip:** a second row inside the hero card with three chips,
**This month / This year / All time**, each with â‚¬ gain and %. Read (read-only) from
the NETWORTH totals row (the row whose column A is `VARIABILITY`): H/I month, K/L
year, N/O all time, i.e. the sum of the per-holding deltas the sheet computes with
`GOOGLEFINANCE`. Fetched in the same `loadLive()` call (`NETWORTH!A11:O80`), stored
as `LIVE.inv`; the strip is hidden if the live read fails.

**Sparkline series:** running sum of every holding's flows per month, starting at
the cash-flow history start (`META.minMi`) with anything earlier carried into the
opening balance. It deliberately does NOT start at `META.allMinMi`, because a blank
sheet date parses as Dec 1899 and would flatten the line.

**Favicon:** an inline SVG data-URI `<link rel="icon">` in `<head>` (a mini Sankey:
green income bar splitting into needs / wants / savings bands on a dark tile), so
the tab, and a pinned Chrome tab, shows the app icon instead of the generic globe.
It is embedded, so the page stays a single self-contained file. Chrome caches
favicons, so after a change hard-refresh or unpin/re-pin the tab.

## What it shows

### Sankey (money flow)
`income sources â†’ Work / Non-work income â†’ Total income â†’ Expenses / Savings â†’
Needs / Wants / Liberality / Taxes â†’ category`.
- **Total income** is the central node (all income converges here). It then
  splits into a single merged **Expenses** node and **Savings** (the residual =
  income âˆ’ expenses âˆ’ taxes). Expenses then splits into the macro groups, which
  split into their leaf categories.
- **Mid nodes carry their monetary value** (Total income, Expenses, Savings and
  each macro group show the â‚¬ amount, plus % of income where relevant).
- **True-scale sizing, per comparison mode:** node/flow thickness uses a
  **fixed â‚¬ â†’ pixels scale**, so the whole diagram grows or shrinks with the
  absolute size of the selected period. The scale reference now adapts to the
  **Quick-set comparison mode** so the diagram is **consistent within a mode but
  readable across modes** (a single month no longer renders against a full-history
  reference and vice versa):
  - **Trailing 12 months** â†’ largest total income of any complete 12-consecutive-
    month window (falls back to the sum of all months when fewer than 12 exist).
  - **Single month** â†’ largest single-month income.
  - **Full year** â†’ largest calendar-year total income.
  - **All time** â†’ total income over the full history.
  Within a mode the reference is fixed, so shifting or resizing the window keeps
  euro-to-pixel sizing identical (two same-type windows are directly comparable);
  switching mode recomputes it. The **per month (avg)** toggle divides the active
  mode's reference by that mode's window length. Each reference is the *maximum*
  income of its mode, so the largest window fills the canvas and nothing clips;
  references are floored to a positive value so heights stay finite even with zero
  income. Implemented by `scaleReferenceFor(mode, monthly, refs)` reading the
  per-mode `META.refs` computed once in `aggregate()`.
- **Fixed category order (Stable_Order).** Categories keep the same slot whatever
  window is selected, so dragging the range bar shows each one grow or shrink in
  place instead of reshuffling. Leaves are ranked **once per data load** by their
  total over the **latest trailing 12 months**, then by all-time total (for
  categories absent from the last 12 months), then by name. Groups follow the fixed
  `ORDER` list (now including "Other income" / "Other"). The same rank orders the
  detail panel's breakdown and the hover preview. Helpers: `stableRank()` (built at
  the end of `aggregate()` into `RANK`) and `rankCmp()`.
- **Labels never run over the diagram.** Leaf names are **clipped with an ellipsis**
  to the gutter they live in (the full name stays as a hover/long-press tooltip),
  mid-node labels are clipped to the gap between two layers, the gutters were
  widened (152 / 200), and the minimum slot per node went from 22 to 27 so two
  adjacent labels always clear each other, including at the larger mobile font.
- **Click any entry â†’ detail panel.** Clicking or tapping a node (income leaf,
  income group, expense macro group, expense leaf, or the Total income / Expenses /
  Savings hubs) opens one overlay with:
  - **Breakdown:** a **nested Sankey** of what that entry is made of â€” an expense
    category breaks into its `DETAIL` sub-categories, a macro group or a hub breaks
    into its leaves. Rows are clickable, so you can keep drilling; a breadcrumb
    walks back up.
  - **Monthly trend:** the month-by-month bar chart for that entry (one bar per
    calendar month in the window, zero-height where there is no activity, values
    honouring the K toggle, empty-state message when there is nothing). Entries with
    nothing to break down (income leaves, detail rows) open straight on this view.
  - **Yearly trend:** the same bar chart rolled up to **one bar per calendar year,
    all-time**. Unlike every other view it is **window-independent**: it always
    spans the first year in the sheet (2018) to the latest, so you see the whole
    history side by side no matter what the period selector says. Years with no
    activity still get a zero bar, so the axis stays continuous. Labels are
    horizontal (not slanted) and bars are wider, since there are only a handful.
    With **per month (avg)** ticked, each year shows its own per-month average
    (year total Ã· months of that year present in the data), which keeps the
    current, part-complete year comparable to the closed ones. Subtitle reads
    `<total> Â· <first year> â€” <last year> Â· all time`.
  - **Exclude from metrics / Include in metrics:** the only way to take an entry out
    of the numbers, so a tap on the diagram no longer silently changes the totals.
  The panel follows the top period selector (window, mode, per-month toggle) without
  tearing down the Sankey, and closes with the button, `Esc`, or a tap outside. The
  Yearly trend is the exception: it ignores the window by design (the per-month
  toggle still applies to it).
- **Interactive exclusion:** excluded entries render greyed and de-emphasized
  (reduced opacity, grayscale) as still-tappable stubs, and are out of node/flow
  sizing and the totals. Exclusion is kept by category identity, so it **survives
  period changes**. A **"N excluded Â· Include all"** pill appears in the controls row
  whenever something is excluded, so exclusions are always visible and reversible in
  one tap. Nothing excluded = everything counted.
- **Selection-aware totals & savings %:** the Income / Expenses / Savings cards
  and the **savings percentage** recompute from the current selection. Savings % =
  (selected income âˆ’ selected expenses) Ã· selected income Ã— 100, to one decimal
  (negative allowed); when selected income is zero (e.g. all income deselected) it
  shows a `â€”` placeholder instead of dividing. Helper: `savingsPercentage()`.
- **No per-name chart glyphs.** The small bar-chart icons that used to sit next to
  every label are gone; the monthly trend moved into the detail panel above. Trend
  series come from `monthlySeries(kind, category, miF, miT, DATA, DETAIL)` for
  leaves and details, and from `seriesOf(p, miF, miT)` for groups, the hubs and
  Savings (savings per month = income + expenses, since expenses are stored
  negative). `seriesOf()` defaults to the active window; the Yearly trend calls it
  with `allTimeSpan()` (`[META.minMi, META.maxMi]`) and folds the result with
  `bucketByYear(points) -> [{year, mi, value, months}]`. Both views then paint
  through one shared `renderTrend(p, bars, opts)` that takes
  `[{label, value}]` plus `{rotate, maxBarW}`.
- **Hover an expense category** (desktop) for a quick floating preview of its detail
  breakdown, each detail with its % of the category. It is a preview only â€” click to
  get the full panel.
- Totals cards on top: **Income, Expenses, Savings, Safe savings**, each with its %
  of income. **Safe savings** = safe income (Base + TFR + Food tickets, `CF_SAFE`)
  minus expenses, sub-line `% of safe` (one decimal); it follows the window, Avg/m
  and exclusions like the other cards (safe income is read from the
  selection-adjusted income leaf links), and turns red when negative. **Savings** is
  always shown too (it used to disappear when savings were <= 0, e.g. in This M while
  expenses run ahead of income) and turns red when negative. The Needs / Wants / Liberality / Taxes sub-boxes were removed; those
  splits still show on the Sankey and its mid-node labels.
- The page shows the **title only** (descriptive subtitles removed from the
  header and from the section titles: no "tap a category" or "income, expenses and
  savings" hints).
- **Mobile:** on narrow screens (â‰¤680px) the whole page adapts, not just the
  Sankey. The Sankey still renders at a fixed wider width (min 720px) inside its
  own horizontally scrollable frame (with a "swipe sideways" hint) so labels stay
  â‰¥12px and legible, but in addition: the period controls stack full-width with
  â‰¥44px tap targets, the range-bar handles get an enlarged ~48px invisible touch
  area and respond to touch dragging, the two headline cards stay side by side but
  tighten up, and the assets table fits the screen in two columns (font floored at
  12px) so the page body never scrolls sideways. Tapping a node opens the detail
  panel, which scrolls inside itself (capped at 88vh). Desktop layout is unchanged.

### Period selection
- **Default view: T12M = the latest 12 COMPLETE months.** The app opens in T12M
  ending on the **last complete month** (`lastCompleteMi()` = the calendar month
  before today, clamped to the data), not the current part-month: on 2 Oct 2026 it
  shows **Oct 2025 - Sep 2026**. Switching to T12M again (pill or select) snaps back
  to that window; the Year / Month pickers can still re-anchor it afterwards. A data
  refresh keeps whatever window the user has moved to.
- **Compact controls:** Quick set select (`T12M` / `Month` / `Year` / `All time`, no
  "Quick set" label), Year, Month, then two segmented groups (`.pills`):
  - **Presets** `This M | Last M | T12M`: *This M* = the current (in-progress)
    month (`currentMi()`), *Last M* = the last complete month, both as a single-month
    view; each lights green while the window is exactly that month. *T12M* is the
    trailing-12 toggle.
  - **Toggles** `Avg/m | K` (on the other pages this same element sits in the
    section header, see Pages).
  The whole controls row is **sticky** (`position:sticky; top:var(--tabsh)`, i.e.
  under the desktop tab row, at the top on phones; page-coloured background, a soft
  shadow via `.stuck` once it floats), so This M / Last M / T12M and Avg/m / K stay
  on screen while scrolling through the Sankey. On phones `html,body` use `overflow-x:clip` (with `hidden` as a
  fallback): `hidden` turns body into a scroll container and silently kills sticky.
  Toggle pills are `<label>`s wrapping the original checkboxes (`#t12`, `#tMonthly`,
  `#tK`, visually hidden), so the toggle logic is unchanged; a checked pill turns
  green (`:has(input:checked)`), and the full meaning is in each tooltip. Desktop:
  one row. Phone: row 1 = presets (left) + toggles (right), row 2 = the three
  selects sharing the width (slim custom-arrow selects).
- **Trailing 12 months flag (T12M pill):** switches between the
  current month and the trailing-12-month window. It is two-way bound to the Quick
  set dropdown (ticking it selects Trailing 12 months, and choosing a mode in the
  dropdown updates the tick), so the same Comparison_Mode drives both.
- **Quick set** dropdown: Trailing 12 months / Single month / Full year / All time
  (anchored by the Year and Month pickers).
- **Draggable range bar** (always visible): a **fixed-width window that moves in
  discrete steps**, it never resizes. The width comes from the period mode: Month
  (This M / Last M) = 1 month, T12M = 12 months, Year = one calendar year, All time
  = everything (nothing to move). Dragging a handle or the band slides the window by
  whole months (Year: whole years, a drag shorter than ~6 months stays put), e.g. in
  T12M you step back through earlier 12-month windows, in Month mode through single
  months. Pressing the bare track jumps the window so it ends on the pressed month,
  then keeps dragging. Every move goes through the Year / Month anchor and
  `presetRange()` (`moveWindowTo()`), so the pickers, the T12M flag and the This M /
  Last M highlight always describe what is on screen. In T12M the anchor is clamped
  to at least the 12th month of data, so the window never shrinks at the start. The
  on-screen usage instructions under the bar were removed.
  - **Drag fix (landscape / touch):** `touch-action` is not inherited, so the
    handles and the middle band now set `touch-action:none` themselves â€” without it
    the browser claimed a horizontal drag as a pan gesture and the bar did not move.
    The drag also takes a **pointer capture** on the pressed element (so moves keep
    arriving once the finger leaves the 26px band), handles `pointercancel`, keeps
    the enlarged invisible grab area at **every** viewport width rather than only
    under 680px, and only falls back to the touch-event pipeline when
    `window.PointerEvent` is missing (running both pipelines let `touchstart`'s
    `preventDefault` cancel the in-flight pointer drag).
  - One `pointerdown` listener on the whole bar (`#dual`) handles handles, band and
    track alike, so the old 1-month "superposed handles" problem cannot occur. Moves
    that do not change the months skip the re-render, which keeps dragging smooth.
    To pick a custom start/end range, use the Quick set + Year / Month pickers.
- **Per month (avg)** toggle divides every value by the number of months in the
  selected window (a partial current year divides by the elapsed months). It also
  switches the true-scale reference to a single-month basis.
- **Values in K** toggle (applies to the Sankey and the net-worth table). Default
  is **off** (full values); when on, K values are shown to **one decimal**.
- **Number format** is fixed Italian style, independent of the browser locale:
  `fmt()` uses the `grp()` helper to put a **dot on every thousand** (`5.139`,
  `1.234.567`, including 4-digit numbers, which `toLocaleString()` left ungrouped
  in some locales) and a **comma for the K decimal** (`15,3K`).

### Assets & liabilities table
One row per **holding**, keyed by `VARIABLE` Ã— `ASSETCLASSDETAILS` Ã— `ACCOUNT` Ã—
`CATEGORY3`, showing only the **current balance** â€” the cumulative of *every*
transaction up to the latest month (includes appreciation, transfers and
liabilities, not just cash flow). The old Î” Month / Î” Year / Î” Overall columns and
their calculations were removed (they were unreliable); the table is a clean
value-only view.

- **Only a Net worth box above the tables** (see Page order); the Total assets and
  Total liabilities boxes were removed because each table now opens with its total.
  Liabilities = the `LIABILITIES` category only, not "every negative row", so a
  negative cash balance such as a credit-card line reduces assets rather than
  counting as a liability.
- **Two columns only, so it fits a phone.** The table is `Category / account | Value`
  with a fixed layout, wrapping names and no horizontal scroll at any width; the
  asset-class detail rides as a small muted second line under the account name
  (always shown, even when it repeats the account, e.g. `Cash / Cash`,
  `Credits / Credits`, `Realestate / Realestate`).
- **Collapsed by category, expand on click.** The table lists **accounts and their
  values**, grouped by `CATEGORY3`. Only the category rows (name and subtotal; no
  account count) show by default; **clicking a category** reveals its account rows
  underneath. Clicking again collapses it. Rows are keyboard-operable (Enter /
  Space) and the expanded set survives a re-render, so toggling **values in K** does
  not collapse everything.
- **CREDITS / DEBTS drill-down by DETAIL.** Only the `CREDITS` and `DEBTS` accounts
  (`DETAIL_ACCTS`) carry per-`DETAIL` flows (`h.det`, built in `aggregate()`). Their
  account row has a â–¸ and is tappable (click / Enter / Space): it opens one muted
  line per DETAIL with its current balance, largest first, zero balances hidden
  (e.g. Andrew 3.000, HousingDeposit 2.265, Andrew_Phone 147; Debts: IJPACapGain
  (394), Argentina-Jan27 (311), Presents (200)). DETAIL names keep the sheet's
  spelling. The open set (`nwDetOpen`) survives re-renders; **Collapse all** also
  closes it.
- **Expand all / Collapse all.** Two small buttons above the table open or close
  every category in one click (each is disabled when it would do nothing).
- **Ordering:** categories by absolute subtotal (largest positions first), accounts
  inside a category by value (high â†’ low).
- The `VARIABLE` (variability) grouping level was removed from the table; it is
  still part of the holding key used to compute balances.

- **Two tables: Assets first, Liabilities after.** `table.nw.assets` holds every
  category except `LIABILITIES`; `table.nw.liab` (red accent) sits underneath with
  the `LIABILITIES` category. Both use the same collapsible category rows, both
  start **fully collapsed**, and **Expand all / Collapse all** act on both tables
  at once. Liability accounts sort largest debt first. Built by the `table()`
  helper inside `buildNetWorth()`; a table is skipped when it has no rows.
- **Total on top.** The header row of each table (`thead tr.nwtotal`) is its total:
  **Total assets** (green) and **Total liabilities** (red), summing every category
  in that table whether open or collapsed. They match the headline cards.
- **Layout:** the two tables sit in `.nwgrid`, side by side above 760px and stacked
  below it; a lone table spans the full width.

Liabilities show as negative values in parentheses (red). Both the Sankey and the
net-worth table are wrapped in a **framed panel** (bordered, rounded).

### Live ETF values (real-time net worth)
The DB tab only books ETF values at month end, so the table would lag the market.
`loadLive()` overlays live values, **read-only** (plain GETs of the public gviz JSON
export, the same access the DB load uses; the app never writes to the sheet):

- **`LIST!V2:Y60`** = KEY | BROKER | ETF | **shares held**.
- **`NETWORTH!A11:O80`** = the sheet's own net worth table (row 11 = totals, used for
  the investment gains strip); column F is
  shares Ã— `GOOGLEFINANCE` price, so **price per share = F / shares**.
- Each ETF holding whose `ACCOUNT|ASSETCLASSDETAILS` matches a `BROKER|ETF` with
  shares > 0 is valued at **shares Ã— live price**. The **CAPGAIN** liability (tax on
  unrealised gains) takes its live NETWORTH value too, since it moves with prices.
- Live rows show a green **LIVE** tag and `shares Ã— price` on the sub-line (e.g.
  `LIVE Â· Vwce Â· 1.091 Ã— 170,80`); the hero card's sub-line is just `LIVE HH:MM`
  (no "ETF prices" text, no 12-month change), and
  the sparkline's last point becomes the live net worth.
- Runs in parallel with the DB load, then on the auto refresh schedule (see
  Performance / Auto refresh: every 5 minutes while visible). Any failure is silent and
  the DB values stay.
- Freshness is whatever Google last computed for `GOOGLEFINANCE` (usually up to
  ~20 min delayed). A LIST entry with no matching NETWORTH row (e.g. `DIRECTA|AMZN`,
  not yet in DB/NETWORTH) has no price and is ignored.
- Reconciled Oct 2026: app total vs `NETWORTH!F11` differed by ~1 â‚¬ (rounding of
  DB rows). Since the slim query (sums of raw values, 9 Oct 2026) it matches to the
  euro (464.332 on both).

## Performance / loading

Reworked 9 Oct 2026, when opening had grown to ~0,45-0,85 s of blocked main thread on
every visit (4x CPU throttle, i.e. a phone) as the sheet and the page grew. Three
changes, measured on the same data (Chrome, 4x throttle, script time per open):
old 440-850 ms, now ~40 ms (Net Worth), ~120 ms (Cash Flow), ~175 ms (Savings).

1. **Slim query** (`slimURL()`): the DB tab is 23 columns x ~13K rows (2,4 MB CSV).
   The app asks gviz for the 11 columns it uses, grouped, with `sum(VALUE)` per group:
   ~6K rows, 0,57 MB (36 KB gzipped instead of 141 KB). Same results; sums now use the
   raw values instead of the rounded display values of the full export, so a few
   totals move by 1 â‚¬ (net worth now equals the sheet). Columns are addressed by
   letter (`SLIM_DEFAULT`: A, B, H, I, J, K, L, N, P, R, T), so every answer is checked
   (`slimOk()`: every needed header present, VALUE last, plain numbers). If it fails
   (columns moved, error page) the full export is read instead, and `learnCols()`
   re-learns the letters from its header into `finance-sankey-cols-v1`, so the next
   load is slim again. Parse + aggregate: 224 ms -> 54 ms (desktop).
2. **Snapshot cache** (`SheetCache`, `finance-sankey-cache-v2`): stores the crunched
   data (`DATA`, `DETAIL`, `NWHOLD`, `META`, ~0,18 MB) plus a fingerprint of the CSV
   (`csvHash()` = length + FNV-1a). A returning visit installs the snapshot
   (`applySnapshot()`, ~12 ms incl. drawing the page) with no CSV parse and no
   `aggregate()`. The background refresh hashes the new CSV (~3 ms): same fingerprint
   = nothing redone (the snapshot is re-stamped at most twice a day), new fingerprint
   = `applyData()` + new snapshot. A snapshot is painted at **any age** while the
   refresh runs (see "Faster first paint" below). **Bump the key (v3) whenever `aggregate()` changes the shape or meaning
   of `DATA` / `DETAIL` / `NWHOLD` / `META`**, otherwise a returning visit would paint
   the old shape until the CSV itself changes. The old v1 cache kept the raw CSV (~3M characters, ~6 MB as stored,
   over Safari's 5 MB localStorage quota) and is deleted on boot. Nothing is stored
   server-side and nothing is sent anywhere except the existing public sheet endpoint,
   so the privacy model is unchanged.
3. **One page per block, drawn lazily** (see Pages): boot draws only the page on
   screen, the range bar redraws only the Sankey, and layout reads of hidden charts
   are gone.

### Faster first paint (13 Oct 2026)

The three changes above cut the main-thread work, but a **cold open** (no snapshot yet:
new device, cleared storage, or a cache-shape bump) still blocked on the network, and
that was the ~10 s people felt. Measured round-trips to the sheet, repeated:

| Endpoint | Cold | Warm | Why |
|---|---|---|---|
| Slim group-by (`slimURL()`) | **~14 s** | 3-4 s | `group by` makes Google recompute the whole GOOGLEFINANCE-heavy sheet |
| Full export (`CSV_URL`, no query) | ~2,5 s | ~2 s | served from a materialised snapshot, no computation |

So the slim query is light on the wire (36 KB) but heavy on Google's side, and the old
boot tried it **first** (two serial attempts) before ever reaching the full export, i.e.
it waited on the slowest endpoint to paint.

Two fixes:

- **Race on first paint** (`fetchSheet(true)`): the blocking boot fetch now fires the
  slim query **and** the full export in parallel (`firstOk()`) and renders from whichever
  valid answer returns first. The full export almost always wins a cold open, so the first
  paint drops from ~10-14 s to ~2-3 s. If the slim answer is unusable (`slimOk()` false,
  columns moved) the full export is used and `learnCols()` re-learns the letters, same as
  before. The background refresh keeps the bandwidth-light slim-first path
  (`fetchSheet(false)`), since the page is already on screen and latency does not matter.
- **Paint from any-age snapshot**: boot used to ignore a snapshot older than 30 days and
  block on the network; now it installs the snapshot whenever one exists and refreshes
  behind it (the error path already fell back to a stale snapshot, so instant stale-then-
  fresh is strictly better than a blank wait). The badge shows the retrieval date.

Net effect: a returning visit is instant at any age; a cold open is bounded by the fast
full export (~2-3 s), not the slow slim query (~14 s).

### Fingerprints that match (18 Oct 2026)

"Same fingerprint = nothing redone" almost never fired, for two reasons, so most opens
re-crunched the data and re-read the transactions even when nothing had been booked:

1. **Two answer formats, one hash.** The boot race often took the full export, the background
   refresh always the slim query, and the two never hash alike (different columns, rounded vs
   raw values). So every open where the full export won re-parsed the 2,2 MB export and redrew,
   and the first refresh crunched again and re-read the ~1 MB transactions.
2. **A live value inside DB.** The CAPGAIN / ApprecTaxes row is `DB!I2 = CAPITALGAIN!M2`
   (GOOGLEFINANCE), so during market hours the CSV changed on every check.

Fixes:
- **Tagged fingerprints:** `dbFp(csv, src)` = `S:` (slim) or `F:` (full) + `csvHash()` of the
  answer **without the live CAPGAIN / ApprecTaxes row** (`maskLive()`). That row's live value
  reaches the screen through `loadLive()` (NETWORTH), and the DB copy refreshes with the next
  real change. `FpPair` (`finance-sankey-fp-v1`, ~80 bytes) remembers the slim / full pair seen
  for one sheet state, and `sameFp(a, b)` matches across the two formats.
- **Boot check** (`bootCheck()`, replaces `fetchSheet(true)` in the page; `fetchSheet()` stays
  for the test shim): races the full export (`fetchFull(signal)`) against the slim query.
  - Slim first: take it and **cancel the full download** (`AbortController`).
  - Full first and the same state as the snapshot on screen: nothing redone.
  - Full first with new data and a snapshot on screen: wait up to `BOOT_GRACE_SHOWN` (4 s,
    nothing is blank) for the slim and take it if it comes, skipping the 2,2 MB parse.
    Otherwise paint the full export now and the slim when it lands.
  - Full first on a blank screen (cold open): paint it at once (`BOOT_GRACE_BLANK` = 0). The
    full parse + draw is ~110 ms on desktop, so waiting only pays off if the slim lands within
    ~70 ms, and a cold slim can take 10 s+ (first set to 0,7 s, lowered the same day).
- **Measured cost of each step** (18 Oct 2026, desktop headless Edge, median ms; a phone is
  roughly 4x): full export parse + draw 108-123, slim 36-46, snapshot install 2-6, snapshot
  write 6, fingerprint 12 (full) / 3 (slim), transactions parse 45 + cache write 7. Network
  (warm): full 1,2-1,7 s / 131 KB, slim 1,2 s / 35 KB, transactions 1,1-1,3 s / 71 KB.
  - **Slim answers are canonical:** when the screen was built from the full export (rounded
    values), the next slim answer replaces it even at the same state (`takeDB()` "upgrade"),
    so the snapshot always ends up holding the exact sums.
- **Background refresh** (`refreshDB()` -> `fetchDB()`, slim first, full export last) goes
  through the same `takeDB()`; the snapshot re-stamp uses an in-memory `snapAt` instead of
  re-reading the 0,18 MB snapshot every 10 minutes.
- Measured with `_verify_fp.py` (untracked, headless Edge, six visits sharing one profile,
  stubbed fetch with per-answer delays): re-crunches 7 -> 3 and transaction reads 8 -> 2
  against the 17 Oct version. Same data with the full export first, a slim slower than the
  grace, a capgain-only move and a plain background refresh now redraw nothing and read no
  transactions; a real booking change paints the full export, then the exact slim sums, with
  one transaction read.
- The snapshot key stays `finance-sankey-cache-v2` (same shape); the first visit after this
  change re-crunches once because the old hashes have no `S:` / `F:` prefix.

- A small **"Showing last loaded data" badge** appears while refreshing and if the
  refresh fails (the cached view stays on screen).

### Auto refresh (added 10 Oct 2026)
The page keeps itself current without a reload, only while the tab is visible:

| What | Every | On return to the tab / window, back online, back-forward cache |
|---|---|---|
| DB sheet (slim query) | 10 min (`DB_EVERY`) | at once if the last check is older than 2 min (`DB_STALE`) |
| Live ETF values + investment gains | 5 min (`LIVE_EVERY`) | at once if older than 1 min (`LIVE_STALE`) |
| Transactions (only while the Query or Savings page is on screen) | no own poll since 18 Oct 2026: re-read when a DB check finds new data (`syncTx()`); a failed read retries on the 10 min / 2 min schedule | same |

- One 30 s ticker (`autoTick()`) decides what is due, so a laptop waking from sleep
  catches up on the first tick. A hidden tab fetches nothing.
- **Silent:** `refreshDB()` fingerprints the answer (`dbFp()`, see "Fingerprints that
  match"); same sheet state = nothing redrawn, new state = `applyData()` + a new snapshot. The open page, the range-bar window,
  exclusions, Avg/m / K, the Compare picks, open rows and the Years Paid flags all stay.
  A failed check keeps what is on screen; the next tick retries.
- Never redraws under a range-bar drag: a new answer waits until the drag ends.
- Why these intervals: the sheet changes when Stefano books something (a few times a
  day), and `GOOGLEFINANCE` itself only updates about every 20 min, so faster polling
  would only add requests. Each DB check is ~36 KB gzipped.
- Each fetch has a **10s timeout per attempt** (`fetchText()`), under a **30s overall
  guard** that shows a timeout error only if a cold load with no snapshot never returns.
  The background refresh (`fetchDB()`) **retries up to 3 times** with a short
  backoff; the boot race (`bootCheck()`) runs its two fetches in parallel and takes
  the first valid one (cancelling the full export when the slim wins). On a cold failure with any cached copy present (even stale), the
  cached copy is shown instead of an error.
- A **skeleton placeholder** (CSS-only shimmer mirroring the controls, cards,
  Sankey and table) is in the initial markup, so it paints immediately with no JS
  and is hidden the moment real content renders (no blank/unstyled gap). It
  respects `prefers-reduced-motion`.
- If `localStorage` is unavailable (private mode, disabled), the app silently falls
  back to a plain live fetch.
- Why not separate HTML files per page: every file would still have to download and
  crunch the same sheet on each switch (a full reload), while the HTML itself is
  ~60 KB gzipped and already HTTP-cached by GitHub Pages. In-page pages switch with no
  reload and share one loaded dataset.

The file remains a single self-contained HTML page with no build step and no
external dependencies.

## Data source requirements
The Google Sheet must be shared as **â€œAnyone with the link â†’ Viewerâ€** and have a
tab named **`DB`**. Columns used (extra columns are ignored):
`YEAR, MONTH, VALUE, LABEL, DETAIL, ASSETCLASSDETAILS, TYPE, CATEGORY1` for the
cash-flow Sankey, plus `ACCOUNT, VARIABLE, CATEGORY3` for the net-worth table.
They are read by letter through the slim query (see Performance); if a column is
inserted or moved, the first load after it falls back to the full export and
re-learns the letters by header name, so nothing needs editing.

Row handling:
- `TYPE=INCOME` â†’ source = `DETAIL`, grouped by `CATEGORY1`
  (`WORKINCOME` / `NONWORKINCOME`).
- `TYPE=EXPENSES` â†’ category = `LABEL`, grouped by `CATEGORY1`
  (`NEEDS` / `WANTS` / `LIBERALITY`).
- `TYPE=TAXES` â†’ grouped as `Taxes`; `DETAIL=ApprecTaxes` is excluded from cash
  flow (it pairs with the excluded appreciation).
- `TYPE=TRANSFER` / `TYPE=APPRECIATION` are excluded from the cash-flow Sankey,
  but **all rows** (every type) count toward the net-worth balances.
- Net-worth holdings are the running sum of `VALUE` per
  `VARIABLE|ASSETCLASSDETAILS|ACCOUNT|CATEGORY3` at the chosen month end.

## Privacy
The page is public and reads a public sheet, so anyone with the page URL (or the
sheet's CSV URL) can see the figures. Keep only data you are comfortable exposing.

## Configuration
Change `SHEET_ID` / `SHEET_NAME` at the top of the `<script>` block. Colours for
the nodes/flows are CSS variables in `:root`.

## Tests (dev-only, not shipped)
The `test/` folder holds a Node (vitest) / fast-check harness for the pure helpers
(`parseCSV`, `aggregate`, `computeLinks`, `applySelection`, `savingsPercentage`,
`monthlySeries`, `detailFor`, `SheetCache`, `fetchSheet`, `fetchFull`, `fetchSlim`,
`firstOk`, `isMobile`,
`scaleReferenceFor`; the shim also exports `slimURL`, `learnCols`, `slimOk`, `csvHash`,
the fingerprint helpers `maskLive`, `dbFp`, `sameFp` (18 Oct 2026),
the Oct 2026 chart helpers and the Query helpers `txURL`, `txOk`, `parseTx`,
`qNum`, `qAmountFn`, `queryRows`, `queryGroup`, `querySort`, `querySortTx`). Note: `data-path-smoke` still expects the v1 raw-CSV
cache and a single fetch URL, so it predates the snapshot cache. It is **never referenced by `index.html`** â€” the page stays a
single self-contained file. A tiny guarded export shim at the end of the inline
script (`if (typeof module !== 'undefined' && module.exports) { â€¦ }`) exposes those
helpers to Node and is completely inert in the browser. Running the suite needs
Node (`cd test && npm install && npm test`).

The interactive-drilldown feature added property/example suites
(`scale-engine`, `scale-canvas-bound`, `selection-state`, `apply-selection`,
`savings-percentage`, `monthly-series`, `drilldown-selection-independence`,
`rendering-regression`, `data-path-smoke`) covering the 11 correctness properties
in the spec.

> **Note:** these suites are **committed as source but have not been executed** on
> the maintainer's machine. The Node/vitest harness only runs inside WSL (where
> the `W:` working copy is not mounted), while the app itself is edited from the
> Windows side. The suites are runnable in any environment with Node + the working
> tree; the practical verification for this app is **manual / in-browser**.

## Local variant
The sibling folder `Personal Finance/` also has an offline builder
(`build_sankey.py` â†’ `sankey.html`) that embeds a snapshot of `FullDB.xlsx`
instead of reading the live sheet.
