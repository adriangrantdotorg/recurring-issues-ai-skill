---
name: recurring-issues-ai-skill
description: "Recognize that a defect user reports has come up BEFORE and give it a PERMANENT fix instead of another patch. Use whenever he reports a bug, visual glitch, misalignment, broken behavior or 'it's doing X again' in any software project — and ALWAYS when his message says 'again', 'still', 'this isn't the first time', 'keeps happening', 'I already asked', 'we talked about this', 'find a permanent fix', or when a search of the repo's RECURRING.md / CLAUDE.md / git log finds the same symptom. Holds the history check (where past reports live), the four-part permanent-fix checklist (one producer, full sweep, an automatic guard that fails on regression, a rule with its trigger), the RECURRING.md ledger format, and the report line. Also use after fixing ANY defect, to append the ledger line that lets the next session find it."
---

# Recurring issues: second mention → permanent fix

user's standard (09-24-26): when the same issue is mentioned **two or more times**, a patch
is no longer acceptable — the fix must make the class impossible to reintroduce silently.
Sessions cannot see each other, so a repeat ALWAYS looks new unless you check history first.
The keycap misalignment reached a third report before he had to say "this isn't the first
time"; the cause (⌘⇧ glyphs missing from the app's fonts, six separate keycap styles) had
been there all along.

## 1. Detect — before touching code for any reported defect

**Instant repeat (no search needed):** his message says *again, still, this isn't the first
time, keeps happening, I already asked, we talked about this, same issue, permanent fix*.

**Otherwise search, in this order** (≈30 seconds; pick 2–4 symptom words — the thing, not the
screen, plus the UI's own label for the state when it has one (`not shown in list`): `keycap|shortcut glyph|kbd`, `truncat|ellips`, `focus|keyboard dead`):

```bash
grep -niE '<words>' RECURRING.md 2>/dev/null           # the ledger — first stop
grep -niE '<words>' CLAUDE.md                           # project gotchas / standing rules
git log --oneline -i --grep='<word>' | head -20         # past fix commits
```

When the project keeps issue notes (Email DX: Obsidian `Issues with Software/…`), grep those
too — `grep -rliE '<words>' "<vault>/Issues with Software"` — and the session transcripts as
a last resort (`grep -l -iE '<words>' ~/.claude/projects/<slug>/*.jsonl`).

**Discrimination**

| Counts as a repeat | Does not |
|---|---|
| Same SYMPTOM, any surface or cause (keycaps misaligned in Settings, then the strip) | A different symptom in the same component |
| An earlier fix that addressed one instance | A new feature request that touches the same area |
| His own words calling it a repeat — even with no ledger hit | |
| The same CLASS in a new flow: an earlier fix covered one path (09-17-26: a restored selection the view no longer held) and the report arrives through another (09-24-26: an account filter change left an excluded email in the pane) | A look-alike whose cause is a different class (a slow fetch is not a stale selection) |

| A WRITTEN RULE already covered the class but named it too narrowly (09-25-26: a skill said "never put a margin on a LINE"; the `---` rule WIDGET carried the margin and made the cursor jump) | |
| The first fix went into ONE instance and a skill NOTE, never into the TOOL that does the action (10-21-26: a macro opened in a smart folder; 10-08-26 fixed one macro and wrote a note, while `km-reveal` and the Run blocks kept doing it). A note is not the producer: fix the tool every path goes through, and add a hook or check that blocks the old way | |
| The first fix took his word in the CODE's narrower meaning (11-07-26: "text blocks should have a copy button"; the code's comment defined a text block as a fence, so only 4-space blocks were added and he reported inline code two days later). Before fixing a request that names a category or says "all", list every kind of thing on his screen that word could cover, and build for all of them or name the ones left out | |
| The fix SWAPPED the thing he objected to for a look-alike (10-31-26, VC Scout design pages: page screenshots → live scaled frames of the pages → a switcher strip above the page; "I'm still seeing screenshots", then "never include these top frames"). To him it is the same thing whatever draws it. Fix = remove the whole category (the bare page, nothing added), never a new kind of wrapper | |

When the signals can't be read, **treat it as a repeat**.

**When a rule already existed and the defect still shipped, widen the rule's WORDING to the
whole class** (lines → everything in the flow; "content text" → every content size in every
mode) in the same fix — the narrow wording is the second producer.

