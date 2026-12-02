# Career Pitch (presentation simulation)

Arkansas Introduction to Business (course 492120). A Zest package that simulates a PowerPoint-style
presentation app. Students build a career presentation for an audience (standard 4.6.1) and use the
presentation skills in 2.4.1-2.4.5; the package auto-grades it with a live checklist and keeps a full
edit history that the teacher replays in SpeedGrader.

Files: `index.html` (student), `review.html` (SpeedGrader), `zest.json`. Grading: auto
(`Zest.submitScore`). All CSS/JS inline, ES5 only, the bridge is the only external script, no
network calls. This NOTES.md is not part of the package. Sources, tests and harnesses live in the
scratch folder `itb/pres/` (src/, tests/, harness/, build.js, server.js on port 8772).

## What it does

**Normal view.** Slide thumbnails on the left (click, drag to reorder, right-click or Shift+F10 menu:
New Slide, Duplicate Slide, Delete Slide, Hide Slide, Layout, Format Background; a star marks slides
with a transition or animation), the 16:9 slide canvas (zoom slider, Fit to Window), a Notes pane
under it, and a status bar (Slide x of y, theme name, Notes toggle, Normal / Slide Show buttons,
zoom). Quick-access Undo, Redo and Start from Beginning in the title bar. Original design, colours
and icons; no Microsoft names, logos or icons.

**Ribbon (names and groups as in Microsoft 365 PowerPoint).** File (menu: shortcuts, start show,
two-click Start over), Home (Clipboard: Paste, Cut, Copy, Format Painter; Slides: New Slide with
layout gallery, Layout, Reset, Delete; Font: font, size, Increase/Decrease Font Size, Clear All
Formatting, Bold, Italic, Underline, Font Color; Paragraph: Bullets, Decrease/Increase List Level,
Align Left/Center/Right/Justify; Drawing: Shapes, Arrange, Shape Fill, Shape Outline; Editing:
Select), Insert (Slides, Illustrations: Shapes, Icons; Links: Link, Action; Text: Text Box, Header &
Footer, Date & Time, Slide Number), Design (Themes, Variants, Customize: Format Background),
Transitions (Preview, Transition to This Slide gallery + Effect Options, Timing: Duration, Apply To
All), Animations (Preview, Animation gallery + Effect Options, Advanced Animation: Add Animation,
Animation Pane, Timing: Start, Duration, Delay, Move Earlier/Later), Slide Show (From Beginning,
From Current Slide, Hide Slide, Full screen), View (Normal, Slide Master, Notes, Zoom, Fit to
Window). In Slide Master view the tabs are File, Slide Master (Edit Theme: Themes, Colors, Fonts;
master title/text styles; Insert shapes/icons/text box; Background Styles; Close Master View),
Home, Insert, View. Tooltips show shortcuts ("Bold (Ctrl+B)").

**Slides and layouts.** Title Slide, Title and Content, Two Content, Section Header, Title Only,
Blank, with "Click to add title/text" placeholders. Layout change keeps text, moves placeholders to
the new layout and drops only empty ones; Reset puts them back.

**Text.** Click a placeholder or text box to type (contentEditable). Rich text per run: font (9
system fonts with Chromebook-safe fallbacks), size, bold/italic/underline, colour; paragraph
alignment, bullets with five list levels (Tab / Shift+Tab; body sizes 28/24/20/18/18), Increase /
Decrease Font Size. With an object selected (not editing) the commands apply to all its text, as in
PowerPoint. Typing on a selected placeholder replaces its text. Shapes take text too.

**Objects.** Text boxes; shapes (Rectangle, Rounded Rectangle, Oval, Arrow, Line, 5-Point Star,
Speech Bubble) drawn by click or drag; 25 original line icons (business and career themes) in an
Insert Icons dialog; Action Buttons (Back/Previous, Forward/Next, Beginning, End, Home, Return) with
an Action Settings dialog (None, or Next/Previous/First/Last slide, Last Slide Viewed, a specific
slide, a URL); Insert > Action gives any object a mouse-click action. Move by drag, resize with 8
handles (icons keep their aspect), arrows nudge 8 px (Ctrl+arrow 1 px), Delete, Bring
Forward/Send Backward/Bring to Front/Send to Back, Group/Ungroup, Copy/Cut/Paste/Duplicate, Format
Painter, Shape Fill/Outline colours and weight.

