# Budget Builder (spreadsheet simulation)

Arkansas Introduction to Business (course 492120). A Zest package that simulates an Excel-style
spreadsheet. Students build a monthly personal budget; the package auto-grades it with a live
checklist and keeps a full edit history that the teacher replays in SpeedGrader.

Files: `index.html` (student), `review.html` (SpeedGrader), `zest.json`. Grading: auto
(`Zest.submitScore`). All CSS/JS inline, ES5 only, the bridge is the only external script, no
network calls. This NOTES.md is not part of the package.

## What it does

**Spreadsheet (student view).** Ribbon with File, Home, Insert, Formulas, Data and View tabs. Home
has the standard groups: Clipboard (Paste with Paste Values / Formulas / Formatting / Paste
Special, Cut, Copy), Font (Bold, Italic, Underline, Borders, Fill Color, Font Color), Alignment
(left/center/right, Wrap Text, Merge & Center / Merge Cells / Unmerge), Number (Number Format
dropdown: General, Number, Currency, Accounting, Short Date, Percentage, Text; $, %, comma,
Increase/Decrease Decimal), Cells (Insert, Delete, Format: Row Height, Column Width, Hide &
Unhide, Rename Sheet, Tab Color, Format Cells) and Editing (AutoSum with Sum/Average/Count/Max/Min,
Fill Down/Right, Clear, Sort & Filter, Find & Select). Name Box and fx bar, Insert Function
dialog, status bar with Average / Count / Sum of the selection, quick-access Undo/Redo. Original
design and icons; no Microsoft names, logos or icons.

Grid A-L, rows 1-40 (grows with inserts up to 200 x Z). Click, shift-click, drag and header
selection; typing, F2 and double-click editing; point-mode formula entry (click or drag cells, or
arrow keys in Enter mode, while typing a formula); coloured reference boxes while editing; fill
handle; text overflow into empty neighbours; General numbers fit the column width.

**Formula engine.** Numbers, text, booleans, dates; `+ - * / ^ & = <> < > <= >=`, parentheses,
unary minus (binds tighter than `^`, so `=-2^2` is 4 as in Excel; `^` is left-associative),
percent (`15%` typed or in formulas), `$1,200` and `1,234.5` input, A1 refs, ranges, absolute and
mixed refs, cross-sheet refs (`Budget!B5`, `'Savings Goal'!B2`). Functions: SUM, AVERAGE, MIN,
MAX, COUNT, COUNTA, ROUND (half away from zero, negative digits), ROUNDUP, ROUNDDOWN, IF, ABS.
Errors: #DIV/0!, #REF!, #NAME?, #VALUE!, #N/A (wrong argument count), #NUM!, #CIRC! (circular
reference, never hangs), #ERROR! (formula cannot be parsed); each error cell has a tooltip. Full
recalculation on every change (the workbook is small).

**Fill and copy.** In-app clipboard (Ctrl+C/X/V), relative refs adjust and absolute ones stay;
paste into a larger selection tiles; cut-and-paste moves and retargets references to the moved
block; plain text pasted from outside is split on tabs/lines. Fill handle (number series by
linear trend, month and day names, "Week 1" style text, formulas), Fill Down/Right (Ctrl+D/R),
Ctrl+Enter.

**Structure.** Insert/delete rows and columns, or shift cells right/down/left/up (Insert/Delete
dialogs); formulas on every sheet, chart ranges, merges, the filter and row/column sizes adjust,
deleted refs become #REF!. Hide/unhide rows and columns (with the header marker), column width and
row height (drag, double-click autofit, dialog), merge, freeze panes (top row, first column, at
the active cell), sort A to Z / Z to A (numbers before text, blanks last, formulas follow their
row), a one-column filter (checkbox values, sort from the dropdown). Sheets: add, delete (in-page
confirmation), rename (double-click), tab color, Ctrl+Alt+PageUp/PageDown.

**Charts.** Pie and column charts (SVG) from the selection (labels + values), placed on the sheet,
draggable, resizable, type switch, editable title, Delete key removes; they follow data changes.

**Undo/redo** for every edit (100 steps; per session, like Excel after reopening a file).

