# Letter Lab (word-processor simulation)

Arkansas Introduction to Business (course 492120). A Zest package that simulates a Word-style word
processor. Students fix and finish a business letter in block format; the package auto-grades it
with a live checklist and keeps a full edit history that the teacher replays in SpeedGrader,
including any text pasted from outside the activity.

Files: `index.html` (student), `review.html` (SpeedGrader), `zest.json`. Grading: auto
(`Zest.submitScore`). All CSS/JS inline, ES5 only, the bridge is the only external script, no
network calls, no web fonts (local font stacks). This NOTES.md is not part of the package.
Sources, tests and harnesses: `scratchpad/itb/doc/` (src/core.js is shared by both pages).

## What it does

**Word processor (student view).** A page canvas (8.5 x 11 in, margins, shadow, zoom, a dashed
"Page 2" line where text flows onto a new page or after a page break) on a contenteditable surface
backed by its own document model (paragraphs with formatted runs, tables, page breaks). Every edit
goes through the model and the page is re-rendered from it, so formatting is exact and gradable;
browser HTML is never trusted (text typed by an on-screen keyboard or input method is read back
and merged into the model).

Ribbon tabs File, Home, Insert, Layout, Review, View, plus the contextual Table Design and Table
Layout tabs while the caret is in a table (names as in Microsoft 365; original design and icons,
no Microsoft names or logos). Home: Clipboard (Paste with Keep Source Formatting / Keep Text Only,
Cut, Copy, Format Painter), Font (font box showing each font in its own look: Aptos-style default
stack, Arial, Courier New, Georgia, Times New Roman, Verdana; size box with list and typed sizes,
Grow/Shrink Font, Change Case with Sentence case / lowercase / UPPERCASE / Capitalize Each Word /
tOGGLE cASE, Clear All Formatting, Bold, Italic, Underline, Strikethrough, Text Highlight Color,
Font Color, Font dialog), Paragraph (Bullets, Numbering with three levels, Decrease/Increase
Indent, Show/Hide formatting marks, four alignments, Line and Paragraph Spacing 1.0/1.08/1.15/
1.5/2.0/2.5/3.0 with Add/Remove Space Before/After, Paragraph dialog with alignment, left/right
indent, first-line/hanging indent, before/after in pt and line spacing), Styles gallery (Normal,
No Spacing, Heading 1, Heading 2, Title), Editing (Find, Replace, Select). Insert: Page Break,
Table (grid picker up to 8x6 or a dialog), Header, Footer, Page Number, Date & Time (six formats),
Symbol. Layout: Margins (Normal, Narrow, Moderate, Wide), Orientation, Breaks, Indent Left/Right
and Spacing Before/After boxes. Review: Spelling & Grammar pane (Change, Change All, Ignore Once,
Ignore All) and Word Count. View: Print Layout, Navigation Pane, Formatting Marks, Zoom, 100%, One
Page, Page Width. Table Design: Header Row, Banded Rows, five original table styles (Table Grid,
Blue Header, Fresh Green, Slate Lines, Warm Box). Table Layout: Insert Above/Below/Left/Right,
Delete Rows/Columns/Table. Status bar: Page x of y, word count (selection words too), spelling
status, zoom slider. Quick-access Undo/Redo (100 steps per session).

Editing: typing, selection by mouse (click, drag, double-click word, triple-click paragraph) and
keys, cut/copy/paste (rich inside the letter; text from outside is pasted as plain text with the
destination formatting and recorded), undo/redo, Find in a Navigation pane with highlighted
results, Replace / Replace All, red wavy underlines for misspellings from a built-in list of about
170 common misspellings and teen typos (including every seeded one), Format Painter.

