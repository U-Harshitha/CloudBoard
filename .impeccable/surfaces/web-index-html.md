---
version: 1
slug: "web-index-html"
primary_target: "web/index.html"
related_targets: []
---

# Surface: CloudBoard web app (web/index.html)

Scope: the whole web app: sign-in, Clips (send + history), Devices (this device, device list, ways to connect, access keys), copy sheet, Shortcut sheet, toast.
Mode: operate.
Audience: public sign-ups who move text between a computer, phone and tablet; opened briefly and often.
Job: send text out and pick up the latest clip, equally often.
Constraints: plain HTML/CSS/JS, no build step; keep every element id the JS uses; free hosting; dark board shell.
Open decisions: light theme (not built; the board is dark by design).

## Direction contract

THESIS: Your clips are arrivals on a station board: each one comes in from a named device at a time, and you take it with one tap. Refuses the category default of a white notes list with a purple accent and rounded cards.

OWN-WORLD: Matte flap-black board (#0B0C0E) on a brushed steel-grey shell (#1B1E22), ruled rows, letter-white type (#F2F1EC), steel grey secondary (#A3A7AD), amber (#FFB000) for the newest arrival, primary actions and selection, signal red (#E5484D) only for delete and errors. Barlow Condensed in caps with tracking for labels, columns, device names and times; Barlow for clip text so real content stays readable; JetBrains Mono only for code clips and keys.

STORY: The visitor sees the newest clip at the top of the board with where it came from and when, taps it or its Copy button to copy, or types into Send and presses Send. Devices shows each device as a board row with its notification state, and how to connect more.

FIRST VIEWPORT: Top bar: CLOUDBOARD wordmark left, Clips/Devices tabs, live flap clock and avatar right. Under it a Send panel (textarea, Send clipboard, amber Send). Then the board: column heads FROM, CLIP, TIME; rows ruled; the newest row carries an amber NEW lamp. Primary action: Copy on each row; Send in the panel.

FORM: challenger signals-instruments-split-flap-concourse (rail concourse split-flap board), chosen by the user over the assigned direction; seed:149b37accd7daf09. Signature move: the FROM and TIME columns are set in split-flap cells, and a newly arrived clip's device name and time flip in character by character.

FINISH: "unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance"