**Keyboard (Microsoft 365 Excel; Excel for the web where it differs).** F2, Esc, Enter/Shift+Enter,
Tab/Shift+Tab (move within a multi-cell selection), Delete, Backspace, Ctrl+Enter, Alt+Enter;
Ctrl+C/X/V, Ctrl+Alt+V (Paste Special), Ctrl+Shift+V (paste formatting only, per Excel for the
web; not paste values), Ctrl+Z/Y; arrows, Shift+arrows, Ctrl+arrows, Ctrl+Shift+arrows,
Ctrl+Home (first unfrozen cell), Ctrl+End, Ctrl+A (region, then sheet), Ctrl+Space, Shift+Space,
Ctrl+Alt+PageUp/PageDown; F4 (A1 -> $A$1 -> A$1 -> $A1), Alt+= AutoSum, Shift+F3, Ctrl+`; Ctrl+D,
Ctrl+R; Ctrl+B/I/U and Ctrl+2/3/4, Ctrl+Shift+$ (currency 2 dp), Ctrl+Shift+% (percent 0 dp),
Ctrl+Shift+! (number 2 dp with commas), Ctrl+Shift+# (short date) matched on `event.code`
Digit4/5/1/3 so they work as Ctrl+Shift+4/5/1/3, Ctrl+1 (Format Cells); Ctrl+Shift+= (Insert
dialog, or direct insert when whole rows/columns are selected), Ctrl+- (Delete), Ctrl+9 / Ctrl+0
hide, Ctrl+Shift+9 / Ctrl+Shift+0 unhide; Ctrl+Shift+L filter, Alt+Down filter menu, Shift+F11
new sheet, Alt+F1 chart, Ctrl+F / Ctrl+H find and replace, Shift+F10 context menu, Ctrl+S shows
"saves automatically". Cmd replaces Ctrl on a Mac. Shortcuts do not fire while typing in the
formula bar, Name Box, sheet-name box, find box or dialogs (only the editing keys Excel uses
there). Toolbar tooltips show the shortcut; a "Shortcuts" help panel lists them all.

Not intercepted (Chrome keeps them): Ctrl+PageUp/PageDown, Ctrl+T, Ctrl+W, Ctrl+N, Ctrl+Tab; the
tabs and Ctrl+Alt+PageUp/PageDown are offered instead. In a real Chrome window, Ctrl+1..9, Ctrl+0
and Ctrl+- may be taken by tab switching or zoom on some systems; headless tests cannot show this,
so the help panel says so and the ribbon has every command. On Chromebooks the F keys are
Search + top-row key (e.g. Search+4 for F4), noted in the help panel. Not built: Alt+Q search box,
Page Layout / Review tabs, F11 chart sheet, Alt key-tip navigation of the ribbon.

## Full screen (Chromebooks)

`zest.json` declares `"permissions": ["fullscreen"]` (the Zest spec's `fullscreen` capability).
On upload the server copies it into the item's permissions, puts `allow="fullscreen *"` on the
content iframe and shows the wrapper's own hover Fullscreen strip at the bottom. Because that
strip is hard to find on touch Chromebooks, both pages also have a **Full screen** button in the
top bar (tooltip "Full screen (Esc to exit)"; it becomes "Exit full screen"). It calls
`requestFullscreen()` on the page (webkit fallback) and follows `fullscreenchange`, so the label is
right however full screen ends (Esc, the Chromebook full-screen key, the wrapper button). If
`document.fullscreenEnabled` is false or the request is refused, an in-page note says "Full screen
isn't allowed here; ask your teacher to turn on Fullscreen in the Zest settings" (no alert).

Layouts are 100%-height flex, so in full screen (ours or the wrapper's) the grid and panels fill
the screen: at 1366x768 the grid grows from 468 px (680 px frame) to 556 px, and to 634 px with
the ribbon collapsed (Ctrl+F1 or double-click a ribbon tab, as in Excel; click a tab to bring it
back); 868 px at 1920x1080. review.html has the same button and fills the screen. Chrome swallows
the Esc that leaves full screen, so an open dialog or cell edit is still there and a second Esc
cancels it. No toggle shortcut (F11 is the browser's). Entering and leaving full screen are kept
in the history as light `fs` events (shown in the replay, not counted as edits).

**Placements made before this version:** the permission is copied only when the item's
permissions were empty at upload. If the Full screen button shows the note, open the item in the
Zest picker and tick **Fullscreen** under permissions (or re-upload this package).

## Assignment and settings

`zest.json` parameters: `scenario` (First job / First apartment / College student),
`showChecklist` (default true), `maxScore` (0 = use the checklist total of 22; otherwise the score
is scaled). Each scenario has a scenario card (story, 2 income lines, 4 fixed and 4 variable
expenses, a savings goal) with simple Arkansas-teen numbers. The starter sheet has labels only
(Item / Monthly amount / % of income, section labels, total labels); students type the amounts.
A Task pane shows the card and ten steps; the Checklist tab updates live.

## Auto-grading (22 points)

Evaluated from the workbook model and the edit history. Cells are found by labels ("Total
income", "Net", item names) and the "amount" / "%" headers, not fixed addresses, so inserting
rows or columns, moving things or different layouts still grade fairly. Each check has a
student-friendly hint.

| Check | Std | Pts |
|---|---|---|
| Income amounts match the scenario card | 4.3.4 | 1 |
| Expense amounts match the scenario card | 4.3.4 | 2 |
| Total income uses SUM (formula with SUM over cells, correct value) | 2.3.2 | 2 |
| Fixed expenses total uses SUM | 2.3.2, 4.3.2 | 1 |
| Variable expenses total uses SUM | 2.3.2, 4.3.2 | 1 |
| Total expenses = fixed + variable, by formula | 2.3.2 | 1 |
| Net = total income - total expenses, by formula (not a typed number) | 2.3.2 | 2 |
| % of income: every expense row divides its own amount (relative) by total income with a row-absolute reference ($B$5 or B$5), correct values, and the history shows a fill/paste/Ctrl+Enter that wrote at least two $-formulas | 2.3.2 | 3 |
| Money cells formatted as Currency (or Accounting) | 2.3.1 | 1 |
| % cells formatted as Percentage | 2.3.1 | 1 |
| Header row bold | 2.3.1 | 1 |
| Header row frozen | 2.3.1 | 1 |
| Budget tab renamed "Budget" | 2.3.1 | 1 |
| A sheet named "Savings Goal" | 2.3.1 | 1 |
| Savings Goal uses ROUND or AVERAGE on cells (numeric result) | 2.3.2 | 1 |
| A pie chart whose data rows are the expense rows (at least 6 of 8, no income or total rows) | 2.3.7 | 2 |

Submit is a two-click button; `Zest.submitScore(score, { maxScore, artifacts, comment })`;
failures show "Retry submit"; `agsStatus` 'failed' and 'skipped' get their own messages; students
can keep working and submit again (locked only when the attempt policy says `canRetry === false`).
Scores are computed in the browser (as for any auto-graded Zest); use teacher review for
high-stakes grading.

## Edit history, saving and artifacts

Every change is one compact operation in a log with a relative timestamp: cell edits (old and new
raw value), formats, borders, insert/delete, sizes, hide, merge, freeze, sheet ops, sort, filter,
paste/fill (with source and destination), chart ops, undo/redo, session restarts, and keyboard
shortcuts (`ks`, e.g. "Ctrl+D") including navigation shortcuts. The student page and the replay
run the same deterministic model and undo code, so the replay rebuilds the workbook exactly.
State (`Zest.saveState`, debounced 0.7 s; `loadState` on start, restored banner, sync indicator,
Start over in File) holds the workbook, the log and the clock. If the log passes 400 KB the
older half is folded into a base workbook (verified to replay to the same result) and the counts
it held are kept, so a long session stays well under 1 MB (6,000 extra edits: 257 KB state,
260 KB submission). Artifacts: scenario and card, base workbook, log, final workbook, checklist
results, stats (time, edits, formulas, undos, shortcuts and which ones), settings.

## review.html

Read-only workbook in the same renderer (tabs switch, click a cell to see its formula, Show
formulas toggle), the checklist with points and standards, summary tiles (time spent, edits,
formulas written, undos, keyboard shortcuts used, different shortcuts, plus shortcut chips),
scenario card, and a replay: play/pause, 1x/4x/16x, scrubber with marks (formulas, charts/sheets,
undo), caption with a shortcut badge ("Ctrl+D Filled down C9:C16"), highlighted cells, real
elapsed time with pauses compressed (each step 0.25-2.5 s), Space and arrow keys. It opens on the
Budget sheet. Without a review context it shows a scripted sample by Avery Student (19/22: one
wrong amount, header not frozen, a fill without $ that gives #DIV/0!, then undo and F4), or the
visitor's own preview submission. Submitted values are escaped and coerced before rendering.

## Known limits (vs. a real spreadsheet)

No Ctrl+Z after reloading the page (history is kept, undo stack is per session); no multi-area
(Ctrl+click) selection; one filter column at a time; charts are pie and single-series column
only; no number formats beyond the seven listed (no custom formats, fractions, time); no
functions beyond the eleven listed; no whole-column refs (A:A), named ranges or array formulas;
comparison/IF exist but no conditional formatting, data validation, comments, printing, zoom,
split panes, page layout or file import/export; date input only as m/d/yyyy; cut-paste across
sheets does not retarget references; text in cells is plain (no rich text); max 200 rows x 26
columns. Phones are not a goal; tablets work with taps and the formula bar. editor.html was not
built (the parameters cover the settings).

## Tests (scratch: itb/tests, run against the built files)

- Engine (Node, 168 assertions, all pass): precedence, literals, refs/ranges/cross-sheet,
  functions, errors and circular refs, display formats, relative/absolute on copy and fill,
  fill series, paste/cut, insert/delete rows/columns/shift cells, rename/delete sheet, sort, F4
  cycling, grading on a full workbook and leniency after inserting rows, deterministic replay.
- Preview at 1366x768 and 1024x680: whole task by real keyboard/mouse (typing, Alt+= AutoSum, SUM
  by dragging in point mode, F4, Ctrl+D, Ctrl+Shift+4/5, Ctrl+B, Freeze Top Row, rename, pie
  chart with title, Shift+F11 Savings Goal sheet with ROUND) reaches 22/22; no console errors,
  no external requests; preview banner shown.
- Live (embed harness mimicking embed.js, scenario First apartment, maxScore 100): no preview
  banner, state saved, restored after reload and again with localStorage cleared (server copy),
  22/22, two-click submit, payload complete (log, workbook, checks, stats; 8 KB), score 100/100,
  resubmit allowed; 23 checks pass.
- Review (harness mimicking review.js with those artifacts, and sample mode): name, score, no
  mismatch, scrub to start shows the starter, mid-replay caption, playback reaches the final
  workbook, tabs, formula on click; 12 checks pass.
- Shortcuts (real key presses): 76 checks pass, including F4 cycling, Ctrl+D/R, Ctrl+Enter,
  Alt+Enter, Ctrl+arrows, Ctrl+A twice, Ctrl+Shift+4/5/1/3, Ctrl+1, Ctrl+Shift+=, Ctrl+-, Ctrl+9/0,
  Ctrl+Alt+V, Ctrl+Shift+V, Ctrl+Shift+L, Alt+Down, Alt+F1, Shift+F3, Shift+F10, Shift+F11,
  Ctrl+Alt+PageUp/PageDown, no shortcuts while typing in the formula bar or Name Box, and the
  history records them. Headless Chromium delivered every tested key; see above for keys a real
  Chrome window may keep.
- Shortcuts include Ctrl+F1 (collapse ribbon).
- Features (26 checks): fill handle series, sort, filter, merge, wrap, borders, fill color,
  insert/delete columns with formula adjustment, hide/unhide, column drag, tab color, sheet
  delete confirmation, chart drag/type, #CIRC!, and a touch-tablet pass.
- Full screen (29 checks): harness iframes copy embed.js's `allow` attribute and the wrapper's
  Fullscreen button. In-app button and wrapper button both fill 1366x768 (also 1920x1080 and
  1280x800); exit restores the 680 px size; workbook and checklist unchanged; an edit survives
  leaving full screen and a second Esc cancels it; history gets two `fs` events not counted as
  edits; without the permission the note appears with no console errors; preview opened
  directly works; review.html the same. Screenshot: media/budget-builder-fullscreen.png.
- Long session (6,000 extra edits), injection test (crafted submission renders as text).
- `zest-build.js --check`: PASS, no warnings. Security review: no network calls, no eval or
  dynamic scripts, no external resources; sessionStorage only carries the preview submission to
  the preview review page; submitted data is escaped/coerced in review.html.