**Links.** Ctrl+K on selected text or on an object: "Existing File or Web Page" (address; `www.` gets
`https://`) or "Place in This Document" (first/last/next/previous/last viewed or any slide), Remove
Link. Only http(s) addresses and slide targets are stored.

**Design.** 7 original themes (Clean White default, Harbor, Summit, Meadow, Ember, Metro, Horizon),
each a font pair, colour set and background decoration, with 4 variants. Format Background (solid or
gradient, this slide or Apply to All). Header & Footer (fixed date, slide number, footer text,
"Don't show on title slide"). Applying a theme restyles every slide through the master.

**Slide Master (2.4.4).** View > Slide Master shows the master and its 6 layouts. Click the master
title or text placeholder and change the font, size (title), colour, bold or italic: it applies to
every slide. Shapes, icons and text boxes added on the master (a footer bar, a logo) appear behind
the content of every slide. Theme, Colors (variants), Fonts (title/body pairs) and Background Styles
are on the Slide Master tab. Master edits survive a later theme change (a deliberate kindness).

**Transitions and animations (2.4.3).** Transitions None, Fade, Push, Wipe, Split, Reveal, Cover, Zoom
with Effect Options (direction), Duration, Apply To All and Preview. Animations: Entrance (Appear,
Fade, Fly In, Wipe, Zoom, Float In), Emphasis (Pulse, Grow/Shrink, Spin), Exit (Disappear, Fade, Fly
Out) with Effect Options, Start (On Click / With Previous / After Previous), Duration, Delay,
reorder, numbered badges on the slide, an Animation Pane (list, Play, move, remove) and Preview.

**Slide Show.** From Beginning (F5, Ctrl+F5) and From Current Slide (Shift+F5, Ctrl+Shift+F5) in a
full-frame overlay; it requests full screen automatically when allowed and leaves it at the end.
Plays transitions and click/with/after animation steps; hidden slides are skipped. Keys: Space,
Enter, N, Right, Down, Page Down next; P, Left, Up, Page Up, Backspace previous (back steps undo the
last build); Home/End; number + Enter; B or . black, W or , white; Esc or - ends. Click advances,
right-click goes back, a small toolbar appears on mouse move. Action buttons and slide links jump
inside the show; web links are ordinary anchors (`target="_blank" rel="noopener noreferrer"`) with
a "Web links open in a new tab" note; the zest never fetches them (needs `allowPopups`, see below).
After the last slide: "End of slide show, click to exit."

**Undo/redo** for every change (60 steps; per session). Typing is one undo step per flush.