**Keyboard (Microsoft 365 Word; Word for the web where it differs).** Verified against
https://support.microsoft.com/en-us/office/keyboard-shortcuts-in-word-95ef89dd-7142-4b50-afb2-f762f663ceb2
(read on 2026-12-02). Ctrl+B/I/U; Ctrl+E/L/R/J; Ctrl+1/2/5 line spacing; Ctrl+]/[ and
Ctrl+Shift+>/< font size; Ctrl+Space (character formatting off); Ctrl+Q (paragraph formatting
off); Ctrl+M / Ctrl+Shift+M indent; Ctrl+Shift+T remove hanging indent; Ctrl+Alt+1/2 headings;
Ctrl+Shift+N Normal; Ctrl+Shift+L bullets plus Ctrl+. and Ctrl+/ (Word for the web bullets and
numbering); Tab / Shift+Tab (list level, next/previous table cell, new row from the last cell);
Shift+F3 change case; Ctrl+Enter page break; Shift+Enter line break; Ctrl+Shift+8 formatting
marks; Ctrl+F (Navigation pane), Ctrl+G, Ctrl+H, F7; Ctrl+Z/Y; Ctrl+A; Ctrl+X/C/V and
Ctrl+Shift+V (paste text only); Ctrl+Alt+C / Ctrl+Alt+V (copy/paste formatting); Ctrl+D and
Ctrl+Shift+F (Font dialog); Alt+Shift+D (today's date); Ctrl+0 (100% zoom: the current Microsoft
page lists Ctrl+0 as "Return to 100% zoom", no longer "space before"; Space Before is on the
ribbon and in the dialog), Ctrl+= / Ctrl+- zoom; Ctrl+Home/End, Home/End, Ctrl+Left/Right (to the
start of the next word, as Word does), Ctrl+Shift+Left/Right, Ctrl+Up/Down (paragraphs),
Ctrl+Shift+Up/Down (to paragraph start/end), Shift+arrows, Ctrl+Backspace/Delete (delete a word);
Ctrl+S explains that work saves automatically; Esc closes panes, menus and dialogs. Cmd works for
Ctrl on a Mac. Tooltips show shortcuts ("Bold (Ctrl+B)"); the Shortcuts panel lists them with the
Chromebook note (F-keys are Search + top-row key). Keys Chrome keeps (Ctrl+T, Ctrl+W, Ctrl+N,
Ctrl+Shift+N, Ctrl+Shift+T, Ctrl+Tab, Ctrl+PageUp/PageDown, and on some systems Ctrl+1..9 and the
zoom keys) are marked in the panel and every command is on the ribbon (hanging indent via the
Paragraph dialog). No document shortcuts fire while typing in the font/size boxes, Layout boxes,
search box or dialogs.

**Full screen (Zest spec).** `zest.json` declares `"permissions": ["fullscreen"]`, so zest-server
puts `allow="fullscreen *"` on the frame and shows its own hover Fullscreen button. The title bar
also has a Full screen button (icon and label, tooltip "Full screen (Esc to exit)") that calls
`requestFullscreen` (webkit fallback) and becomes "Exit full screen"; it follows
`fullscreenchange` however full screen ends. Where full screen is not allowed it shows an in-page
note ("Full screen isn't allowed here; ask your teacher to turn on Fullscreen in the Zest
settings"). The layout fills the frame at any size, so in full screen (ours or the wrapper's) the
page area grows and the page zooms up on large screens (150% at 1920x1080). Entering/leaving is
logged as a lightweight event (not an edit). review.html has the same button. For a placement
created before this version, the teacher ticks the Fullscreen checkbox in the Zest picker.

## Assignment and settings

`zest.json` parameters: `letterType` (Cover letter / Order letter / Customer complaint reply),
`showChecklist` (default true), `maxScore` (0 = checklist total of 24; otherwise scaled). Each
letter type has a card in the Task pane (a job posting from Riverbend Outfitters in Conway; a
purchase request from Ozark Spirit Wear in Searcy to Delta Print Supply in Jonesboro with an item
table; a complaint from a customer of Natural State Bikes in Fayetteville) and numbered steps. The
starter draft is unformatted: centered sender block, double-spaced body with first-line indents,
one paragraph in a different font and size, a comma after the salutation, no comma after the
close, no date, a missing city/ZIP line, placeholders and two or three seeded misspellings. If a
teacher changes the letter type before a student has edited, the student gets the new letter.

## Auto-grading (24 points)

Parts are found by content (patterns and keywords), not by paragraph numbers, so blank lines,
extra lines, a letterhead or different layouts grade fairly. Each check has a student-friendly
hint naming the paragraph to fix.

| Check | Std | Pts |
|---|---|---|
| Date line near the top (many date formats) | 2.2.8 | 1 |
| Return address / letterhead with City, AR ZIP before the date | 2.2.8 | 1 |
| Inside address matches the card (recipient's name, business, city + AR + ZIP) | 2.2.8 | 2 |
| Salutation ends with a colon | 2.2.8 | 1 |
| Body: 3 paragraphs / 120 words (cover), 2 / 50 (order), 2 / 80 (complaint), no [placeholders] | 2.2.8 (3.2.1) | 2 |
| Complimentary close with a comma (Sincerely, Respectfully, Best regards...) | 2.2.8, 3.1.3 | 1 |
| Signature space: 3+ blank lines or 36 pt of space between close and name | 2.2.8 | 1 |
| Typed name after the close (not the placeholder) | 2.2.8 | 1 |
| Parts in block-letter order | 2.2.8 | 2 |
| Block format: every line left-aligned, no first-line indent, no leading Tab/spaces | 2.2.3, 2.2.8 | 2 |
| One consistent font | 2.2.1 | 1 |
| 11-12 pt from the date on (letterhead may be larger; table cells 10-12) | 2.2.1 | 1 |
| Line spacing 1.0-1.15 everywhere and space between body paragraphs (Space After or blank lines) | 2.2.3, 2.2.8 | 2 |
| No misspellings from the built-in list | 2.2.1 | 2 |
| Cover: Enclosure / Order: Enclosure / Complaint: cc line naming the store manager | 2.2.8 | 1 |
| Cover: names Sales Associate and Riverbend, a skill and availability (2) / Order: table with header row and a style other than Table Grid (2) / Complaint: bulleted list with 3+ steps (2) | 3.2.1 / 2.2.4 / 2.2.5, 3.2.2 | 2 |
| Cover: job title bold or underlined / Order: table items and quantities match the card / Complaint: Enclosure | 2.2.1 / 2.2.4, 2.2.8 / 2.2.8 | 1 |

Submit is a two-click button; `Zest.submitScore(score, { maxScore, artifacts, comment })`;
failures show "Retry submit"; `agsStatus` 'failed' and 'skipped' get their own messages; students
can keep working and submit again. Scores are computed in the browser; use teacher review for
high-stakes grading. 3.1.3 (ethical writing) is supported by the paste report rather than scored.

## Edit history, saving and artifacts

Every change is one log entry with a relative time, a caption and the change itself as a splice
of the paragraph list (only the paragraphs that changed, plus page setup), so the replay rebuilds
the letter exactly. Typing is grouped into word/phrase-level entries ("Typed 'I am writing to
apply...' (12 words)"; a burst ends at a sentence end, after about 8 words, at Enter, after a
2.5 s pause or when the caret moves) and each burst is one undo step. Formatting, paragraph,
table, page setup, spelling and replace entries say what changed and where ("Ctrl+E: Centered
paragraph 'November 18, 2026'", "Applied table style Blue Header"). Keyboard shortcuts are
recorded with each entry, navigation shortcuts as small events (repeats counted). Pastes record
whether the text came from inside the letter or from outside, with its length and the first 160
characters ("Pasted 412 characters from outside"). State (`Zest.saveState`, debounced 0.7 s;
`loadState` on start, restored banner, sync indicator, File > Start over with two clicks) holds the
letter, the history and the clock. When the history passes 400 KB the older part is folded into a
base letter (checked to replay to the same result) and its counts are kept, so long sessions stay
small (4,000 extra edits: 260 KB state, 265 KB submission). Artifacts: letter type and card, base
letter, history, final letter, checklist results, stats (time, edits, undos, shortcuts and which
ones, words, outside pastes with their text), settings.

## review.html

The final letter on the same page renderer (read-only), click any paragraph to see its style,
font(s), size(s), alignment, line spacing, before/after, indents and list (values outside the
expectations are highlighted), the checklist with points and standards, summary tiles (time
spent, edits, words written, keyboard shortcuts used, undos, outside pastes with characters, plus
shortcut chips), a "Pasted from outside" card listing each paste with its time and text, the
assignment card, and the replay: play/pause, 1x/4x/16x, scrubber with marks (typing, formatting,
outside pastes in red, undo), captions with a shortcut badge, the changed paragraph highlighted and
scrolled into view, real elapsed time with pauses compressed (each step 0.25-2.5 s), Space and
arrow keys, Final button, a Full screen button. Without a review context it shows a scripted
sample by Avery Student (21/24: one misspelling left, a single blank line for the signature, and
a 379-character outside paste, plus an undo) or the visitor's own preview submission. Submitted
values are escaped and coerced; unknown fonts, colors and styles are dropped.

## Known limits (vs. a real word processor)

One continuous page with a "Page 2" line where content moves to a new page (a paragraph or table
never splits across pages); header/footer are one line of plain text, page numbers show on the
first/last page only; no columns, text boxes, images, shapes, comments, track changes, hyperlinks
(Ctrl+K), footnotes, themes/style sets (2.2.2 not covered), tab stops or ruler, or printing.
Tables: one paragraph per cell (Enter adds a line break), equal column widths, no merged cells or
cell shading. Spelling knows a list of common misspellings, not a full dictionary; no grammar.
Undo history is per session (none after reopening, like Word after closing a file). Drag-and-drop
of text is turned off (cut and paste instead). Paste from outside is plain text only; the ribbon
Paste button can only paste what was copied inside the letter (Ctrl+V reads the system
clipboard). Selections spanning a table edge are handled cell by cell. Phones are not a goal;
tablets work with taps and an on-screen keyboard. editor.html was not built.

## Tests (scratch: itb/doc/tests, run against the built files on port 8771)

- Model and grader (Node, 119 assertions): typing, Enter/Backspace/Delete joins, list and heading
  behaviour, word boundaries, character formatting and toggles, change case, fragments and paste,
  page breaks, tables (insert, rows, columns, deletes across a table), 400 random edits replayed
  from splices and undone by inverses exactly, sanitizing crafted documents, spelling with the
  seeded words of all three starters, date formats, full-mark letters for all three types and 26
  single-fault variations (each fails exactly the expected check), starters score low, stats.
- Preview at 1366x768 and 1024x680: the cover letter by real keyboard and mouse (Ctrl+A, Ctrl+L,
  Ctrl+1, Paragraph dialog, font and size boxes, Replace, Ctrl+Down navigation, Alt+Shift+D,
  typing, F7 spelling, Ctrl+F + Ctrl+B) reaches 24/24; no console errors, no external requests,
  preview banner, layout exactly fills the frame.
- Live (embed harness mimicking embed.js, with the fullscreen allow attribute and the wrapper's
  button): letterType and showChecklist applied, state saved and restored after reload and again
  with localStorage cleared (text and formatting identical), 24/24, an outside paste recorded,
  two-click submit, score scaled to maxScore 100, payload complete (25 KB), resubmit works.
- Review (harness mimicking review.js with those artifacts, and sample mode): name, score, no
  mismatch, read-only letter, paste tile and mark, scrub to the start shows the starter, captions
  and highlights, playback at 16x ends on exactly the final letter, paragraph inspector.
- Shortcuts (real key presses, 133 checks): every key listed above, including the history
  recording 56 different shortcuts and no shortcuts while typing in a box.
- Features (68 checks): the order letter (table by grid picker, Tab through cells, new row,
  table style, header row, insert/delete rows and columns) and the complaint reply (bulleted
  steps, Enter on an empty bullet ends the list, cc) both reach 24/24 by real input in the live
  harness; every ribbon group by mouse; Format Painter; Start over; multi-line outside paste;
  a touch-tablet pass (taps, on-screen keyboard text through the input fallback, menus).
- Full screen (24 checks): in-app button and the wrapper's button fill 1366x768 from a
  1100x640 frame, exit restores the size, letter untouched, Esc still closes a dialog afterwards,
  history events not counted as edits, a frame without the allow attribute shows the note with no
  console errors, 1366x768 / 1920x1080 (page zooms to 150%) / 1280x800 opened directly, review.html.
- Long session (4,000 extra edits), crafted-submission injection test (all text, no elements).
- `zest-build.js --check`: PASS, no warnings. Security review: no network calls, no eval or
  dynamic scripts, no external resources or fonts, no clipboard API (the copy/paste events
  only), sessionStorage only carries the preview submission to the preview review page,
  submitted data is escaped/coerced in review.html.