### "I said this before" and every note is empty: look in the code of the sibling projects (added 11-08-26)

*Trigger:* the report says it was asked before, and the ledger, project notes, memory, git log and past chats hold
nothing. *Discrimination:* no written record does not mean the claim is wrong: a behavior can live only as a habit in
another project's code (a new-tab link setting used 62 times, never written as a rule), which a new project can't learn
from. *Action:* grep the sibling projects for the code pattern itself, not for words about it; report that as the
cause, and still treat it as a repeat.

### "Was this already built? If so, how did it get lost?" (added 11-12-26)

*Trigger:* he asks whether a feature was already built here and how it got lost ("investigate if this feature was
already implemented, if so how did it get lost?"). *Discrimination:* "lost" assumes it once shipped in THIS project.
On 11-12-26, "(DEMO)" in every page title had never been in either Scout repo: `git log --all -S'(DEMO)'` was empty
in both. He had asked for it four days earlier for a different demo site, built from another repo. Grepping only this
project's own transcripts (`~/.claude/projects/<slug>/`) misses that. *Action:* (1) `git log --all --oneline
-S'<exact text>'` in every repo the feature should live in. A hit means it was removed: name the commit that dropped
it. (2) With no hit, grep EVERY project's transcripts for the exact text, `grep -rlF '<text>' ~/.claude/projects
--include='*.jsonl'`, and read the user message that asked for it (its date and project). (3) Answer in one line:
"never built here: you asked for it for <project> on <date>", then build it here with a guard test, so it cannot be
lost for real later.

### A "it took N seconds" report the app left no trace of (added 11-05-26)

- **Trigger:** the report is a DELAY or a stall ("took about 15 seconds", "two windows opened after a while") and nothing records timings (no log, no trace), so the cause can't be proven from the code.
- **Discrimination:** reading code and guessing ships a fix for the wrong cause; measuring a copy of the data proves only that ONE path is fast. In the case behind this rule, the database write measured 17 ms on a copy, yet the real stall was six overlapping reads at launch, 2.3–4.3 s each, which no code reading showed.
- **Action:** in the same turn, add an EVENT-DRIVEN slow-step log (no timer, no background watcher): one line when an IPC call runs past a budget (exempt calls that wait on the network or a dialog), when a key reaches the page late (`performance.now() - e.timeStamp`), when a verb's handler runs long, and for each window open with the wait until it shows. Cap the file size. Fix what IS provable, and say plainly which cause is NOT found yet. Read the log after the next build: it often names the cause within minutes. For overlapping reads, the fix is one at a time with one rerun (`singleFlight`) plus "only the newest answer lands".

## 2. The permanent fix — all four, or it isn't permanent

**Steps 2 (twins) and 3 (a guard that fails) apply to EVERY defect fix, first report included (user, 11-07-26).**
*Trigger:* you are fixing any defect, new or repeat. *Discrimination:* both Email DX repeats of 11-06-26 came from a
first fix that skipped them because this checklist ran only on second reports: the 11-02-26 link-bubble width fix
never looked at its twin, the hovered-link pill (built 09-10-26, same shape), which came back as "the URL types itself
out"; the 08-11-26 toolbar clamp shipped with `guard: none`, and a 10-28-26 change (the bar hides while the mouse is
down) broke it silently. A repeat still gets all four steps and the 🔁 report line. *Action:* before the ledger line,
grep for the shape (not a hand list: the 11-07-26 scan of every `position: fixed` rule found 9 more boxes) and fix
each twin in the same change; write a test that fails on the old code. The hook
`~/.claude/hooks/ledger-twins-check.py` (PostToolUse, `--test` self-test) sends back any new ledger line without
`twins:` or with a bare `guard: none`. The hook finds them only after a ` · ` separator: a line that
reads "… fix: x. twins: none" (a period, no `·`) is sent back as missing twins (11-07-26).

1. **Root cause at the ONE producer.** Find the single place the wrong thing is made (a
   formatter, a style, a query, a helper) and fix it there — or route every producer through
   one new component / function. Patching the screen in the screenshot is the failure mode.
2. **Sweep every instance.** `grep` the whole codebase for the pattern; migrate all of them
   in the same change, not only the one reported. **Include the TWINS** (09-28-26): when a flow
   has two paths (Open Source Maker: new repo vs linked; web vs native; edit vs preview mode),
   the same defect or feature almost always exists on the other path — three gaps in one day
   came from fixing one path only. Name the twin in the fix and give it the same test.
   **The guard reads EVERY page and EVERY data state, never a hand-picked list (VC Scout, 11-03-26).** *Trigger:* the
   guard you are writing or extending walks pages, screens or views (a phone-width check, a look test, a "words on a
   card" scan). *Discrimination:* the phone test checked 7 hand-picked pages, so Filings and both fund pages scrolled
   sideways unseen; the look test read only the sample data and the List view, so an empty Today, an empty Pipeline
   and the Board view broke unseen; a missing page and an error page had no state in any test. *Action:* loop over the
   app's shared every-page list (Scout: `PAGES` in `tests/e2e/pages.ts`), and add the states a sample can't reach as
   addresses: an empty filter (`?q=no-such-x`), each alternate view (`?view=board`), a missing address, a mistyped id.
   A state no test can reach (a whole empty database) gets one look in the screen review on a second server.
   The same holds for DATA a fix must reach (11-04-26, VC Scout News Links): a sweep that rewrites stored links must
   cover every column that can hold one, so its guard walks the schema itself (drizzle `getTableConfig` over every
   table: each jsonb column and each text column named `*url` / `*site` / `*link`) and fails on a column that is in
   neither the sweep's list nor a `NOT_LINKS` list with its reason, and on a `NOT_LINKS` name the schema no longer has.
   Its first run found 6 columns a hand-written list had missed.
   **Sweep the CONTEXTS a fix runs in, not only the call sites (Email DX, 11-18-26).** *Trigger:* the fix lives
   inside a branch (a view check, a mode, `if inbox`, `if searching`), or the sweep is "every verb that does X".
   *Discrimination:* on 11-17-26 every archive / delete / move verb was swept for "archive in a search → Not shown in
   list", but each fix sat inside the Inbox-view branch; a saved search begun in a LABEL view ("Self in Inbox") never
   reached it, and he reported it a second time the next day ("how did you miss this view"). The verbs were all
   covered; the places the user starts from were not. *Action:* list the states a user can be in when the verb runs
   (each view, each mode, search on or off, one account or many) and test the fix from each; put the fix BEFORE any
   such gate, and make the guard check that order in the source (Email DX `searchAdvance.guard.test.ts`: every verb
   calls `noteSearchAct` before the first view check; 9 of 10 cases failed on the old code).
3. **An automatic guard that FAILS on regression** — a unit test, a source-scanning test, a
   lint rule, a build-script check, or a hook. A note alone is not a guard. Pattern that
   worked (Email DX `keycap.guard.test.ts`): a test that scans `src/**/*.tsx` for the banned
   shape (raw `<kbd`, a chord printed as JSX text) and lists every offender with file:line.
   Another pattern (Markdown DX `web/test/rename.test.ts`, 10-08-26): a test that scans source
   for banned lifecycle listeners (e.g. `addEventListener("blur"` or `.onblur` on inline rename
   elements) to prevent fragile synthetic commit triggers. Make the guard's failure message say
   what to use instead.
   **The guard stays inside the project that had the defect; a hook for every project is an ask (added 11-08-26).**
   *Trigger:* the guard you are about to build would run outside this project: a global hook, a new line in the
   settings every session loads. *Discrimination:* the user's reaction to one built unasked after a link defect: "I
   don't want this." It was removed the same day, and so was the offer of a written rule elsewhere. A test or check in
   the project's own repo needs no ask. *Action:* build the project's guard; offer anything wider once, in one line,
   and build it only after a yes.

   **A shared build check or cross-repo rule must sweep every repo in `~/Development/*` before it ships (11-28-26, Taste Review / Email DX).**
   *Trigger:* you add or edit a check in a shared script (`~/.claude/skills/*/check.sh`, `~/Development/Themes/_Themes Menu MASTER/sync.sh`, `~/.claude/hooks/*`) or a cross-repo rule in `~/.claude/mac-app-rules.md` / `personal-software`.
   *Discrimination:* on 11-28-26 a new `/Applications` destination check in `mac-worktree-menu/check.sh` was tested only on `Taste Profile` and a 2-line `/tmp` mock; when user asked if it would hurt `Email DX`, sweeping `~/Development/*` showed false positives on two-line `DEST_DIR` worktree-native scripts (`Markdown DX`, `Open Source Maker`), Tauri `BUNDLE_SRC` scripts (`Email DX`), iOS `devicectl` scripts (`Clock DX`, `Reminders DX`), and Raycast `$ASSETS` helpers. Testing a fleet-wide check on one repo + one synthetic mock hides the other architectures in the fleet.
   *Action:* every shared check carries a `--self-test` mode (`~/.claude/skills/mac-worktree-menu/check.sh --self-test`) that tests positive and negative fixtures for each build archetype (single-instance `/Applications`, worktree-native `DEST_DIR`, Tauri `BUNDLE_SRC` + `F3` pin, iOS `devicectl`, Raycast `$ASSETS`, plus negative `out/` and `~/Applications` mocks) AND sweeps every live git repo in `~/Development/*` to fail on any false positive before you report the change as done.

   **A word scan reads string escapes as breaks (VC Scout, 10-31-26).** *Trigger:* a guard or codemod finds a word
   in source with a letter-boundary check (`(?<![A-Za-z])Name`). *Discrimination:* in source text
   `\nAcme Ventures` (a firm's name after a line break) the letter before the name is the `n` of `\n`, so a
   37-file rename skipped an email
   sign-off and the guard written the same way would have passed it. *Action:* replace `\\[ntr]` with a space
   before matching; strip a trailing comment only after whitespace (`(^|\s)//`), so a URL's `//` doesn't hide the
   rest of the line; then drop a probe file holding the real missed line and watch the guard fail before you trust it.
   **Swift app with no Xcode project or Package.swift (10-15-26, Issues With Software):** put
   the guard in `tests/<Name>/main.swift` (top-level code compiles only in a file named
   `main.swift` when several files are passed to `swiftc`), compile it with the SMALLEST set of
   `Sources/*.swift` it needs, and run it from `build.sh` BEFORE the script deletes the
   installed app, so a failure leaves the working app in place. Keep window-showing code out of
   that set: the `guard-onscreen-windows` hook refuses to run a binary whose sources order a
   window in, so split a view class into its own file. Prove the guard bites by compiling it
   once against the old file (`git show HEAD:Sources/X.swift > <scratch>/X.swift`): it must
   fail there and pass on the fix. Best of all is a MEASURED symptom (lay out with
   `NSLayoutManager` and compare rects), not only a source shape.
   **A guard walks the path the report took, not a shortcut to the same screen (VC Scout, 11-05-26, 2nd report).**
   *Trigger:* the defect is about where a link lands or what a click does. *Discrimination:* the first deep-link guard
   opened a hand-picked address with a full page load (`page.goto("/trends#<id>")`) and passed for three weeks; the
   report came from an in-app click on a ticker item, a client-side navigation that never scrolled or marked the item,
   to an address the page did not draw at all. *Action:* read the links the site actually draws (every one, from the
   page), click each the way a person does (in-app, after hydration), assert the result, and put the reported case in
   the test data so the guard fails on the old code.
   The same holds for the INPUT path (Email DX, 11-07-26): a probe step selecting text by keyboard passed on the old
   code, because the defect (a format bar off the left edge) only happened after a MOUSE select, where the bar hides
   while the button is down. Replay the input the report used (mouse press, drag, release), and keep a step only once
   it fails on the old code.
   **A text-fit fix in one direction breaks the other: guard both wrap AND overflow (11-07-26).** *Trigger:* you
   fix text that wraps where it shouldn't (`white-space: nowrap`, shorter labels) or text that spills (wrapping
   again). *Discrimination:* the first fix stopped a sidebar answer wrapping; the next report was a value on another
   page running out of its box, because the same no-wrap rule now pushed it past the edge, and the wrap test passed.
   *Action:* give the text WIDTH (an icon above instead of beside, a wider column), never clip or spill; the guard
   measures every text element on every page against its nearest box (the first ancestor with a background, border
   or shadow): its text range must sit inside that box, and a row label must stay on one line where that is the rule.
   Run it on the old code first: it must name the reported text.
   **A size test is not a position test (VC Scout, 11-03-26, 2nd report).** *Trigger:* the defect is about how two
   things line up (a word on a logo's baseline, a label beside an icon). *Discrimination:* the first lockup guard
   checked only the font size, passed, and the header kept centering AI SCOUT on the logo's box; he: "the logo text is
   still unaligned". *Action:* measure the relation itself in the browser: a zero-height marker inside the word for its
   baseline against the other element's edge, the font's own cap height (`measureText().actualBoundingBoxAscent`), after
   `document.fonts.ready`; prove the assumption it rests on (the logo's letters reach its bottom edge: 0 px, measured).
   **A guard on the reported symptom passes while the fix breaks a neighbour (VC Scout, 11-03-26).** *Trigger:* you
   fix a layout defect (something sitting on something, a misplaced logo) and the new guard measures only that
   overlap. *Discrimination:* the new card layout passed all 118 browser tests (logo clear of the ring and tags) while
   the card's globe button had vanished and the logo was drawn too big: an `aspect-ratio` box stretched in one axis
   took its other side from it (a flex column's `flex:1` set the height, so the width came out 490px in a 413px card).
   Separately, a JS-placed element was measured before the web fonts loaded and passed at its pre-font spot. *Action:*
   (1) screenshot the real screen after every layout fix, even with every test green; (2) add a containment check
   beside the overlap check: every control and picture stays inside its card (`r.left >= card.left - 1 && r.right <=
   card.right + 1`); (3) measure after `document.fonts.ready` and two `requestAnimationFrame`s; (4) an `aspect-ratio`
   box that is stretched gets both sides set (`width:100%` with `align-self:stretch`), or loses the ratio.
4. **Written down with its trigger** — the project CLAUDE.md entry says what the class is,
   how a future session detects it (a grep, a measurement), and where the guard lives.

Verify with a **measurement**, not a look: geometry (`getBoundingClientRect` centers equal),
a failing-then-passing test, a count that went to zero.

**A decision inherited from an older repo is unguarded when its test can't run in the new one (11-03-26, VC Scout).**
*Trigger:* the repo was copied or grown from another (VC Scout's `Engine/` from Courtside Scout), its `RECURRING.md`
carries the old repo's lines, and you are about to apply a general default (an accessibility norm, a library's
recommended setting) or fix a symptom. *Discrimination:* Courtside decided on 10-14-26 that Scout ignores the Mac's
Reduce Motion; the line sat in VC Scout's ledger and its only test sat in Engine's Courtside browser suite, which needs
Courtside's data and had never run in VC Scout. A session fixed the "not glowing" Live dot by obeying Reduce Motion,
from habit, and he asked "You should have already known this … how do we avoid you missing things that you should
already know from the Courtside build?" *Action:* (1) grep the ledger for the topic BEFORE choosing the fix, even when
the fix looks like a standard default; (2) for each old-repo decision whose guard cannot run here, add a guard that
does (a source-scan unit test runs for every firm with no data) and list the rest in the project CLAUDE.md, read
every session; (3) name the old suite that doesn't run as work to port (VC Scout: Plan step 12).

**A "never do X" decision is guarded by a scan for X, everywhere X can come from (11-05-26).** *Trigger:* the first
fix of a repeat settled a rule of the form "never X" (never obey an OS setting, never call an API from the client) and
its guard checked the instances first reported. *Discrimination:* the first guard pressed three named animations and
passed for three weeks while a redesign, ported from mockups, brought the banned OS check back on four new ones; the
mockups themselves held 18 more. A guard on instances can't see new code. *Action:* a source-scan test that fails on
the banned shape across the whole source AND the folders code is copied from (mockups, templates, an older repo's
copy), with its failure message naming what to use instead; keep the instance test as a second guard.

**A look guard that reads an empty page is not a guard (11-03-26, VC Scout).** *Trigger:* a browser test checks how
pages look (fonts, contrast, cards) on a made-up test copy of the data. *Discrimination:* the test data had no funds,
deals or Tracking items, so "small labels are never in the heading font" passed on an empty Co-Investors page; the
first rows user asked to see showed fund names in tiny Cormorant, an "Area" header and an empty picture slot.
*Action:* give the test data at least a few rows for every page the look tests visit, and add rows whenever a page
turns out empty; the same data serves the review copy he looks at.

**A fix whose test can't fail the way production fails is not a guard (10-18-26, Taste Profile).** *Trigger:* a fix
depends on an outside resource being there later: a file in a scratchpad or worktree, a cache, a server, a page path
saved in a record. *Discrimination:* the 10-10-26 "pictures in the review" fix was tested against a fixture page that
never disappears, while 44 of 57 real pages were deleted with their scratchpads and worktrees before the weekend; the
test passed and the review went back to text. *Action:* the guard deletes (or breaks) the resource the way production
does, then checks the result still holds; when the resource is known to vanish, copy what you need at the moment it
exists (Taste Profile keeps pages and their pictures in `design/kept/`), and make the fallback LOUD (a red line on the
card), never a quiet degrade.

**A test fed a message shape you INVENTED is not a guard (10-24-26, Repeat Status).** *Trigger:* the code under test
reads data another program produces (a daemon's WebSocket or HTTP JSON, a CLI's `--json`, a file another app
writes), and the test builds that data by hand. *Discrimination:* the tests sent `"device": ["id": "x"]` while
the real daemon sends `"device": "Mac Mini 2024"`; every test passed, and in production every message read as
"paused", so Repeat Off took a route that did nothing. A shape copied from the producer's docs is better than a
guess and still second best. *Action:* capture one real sample from the running producer (`curl` its state route,
run the CLI) and use it as the fixture, or at least one fixture in that exact shape; name where it came from in a
comment; prove the guard fails on the old code before calling the fix done.
The same holds for a LAYOUT you never saw drawn (10-31-26, Ship Bar notes list): the 10-30-26 test pinned the new
Box shape exactly, passed, and pinned the very shape that overlapped on desktop; the harness has no pixels. When the
test can't see the screen, the guard encodes a shape a sibling element ALREADY draws right in his screenshots (name
it in the test's comment), never your new theory. Check the sibling has the same NEIGHBOURS too: the 10-31-26 second
fix copied the header's − ("a Button direct in its row draws right"), but the header had nothing above it and also
overflowed, hidden by the band's scroll; the third report showed the real rule (lines of Buttons need a blank line
between). Before copying, read the screenshot for the sibling's edges, not only its middle.
- **Cross-boundary schema parity guard (added 11-14-26):** When one layer (e.g., Swift/TS UI) serializes shared JSON or IPC payloads read by another layer (e.g., Python/Node CLI), unit tests that construct their own hand-typed fixture dicts in the consumer will keep passing even while production falls back silently to defaults due to a mismatched field name (e.g., `"playlists"` vs `"order"`). The guard must assert key parity directly against the producer's serializer or parse a real sample produced by the upstream component.

**A rule about what the AI's replies SAY: delete the template, and guard where running sessions are reached
(10-31-26).** *Trigger:* the repeat is a line or phrase in Claude's chat replies that an instruction file asked for (a
template sentence in CLAUDE.md, an output style, a skill). *Discrimination:* the first fix added an exception under the
template ("skip it when the reply already lists the files"); a session that had loaded the file earlier never saw the
exception, and even with it a ready-made sentence gets pasted by habit. Instruction files and the hook LIST load at
session start; a registered hook SCRIPT is read fresh on every run. *Action:* (1) remove the template outright instead
of adding a condition; (2) put the check inside an already-registered Stop hook script, with the real flagged lines as
fixtures and a quoted mention of the line allowed, so it bites in running sessions too; (3) log it in
`~/.claude/RECURRING.md`, the ledger for the AI's own replies and rules.

**A second report the SAME day means the first fix covered instances, not the class: load-test it the way
production loads it (10-29-26, Open Source Maker freeze).** *Trigger:* you fixed a hang, freeze or race by moving the
named callers (two bridge calls off the main thread), and the same symptom comes back. *Discrimination:* the first fix
held for the calls it moved, but the cause was a shared resource (the dispatch pool) every caller drew on; a name-list
source scan missed a third caller reached through `SyncAllRun.shared.start`. A clean normal run proves nothing for a
load-dependent bug. *Action:* reproduce under the real load (a burst of requests while the store change reloads every
window), `sample` the stuck process and COUNT threads (100+ waiting = pool starvation, not one bad call), fix the
shared mechanism, and add a runtime guard that recreates the load; keep any source scan only as a second guard.

**Run the new guard on the OLD code before trusting a fix for an intermittent failure (11-05-26).** *Trigger:* a
test fails now and then (once in a full run, never alone) and you have written a test or probe that is meant to
recreate it. *Discrimination:* a test that held a save back 1.5 s, written for a suspected save-versus-page race,
PASSED on the old code: the race was real but not the cause. Measured instead: the flaky test run beside the suite
with `--repeat-each=6` failed 2 of 6 (alone 0 of 3): another test changed the same row at the same time; a trace kept
on failure later named a second cause. Timeouts on a loaded machine are a third look-alike. *Action:* (1) swap the old
file back in (`git show HEAD:<file> > <file>`), rebuild, run the new test: it must FAIL (several files in zsh: a list in
a string never splits into words, so `for f in $FILES` swaps nothing and the "old" run tests the new code; use an array,
`FILES=(a b)`, and print `git diff --stat` after the swap, which must be empty); if it passes, remove the
speculative fix instead of shipping it; (2) run the flaky test beside the others with `--repeat-each` before
suspecting the app; (3) keep a trace for every failed test (Playwright `trace: "retain-on-failure"`) and read its
network log; (4) before blaming a change for timeouts, read `uptime` and run the same tests on a build WITHOUT the
change (a load average of 40 timed out 6 of 6 either way).

**A fix that did not hold means your model of the bug is wrong: reproduce it where HE sees it
before writing another fix (10-06-26).** *Trigger:* a repeat report right after a fix you had
"verified". *Discrimination:* the forward To-field cursor got three fixes in one day (Tab order, an
inert frame, an activation repair), each passing a headless probe that could not show the symptom at
all (an inactive window draws no caret); a log of focus events could not either. *Action:* stop
theorizing; reproduce the exact symptom yourself in his real environment (the installed app, the
active window; ask in chat when that needs his screen) and confirm the reproduction is valid; then
bisect with ONE diagnostic build whose suspects are runtime switches, and ship only the change that
flips the measured symptom. Delete the diagnostics and any logging that did not help afterwards.

## 3. Report

First line of the reply: **`🔁 Second report of <symptom> — permanent fix`** (third, fourth…
as counted). Then, briefly: why it kept recurring (the real cause), what now makes it
impossible (the producer + the guard), and the measurement.

**A gap the fix leaves open carries its fix in the same breath (user, 10-20-26).** *Trigger:* your report names
something still wrong after the fix ("one gap remains", "still possible", "except when …"). *Discrimination:* on
10-20-26 the Escape fix report ended "⚠️ One gap remains: … the card can still get stuck" with no fix; he: "What is
your fix for this … If you're going to state a problem, you should try to state a solution. Again, brevity is key."
*Action:* small and safe → fix it before replying and report it as fixed; otherwise one line `❌ Not fixed: <what goes
wrong>`, then your fix in one or two lines, then the question laid out per the global question rules (both options
named, a short table, answer words = column names). A fix that needs his OK first (a background watcher, a privacy
setting) is still named, never left out.

The written rule from the checklist goes to him as the card global `~/.claude/CLAUDE.md` (voice section) names for
where it was saved: Before / Now for that file, a FILE card (name + path) for a project CLAUDE.md or anything else;
never as Trigger / Discrimination / Action labels.

## 4. Ledger — after EVERY defect fix, repeat or not

`RECURRING.md` at the repo root (committed, so every worktree sees it). Create it on the first
fix. A defect in how the AI's replies read or how its rules behave has no project repo: its ledger is
`~/.claude/RECURRING.md` (started 10-31-26). One line per defect, newest at the top of its section; update the count when a known
symptom returns:

```
MM-DD-YY · <symptom keywords, the words he'd use> · <Nth> report · cause: <one phrase> · fix: <what> · twins: <each place with the same shape and what was done, or "none (<why>)"> · guard: <test / check, or "none (<why no test can run>)">
```

- Symptom words are for FUTURE GREPS — write the words he uses ("misaligned", "cut off",
  "nothing happens"), plus the component name.
- A first-time fix still gets a line (`1st report`) — that line is what turns the next mention
  into a detected repeat. A bare `guard: none` no longer passes: name why no test can run.
- A line with `guard: none` whose count reaches 2 is the ledger telling you step 2 is due.

## Where the rule lives

Global `~/.claude/CLAUDE.md` → "A defect reported a SECOND time gets a PERMANENT fix". This
skill is the playbook it points to. Phase 2 (not built, 09-24-26): a UserPromptSubmit hook that
greps the ledger for words in each message — deferred because his messages are often a note
path whose symptom lives in screenshots, so keyword matching would miss.