**Keyboard (Microsoft 365 PowerPoint; PowerPoint for the web where it differs).** Verified on
support.microsoft.com ("Use keyboard shortcuts to create PowerPoint presentations" and "Use keyboard
shortcuts to deliver PowerPoint presentations", Windows and web sections). Ctrl+M new slide;
Ctrl+Shift+D duplicate slide (Ctrl+D duplicates the slide in the thumbnail pane or when nothing is
selected, otherwise the selected objects, as in PowerPoint); Ctrl+K; Ctrl+B/I/U; Ctrl+E/L/R/J;
Ctrl+Shift+> / Ctrl+Shift+< (matched on Period/Comma so they work on any layout); Ctrl+] / Ctrl+[
(font size +/-1 pt while typing, Bring Forward / Send Backward on objects per the web page);
Ctrl+Shift+] / Ctrl+Shift+[ front/back; Ctrl+G / Ctrl+Shift+G; Ctrl+Shift+C / Ctrl+Shift+V copy/paste
formatting; Ctrl+C/X/V, Ctrl+Z/Y, Ctrl+A (objects, or text while typing); Ctrl+Space clear
character formatting; Delete; arrows / Ctrl+arrows nudge; Tab / Shift+Tab next/previous object (list
level while typing); Enter / F2 edit text, Esc stop editing; Shift+F10 or the Menu key context menu
(arrow keys + Enter); thumbnail pane: Up/Down/Page Up/Page Down/Home/End, Enter new slide, Delete,
Ctrl+Up/Down move slide; F5 / Shift+F5 (and the web version's Ctrl+F5 / Ctrl+Shift+F5); Ctrl+S
says work saves automatically. Shortcuts do not fire while typing in the Notes pane or dialogs
(Ctrl+M and F5 still work there). A Shortcuts panel lists them with the Chromebook note (F keys =
Search + top-row key). Not intercepted (Chrome keeps them): Ctrl+T/W/N/Tab, Ctrl+PageUp/PageDown.
Ctrl+L/E/J may be taken by some browsers outside a frame; the panel says so and the ribbon has every
command. Not built: Ctrl+F/H find and replace, Alt key tips, Alt+F5 presenter view, rotation.

## Assignment and settings

`zest.json` parameters: `pathway` (Student's choice / Business Management & Administration /
Marketing, Sales & Service / Finance / Hospitality & Tourism / Entrepreneurship; the task pane shows
example careers, never salary data), `minSlides` (default 7, 3-20), `showChecklist` (default true),
`maxScore` (0 = checklist total of 25; otherwise the score is scaled). The Task pane explains the
4.6.1 task, a slide-by-slide plan (title, why I chose it, entry, mid, upper level, skills, sources,
questions), a research tip naming the BLS Occupational Outlook Handbook and the Arkansas Division of
Workforce Services (as text, no links), and the design requirements. The deck starts as one blank
Title Slide.

## Auto-grading (25 points)

Evaluated from the deck model and the history (slide-show runs). Lenient where fair: levels are
found by slide text, not position, and a slide counts for the level named in its title (or, if the
title names none, in its body), so "assistant to the manager" on an entry slide does not count as
upper level.

| Check | Std | Pts |
|---|---|---|
| At least `minSlides` slides | 2.4.5 | 2 |
| Title slide: slide 1 uses Title Slide layout with a title and a subtitle (the name) | 2.4.5 | 1 |
| Entry-level position: a slide about it (entry/beginning/starting/junior/trainee/apprentice) has a $ salary and an education word (diploma, certificate, associate, bachelor, master, degree, training, license, MBA, CPA, college, apprenticeship...) | 4.6.1 | 2 |
| Mid-level position (mid/middle/experienced/intermediate), same | 4.6.1 | 2 |
| Upper-level position (upper/senior/executive/director/chief/VP/top/advanced), same | 4.6.1 | 2 |
| A Sources slide (title Source(s)/Reference(s)/Works Cited/Bibliography/Citations, 3+ words) | 3.1.3 | 1 |
| A design theme other than the default | 2.4.1 | 1 |
| Text 18 pt or larger on every slide (14 pt allowed on the sources slide; needs 40+ words in the deck) | 2.4.1 | 1 |
| No slide over 50 words (sources slide excepted; needs 40+ words in the deck) | 2.4.1 | 1 |
| Slide master customized: a master object, or a master title/text style change | 2.4.4 | 2 |
| A transition on every (visible) slide | 2.4.3 | 2 |
| At least two animations | 2.4.3 | 2 |
| A hyperlink to an http(s) web address (text or object) | 2.4.2 | 1 |
| An action button (or object action) that goes to another slide (Next/Previous/First/Last/Last Viewed or an existing slide) | 2.4.2 | 2 |
| Speaker notes (3+ words) on at least half the slides | 2.4.5 | 2 |
| Rehearsed: a slide show started on slide 1 reached the last slide, when the deck had at least min(`minSlides`, slide count) slides | 2.4.5 | 1 |

Submit is a two-click button; `Zest.submitScore(score, { maxScore, artifacts, comment })`;
failures show "Retry submit"; `agsStatus` 'failed' and 'skipped' get their own messages; students can
keep working and submit again (locked only when the attempt policy says `canRetry === false`).
Scores are computed in the browser (as for any auto-graded Zest); use teacher review for high-stakes
grading. The grader cannot judge whether the facts are true or the sources reliable; the teacher
reads the deck (and can play it).

## Edit history, saving and artifacts

Every change is one compact operation with a relative timestamp: slides (add, duplicate, delete,
move, layout, hide), objects (add, delete, move/resize/nudge, fill/outline, z-order, group, link),
text (paragraph-range diffs, flushed after a pause of 1.4 s, every 5 words or when editing ends, so
typing becomes word/phrase-level entries), formatting, theme, background, header/footer, master
styles and master objects, transitions, animations, notes, undo/redo, session restarts, slide-show
runs (start slide, slides seen, reached the end, duration) and keyboard shortcuts (`ks`, e.g.
"Ctrl+M"), including shortcut-only actions (Ctrl+A, Tab, Shift+F10, copy). Full-screen changes and
opening/closing Master View are light events, not counted as edits.

**Paste tracking.** Text pasted from outside the zest (clipboard text that differs from the last
in-app copy) is pasted as plain text and recorded with its length (`xp`) on the text, notes or new
text box it went into: "Pasted 412 characters from outside into content on slide 3". Pasting is
never blocked.

The student page and the replay run the same deterministic model (`Core.Doc`), so the replay
rebuilds the deck exactly (checked with a key-order-independent comparison). State
(`Zest.saveState`, debounced 0.7 s; `loadState` on start, restored banner, sync indicator, Start
over) holds the deck, the log and the clock. If the log passes 400 KB the older half is folded into a
base deck (verified to replay to the same result; repeated until under the cap) and its counts are
kept, so a long session stays well under 1 MB (5,400 extra edits including 400 growing notes edits:
342 KB state, 346 KB submission). Artifacts: base deck, folded counts, log, final deck, checklist
results, stats (time, edits, undos, shortcuts and which ones, outside pastes and characters,
slide-show runs, slides, words, animations, transitions, slides with notes), settings.

## review.html

Thumbnails plus a large read-only slide (the slide master appears as an "M" thumbnail when edited),
speaker notes under it, a **Play slide show** button (same player, full screen when allowed), the
checklist with points and standards, summary tiles (time spent, edits, slides, words, animations,
slides with transitions, slides with notes, shortcuts used, undos, outside pastes, slide-show runs,
different shortcuts, plus shortcut chips), a list of outside pastes and of slide-show runs (click one
to jump the replay there), and the replay: play/pause, 1x/4x/16x, scrubber with marks (new slide;
design, master, transition or animation; outside paste; slide show; undo), the selected slide
follows each change and the changed objects are outlined, captions with a shortcut badge ("Ctrl+M
New slide 2 (Title and Content)", "Applied Push transition to all slides", "Added Fly In animation
to slide 3 content", "Edited slide master: added Rectangle", "Ran slide show from the beginning (8 of
8 slides, 2:10, reached the end)"), real elapsed time with pauses compressed (0.3-2.5 s per step),
Space and arrow keys. Without a review context it shows a scripted sample by Avery Student (22/25: a
Marketing Manager deck, an outside paste then undo, master footer bar and logo, notes on only 2
slides, a show stopped at slide 5), or the visitor's own preview submission. Submitted data is
rebuilt through the model's sanitizer and every value is escaped before rendering.

## Full screen (Chromebooks)

`zest.json` declares `"permissions": ["fullscreen"]`, so zest-server puts `allow="fullscreen *"` on the
content iframe and shows its own hover "Fullscreen" strip. Both pages also have a **Full screen**
button in the top bar (tooltip "Full screen (Esc to exit)"; it becomes "Exit full screen") that calls
`requestFullscreen` on the page (webkit fallback) and follows `fullscreenchange`, however full screen
ends (Esc, the Chromebook full-screen key, the wrapper button). Where full screen is not allowed the
button shows an in-page note ("Full screen isn't allowed here. Ask your teacher to turn on
Fullscreen in the Zest settings for this activity."). The layout is a 600 px minimum that fills the
frame, so in full screen the slide canvas, thumbnails and panes grow (slide 370 -> 483 px tall at
1366x768, 434 at 1280x800, 794 at 1920x1080) and shrink back on exit. The slide show requests full
screen by itself (as PowerPoint does) and leaves it when the show ends; Esc ends both, and leaving
full screen another way also ends the show. No shortcut was added for the toggle (F11 belongs to the
browser). Placements created before this version: open the placement in the Zest picker and tick
its Fullscreen checkbox (the server copies `permissions` only when the picker left them empty).

`sandbox.allowPopups` is true so that a student's web links can open in a new tab during the slide
show (they are plain anchors with `rel="noopener noreferrer"`; the zest never loads them).

## Known limits (vs. real PowerPoint)

No pictures, video, audio, charts, SmartArt, WordArt or tables (no network images; icons and shapes
instead); no rotation, cropping, shape effects, gradients on shapes, line arrows or connectors;
lines are boxes with a diagonal/horizontal line; no Outline view, Slide Sorter, Reading view or
presenter view; one slide master (layouts cannot be edited one by one; layout placeholders follow
the master); master title size scales all titles; no Find/Replace, spelling suggestions beyond the
browser's, comments or sections; no autofit (text can overflow a placeholder) and no automatic
hyperlinks for typed addresses (use Ctrl+K); undo history is per session; text-level undo while
typing is the app's (one step per flush), not character by character; slide sizes other than 16:9;
no export to .pptx. Phones are not a goal; tablets work with taps (drawing and dragging need a mouse
or trackpad).

## Tests (scratch: itb/pres/tests, run against the built files on port 8772)

- Core (Node, 106 assertions): slides/layouts/duplicate/delete/move, paragraph diffs, formatting
  (bold, grow/shrink steps, levels, alignment, clear), sanitizing of colours/links/objects, z-order,
  group, links, animations (replace, set, reorder, click numbering), transitions, theme, master
  styles, background, header/footer, undo/redo and its cap, captions, every grading rule with
  pass and fail cases, stats, deterministic replay, sanitizeDeck against injected markup.
- Preview at 1366x768 and 1024x680: the whole task by real keyboard and mouse (8 slides typed into
  placeholders, notes, Ctrl+K link, Harbor theme + variant, action button via Insert > Shapes, Fly In
  and Fade animations, Push + Apply To All, master footer bar drawn in Slide Master view, F5 and Space
  to the end) reaches 25/25 in about 15 s; no console errors, no external requests.
- Live (embed harness like embed.js, with its `allow` attribute; pathway Finance, minSlides 8,
  maxScore 100): no preview banner, parameters applied, state saved, restored after reload and again
  with localStorage cleared (wrapper copy), 25/25, two-click submit, payload complete (11 KB),
  100/100, resubmission with new work; review harness with those artifacts: name, score, exact
  rebuild, scrub to start (blank deck), captions, 16x playback to the final deck, thumbnails, the
  teacher's slide show (End, Esc); 50 checks.
- Shortcuts (real key presses): 108 checks, 39 different shortcuts recorded in the history, including
  outside paste by real Ctrl+V into text and onto the slide (recorded with length), and in-app paste
  not counted as outside.
- Features (51 checks) including a touch-tablet pass (tap placeholders, ribbon, thumbnails, themes,
  tap through the show).
- Full screen (42 checks): in-app button and the wrapper's button at 1366x768, 1280x800, 1920x1080
  (layout fills, slide grows, exit restores, work untouched), F5 auto full screen and Esc, dialogs
  still close, history events, a frame without the permission (note, show fills the frame), review.
- Long session (5,400 extra edits), injection test (crafted submission: no markup, no script, no
  `javascript:` links or `url()` styles).
- `zest-build.js --check`: PASS, no warnings. Security review: no network calls, no eval or dynamic
  scripts, no external resources (only the bridge and a `data:` favicon); sessionStorage only
  carries the preview submission to the preview review page; `navigator.userActivation` is read only
  to avoid focusing before the first user gesture; submitted data is sanitized and escaped.
