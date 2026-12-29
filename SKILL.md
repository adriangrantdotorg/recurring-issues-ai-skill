---
name: recurring-issues-ai-skill
description: "Recognize that a defect the user reports has come up BEFORE and give it a PERMANENT fix instead of another patch. Use whenever the user reports a bug, visual glitch, misalignment, broken behavior or 'it's doing X again' in any software project — and ALWAYS when the user's message says 'again', 'still', 'this isn't the first time', 'keeps happening', 'I already asked', 'we talked about this', 'find a permanent fix', or when a search of the repo's RECURRING.md / CLAUDE.md / git log finds the same symptom. Holds the history check (where past reports live), the four-part permanent-fix checklist (one producer, full sweep, an automatic guard that fails on regression, a rule with its trigger), the RECURRING.md ledger format, and the report line. Also use after fixing ANY defect, to append the ledger line that lets the next session find it."
---

# Recurring issues: second mention → permanent fix

When the same issue is mentioned **two or more times**, a patch
is no longer acceptable — the fix must make the class impossible to reintroduce silently.
Sessions cannot see each other, so a repeat ALWAYS looks new unless you check history first.
A keycap misalignment, for example, can reach a third report while its real cause (⌘⇧ glyphs
missing from the app's fonts, six separate keycap styles) has been there all along.

## 1. Detect — before touching code for any reported defect

**Instant repeat (no search needed):** the user's message says *again, still, this isn't the first
time, keeps happening, I already asked, we talked about this, same issue, permanent fix*.

**Otherwise search, in this order** (≈30 seconds; pick 2–4 symptom words — the thing, not the
screen, plus the UI's own label for the state when it has one (`not shown in list`): `keycap|shortcut glyph|kbd`, `truncat|ellips`, `focus|keyboard dead`):

```bash
grep -niE '<words>' RECURRING.md 2>/dev/null           # the ledger — first stop
grep -niE '<words>' CLAUDE.md                           # project gotchas / standing rules
git log --oneline -i --grep='<word>' | head -20         # past fix commits
```

When the project keeps issue notes (a notes folder, an `issues/` directory), grep those
too — `grep -rliE '<words>' "<notes folder>"` — and the session transcripts as
a last resort (`grep -l -iE '<words>' ~/.claude/projects/<slug>/*.jsonl`).

**Discrimination**

| Counts as a repeat | Does not |
|---|---|
| Same SYMPTOM, any surface or cause (keycaps misaligned in Settings, then the strip) | A different symptom in the same component |
| An earlier fix that addressed one instance | A new feature request that touches the same area |
| The user's own words calling it a repeat — even with no ledger hit | |
| The same CLASS in a new flow: an earlier fix covered one path (a restored selection the view no longer held) and the report arrives through another (an account filter change left an excluded item in the pane) | A look-alike whose cause is a different class (a slow fetch is not a stale selection) |

| A WRITTEN RULE already covered the class but named it too narrowly (a rule said "never put a margin on a LINE"; the `---` rule WIDGET carried the margin and made the cursor jump) | |
| The first fix went into ONE instance and a skill NOTE, never into the TOOL that does the action (one script that opened files in the wrong place was fixed and a note written, while the shared helper every other script calls kept doing it). A note is not the producer: fix the tool every path goes through, and add a hook or check that blocks the old way | |
| The first fix took the user's word in the CODE's narrower meaning ("text blocks should have a copy button"; the code's comment defined a text block as a fence, so only 4-space blocks were added and inline code was reported next). Before fixing a request that names a category or says "all", list every kind of thing on the user's screen that word could cover, and build for all of them or name the ones left out | |
| The fix SWAPPED the thing the user objected to for a look-alike (design preview pages: page screenshots → live scaled frames of the pages → a switcher strip above the page; "I'm still seeing screenshots"). To the user it is the same thing whatever draws it. Fix = remove the whole category (the bare page, nothing added), never a new kind of wrapper | |

When the signals can't be read, **treat it as a repeat**.

**When a rule already existed and the defect still shipped, widen the rule's WORDING to the
whole class** (lines → everything in the flow; "content text" → every content size in every
mode) in the same fix — the narrow wording is the second producer.

### "I said this before" and every note is empty: look in the code of the sibling projects

*Trigger:* the report says it was asked before, and the ledger, project notes, memory, git log and past chats hold
nothing. *Discrimination:* no written record does not mean the claim is wrong: a behavior can live only as a habit in
another project's code (a new-tab link setting used 62 times, never written as a rule), which a new project can't learn
from. *Action:* grep the sibling projects for the code pattern itself, not for words about it; report that as the
cause, and still treat it as a repeat.

### "Was this already built? If so, how did it get lost?"

*Trigger:* the user asks whether a feature was already built here and how it got lost ("investigate if this feature was
already implemented, if so how did it get lost?"). *Discrimination:* "lost" assumes it once shipped in THIS project.
For example, a "(DEMO)" label in every page title may never have been in this repo: `git log --all -S'(DEMO)'` is
empty, because the user asked for it days earlier for a different site, built from another repo. Grepping only this
project's own transcripts (`~/.claude/projects/<slug>/`) misses that. *Action:* (1) `git log --all --oneline
-S'<exact text>'` in every repo the feature should live in. A hit means it was removed: name the commit that dropped
it. (2) With no hit, grep EVERY project's transcripts for the exact text, `grep -rlF '<text>' ~/.claude/projects
--include='*.jsonl'`, and read the user message that asked for it (its date and project). (3) Answer in one line:
"never built here: you asked for it for <project> on <date>", then build it here with a guard test, so it cannot be
lost for real later.

### A "it took N seconds" report the app left no trace of

- **Trigger:** the report is a DELAY or a stall ("took about 15 seconds", "two windows opened after a while") and nothing records timings (no log, no trace), so the cause can't be proven from the code.
- **Discrimination:** reading code and guessing ships a fix for the wrong cause; measuring a copy of the data proves only that ONE path is fast. In one desktop app, the database write measured 17 ms on a copy, yet the real stall was six overlapping reads at launch, 2.3–4.3 s each, which no code reading showed.
- **Action:** in the same turn, add an EVENT-DRIVEN slow-step log (no timer, no background watcher): one line when an IPC call runs past a budget (exempt calls that wait on the network or a dialog), when a key reaches the page late (`performance.now() - e.timeStamp`), when a verb's handler runs long, and for each window open with the wait until it shows. Cap the file size. Fix what IS provable, and say plainly which cause is NOT found yet. Read the log after the next build: it often names the cause within minutes. For overlapping reads, the fix is one at a time with one rerun (`singleFlight`) plus "only the newest answer lands".

### A defect that "happened too fast to screenshot"

- **Trigger:** the report says it flashed, "for a second", "too fast to screenshot", or the user sends an OLD screenshot of
  a look-alike instead.
- **Discrimination:** the end state is right, so every check that looks AFTER the action passes. The cause sits
  between two awaited calls: in an email client, Update Filter = create the new filter, then delete the old (the
  mail API has no update), and the store learned of the new one before the delete answered, so the still-open box drew both for that
  round trip. A plain slow screen ("it took 15 s") is the section above, not this.
- **Action:** (1) list every `await` in the flow and what the screen draws between them; (2) fix the order: finish
  every remote call, close the surface, then apply the store change in ONE batched update (a failed second call gets
  its own toast); (3) guard: slow the mock's second call (a test-only delay setting), record every state from before the
  click to after it with a `MutationObserver`, and assert no recorded state breaks the rule; it must fail on the old
  order first (there: pill counts 1 → 2, fix stays 1).

### A fix that switches on what is happening at that moment is built from a REAL recorded run

*Trigger:* the fix adds a condition on state at the moment something fires: which app is in front, a page's address,
a window's title, whether a process runs, a variable's value (an automation's condition, a hook's filter, an `if` in an
app's event handler). *Discrimination:* an automation that runs when an app launches got a filter "a browser is in front AND
its tab is a certain page". It passed 5 probes with typed-in sample values, and the next real link click still ran
it: in the real sequence, the app in front at launch was a notes app, then the launched app itself. The macOS log
held that sequence; nobody had checked it for which app was in front. A probe with typed values proves only that the
condition reads them correctly, never that the real event produces them. *Action:*
1. Before writing the condition, pull ONE real past run from the record and read each value the condition will test,
   at that moment: `/usr/bin/log show --start … --end …` (front apps: `process == "runningboardd" AND eventMessage
   CONTAINS "\"frontmost:"`; launches and quits of an app), or the app's own log. Write the times into the
   reply's working notes, not from memory.
2. No real run on record and none I can cause safely: build the condition from what the record CAN show, and say
   in the first line of the report "❓ Not proven on a real <event>", never "✅ Fixed".
3. Probes with sample values stay, but they use the values read in step 1, not ones I imagine.

## 2. The permanent fix — all four, or it isn't permanent

**Steps 2 (twins) and 3 (a guard that fails) apply to EVERY defect fix, first report included.**
*Trigger:* you are fixing any defect, new or repeat. *Discrimination:* repeats often come from a first fix that skipped these
two steps: a link-bubble width fix never looks at its twin, the hovered-link pill with the same shape, which then
comes back as its own report; a toolbar position fix ships with `guard: none`, and a later change (the bar hides
while the mouse is down) breaks it silently. A repeat still gets all four steps and the 🔁 report line. *Action:* before the ledger line,
grep for the shape (not a hand list: one scan of every `position: fixed` rule in an app found 9 more boxes) and fix
each twin in the same change; write a test that fails on the old code. Every
new ledger line names its `twins:` and its `guard:`, never a bare `guard: none`. Put a ` · ` separator before each
field, not a period, so the ledger stays easy to search.

1. **Root cause at the ONE producer.** Find the single place the wrong thing is made (a
   formatter, a style, a query, a helper) and fix it there — or route every producer through
   one new component / function. Patching the screen in the screenshot is the failure mode.
2. **Sweep every instance.** `grep` the whole codebase for the pattern; migrate all of them
   in the same change, not only the one reported. **Include the TWINS**: when a flow
   has two paths (new project vs linked project; web vs native; edit vs preview mode),
   the same defect or feature almost always exists on the other path. Name the twin in the fix and give it the same test.
   **The guard reads EVERY page and EVERY data state, never a hand-picked list.** *Trigger:* the
   guard you are writing or extending walks pages, screens or views (a phone-width check, a look test, a "words on a
   card" scan). *Discrimination:* in one web app the phone test checked 7 hand-picked pages, so three others scrolled
   sideways unseen; the look test read only the sample data and the list view, so the empty pages
   and the board view broke unseen; a missing page and an error page had no state in any test. *Action:* loop over the
   app's shared every-page list (for example a `PAGES` constant the tests import), and add the states a sample can't reach as
   addresses: an empty filter (`?q=no-such-x`), each alternate view (`?view=board`), a missing address, a mistyped id.
   A state no test can reach (a whole empty database) gets one look in the screen review on a second server.
   The same holds for DATA a fix must reach: a sweep that rewrites stored links must
   cover every column that can hold one, so its guard walks the schema itself (drizzle `getTableConfig` over every
   table: each jsonb column and each text column named `*url` / `*site` / `*link`) and fails on a column that is in
   neither the sweep's list nor a `NOT_LINKS` list with its reason, and on a `NOT_LINKS` name the schema no longer has.
   Its first run found 6 columns a hand-written list had missed.
   **Sweep what the PERSON can do to the thing, not only the code.** *Trigger:* the fix teaches a tool to
   recognize and leave alone a file, row or setting the user made. *Discrimination:* a clean-up tool learned that a
   RENAMED file is the user's; hours later the user moved that file into a folder of their own, and the next run would
   have thrown its original away, though the first fix had a passing test. *Action:* list each thing a person can do to
   it (rename, move into a folder, copy, edit, add a new one) and give the self-test one case for each; recognize
   ownership by what the tool itself writes, so anything else is the user's by default.
   **Sweep the CONTEXTS a fix runs in, not only the call sites.** *Trigger:* the fix lives
   inside a branch (a view check, a mode, `if inbox`, `if searching`), or the sweep is "every verb that does X".
   *Discrimination:* in an email client every archive / delete / move verb was swept for "archive in a search → Not shown in
   list", but each fix sat inside the Inbox-view branch; a saved search begun in a LABEL view never
   reached it, and the same defect was reported a second time. The verbs were all
   covered; the places the user starts from were not. *Action:* list the states a user can be in when the verb runs
   (each view, each mode, search on or off, one account or many) and test the fix from each; put the fix BEFORE any
   such gate, and make the guard check that order in the source (every verb
   calls the shared fix before the first view check, and the test fails on the old code).
3. **An automatic guard that FAILS on regression** — a unit test, a source-scanning test, a
   lint rule, a build-script check, or a hook. A note alone is not a guard. Pattern that
   works: a test that scans `src/**/*.tsx` for the banned
   shape (raw `<kbd`, a chord printed as JSX text) and lists every offender with file:line.
   Another pattern: a test that scans source
   for banned lifecycle listeners (e.g. `addEventListener("blur"` or `.onblur` on inline rename
   elements) to prevent fragile synthetic commit triggers. Make the guard's failure message say
   what to use instead.
   **The guard stays inside the project that had the defect; a hook for every project is an ask.**
   *Trigger:* the guard you are about to build would run outside this project: a global hook, a new line in the
   settings every session loads. *Discrimination:* a guard that reaches other projects changes how the user works
   everywhere, so it needs their yes first. A test or check in
   the project's own repo needs no ask. *Action:* build the project's guard; offer anything wider once, in one line,
   and build it only after a yes.

   **A shared build check or cross-repo rule must sweep every repo it covers before it ships.**
   *Trigger:* you add or edit a check in a script that several repos share, or a rule that applies to more than one repo.
   *Discrimination:* testing a shared check on one repo and one synthetic mock hides the other build setups it will meet, and it then raises false positives on them.
   *Action:* give every shared check a `--self-test` mode with passing and failing fixtures for each kind of build it covers, and run it over every live repo it applies to; fix any false positive before you report the change as done.

   **A word scan reads string escapes as breaks.** *Trigger:* a guard or codemod finds a word
   in source with a letter-boundary check (`(?<![A-Za-z])Name`). *Discrimination:* in source text
   `\nAcme Ventures` (a firm's name after a line break) the letter before the name is the `n` of `\n`, so a
   37-file rename skipped an email
   sign-off and the guard written the same way would have passed it. *Action:* replace `\\[ntr]` with a space
   before matching; strip a trailing comment only after whitespace (`(^|\s)//`), so a URL's `//` doesn't hide the
   rest of the line; then drop a probe file holding the real missed line and watch the guard fail before you trust it.
   **Swift app with no Xcode project or Package.swift:** put
   the guard in `tests/<Name>/main.swift` (top-level code compiles only in a file named
   `main.swift` when several files are passed to `swiftc`), compile it with the SMALLEST set of
   `Sources/*.swift` it needs, and run it from `build.sh` BEFORE the script deletes the
   installed app, so a failure leaves the working app in place. Keep window-showing code out of
   that set, so the test never puts a window on screen: split a view class into its own file. Prove the guard bites by compiling it
   once against the old file (`git show HEAD:Sources/X.swift > <scratch>/X.swift`): it must
   fail there and pass on the fix. Best of all is a MEASURED symptom (lay out with
   `NSLayoutManager` and compare rects), not only a source shape.
   **A guard walks the path the report took, not a shortcut to the same screen.**
   *Trigger:* the defect is about where a link lands or what a click does. *Discrimination:* the first deep-link guard
   opened a hand-picked address with a full page load (`page.goto("/trends#<id>")`) and passed for three weeks; the
   report came from an in-app click on a ticker item, a client-side navigation that never scrolled or marked the item,
   to an address the page did not draw at all. *Action:* read the links the site actually draws (every one, from the
   page), click each the way a person does (in-app, after hydration), assert the result, and put the reported case in
   the test data so the guard fails on the old code.
   The same holds for the INPUT path: a probe step selecting text by keyboard passed on the old
   code, because the defect (a format bar off the left edge) only happened after a MOUSE select, where the bar hides
   while the button is down. Replay the input the report used (mouse press, drag, release), and keep a step only once
   it fails on the old code.
   **A text-fit fix in one direction breaks the other: guard both wrap AND overflow.** *Trigger:* you
   fix text that wraps where it shouldn't (`white-space: nowrap`, shorter labels) or text that spills (wrapping
   again). *Discrimination:* the first fix stopped a sidebar answer wrapping; the next report was a value on another
   page running out of its box, because the same no-wrap rule now pushed it past the edge, and the wrap test passed.
   *Action:* give the text WIDTH (an icon above instead of beside, a wider column), never clip or spill; the guard
   measures every text element on every page against its nearest box (the first ancestor with a background, border
   or shadow): its text range must sit inside that box, and a row label must stay on one line where that is the rule.
   Run it on the old code first: it must name the reported text.
   **A size test is not a position test.** *Trigger:* the defect is about how two
   things line up (a word on a logo's baseline, a label beside an icon). *Discrimination:* the first lockup guard
   checked only the font size, passed, and the header kept centering the word on the logo's box, so the
   logo text was still unaligned. *Action:* measure the relation itself in the browser: a zero-height marker inside the word for its
   baseline against the other element's edge, the font's own cap height (`measureText().actualBoundingBoxAscent`), after
   `document.fonts.ready`; prove the assumption it rests on (the logo's letters reach its bottom edge: 0 px, measured).
   **A guard on the reported symptom passes while the fix breaks a neighbour.** *Trigger:* you
   fix a layout defect (something sitting on something, a misplaced logo) and the new guard measures only that
   overlap. *Discrimination:* the new card layout passed all 118 browser tests (logo clear of the ring and tags) while
   the card's globe button had vanished and the logo was drawn too big: an `aspect-ratio` box stretched in one axis
   took its other side from it (a flex column's `flex:1` set the height, so the width came out 490px in a 413px card).
   Separately, a JS-placed element was measured before the web fonts loaded and passed at its pre-font spot. *Action:*
   (1) screenshot the real screen after every layout fix, even with every test green; (2) add a containment check
   beside the overlap check: every control and picture stays inside its card (`r.left >= card.left - 1 && r.right <=
   card.right + 1`); (3) measure after `document.fonts.ready` and two `requestAnimationFrame`s; (4) an `aspect-ratio`
   box that is stretched gets both sides set (`width:100%` with `align-self:stretch`), or loses the ratio.
   **A guard on a step's INPUT passes while its OUTPUT is ignored.** *Trigger:*
   the guard you write proves a step was DONE (a source read, a list gathered, a review run) for a step whose point
   is a decision about what it found. *Discrimination:* a check that every past document was read (a quote found in
   each) passed while the round it fed ignored all 15 lines the reading had listed: the list sat in a file no tool
   read. Proof of reading is not proof of acting: each finding needs a decision to
   use it, improve on it, or leave it out. *Action:* make each finding a record the guard reads, with
   a decision field (use / improve / leave out) and its evidence: for use or improve, words quoted from the OUTPUT
   and checked to be in it (so a later edit that drops them makes the decision stale and fails it); for leave out, a
   reason. Fail a finding with no decision, and an empty list with no reason. Run it on the output that slipped
   through first: it must fail there (15 ❌), then pass on the fix.
   **A guard that compares with the last version only misses what the USER'S edits dropped.** *Trigger:* the guard checks that something carried from one version to the next survives (links,
   proofs, names). *Discrimination:* a link check passed version 7 because it compared it with version 6 only;
   version 6, the user's own retyping, had already lost three links that versions 1 to 5 carried, so a one-step check read
   the loss as the user's choice. *Action:* compare with the union of EVERY earlier version, name where each item was last
   seen ("linked in V1–V5, gone since V6"), let only a recorded reason excuse a drop, and run it on the version that
   slipped through: it must fail there (3 ❌), then pass on the fix.
4. **Written down with its trigger** — the project CLAUDE.md entry says what the class is,
   how a future session detects it (a grep, a measurement), and where the guard lives.

Verify with a **measurement**, not a look: geometry (`getBoundingClientRect` centers equal),
a failing-then-passing test, a count that went to zero.

**Two programs that each work alone take over one shared file.** *Trigger:* a screen
shows one program's progress inside another's, a run "gets replaced", or you write to a fixed path that more than one
program or run can open (`/tmp/<app>.log`, a status file, one lock, one global variable); check with
`grep -rn '<the path>'` over every repo and script that could write it. *Discrimination:* each writer passes its own
test, because the test runs it alone; the defect needs two at once (a push emptied the progress file a backup was
still writing, so the backup's last steps showed in the push's card). One program reopening its OWN file is fine.
*Action:* (1) give each run its own file in one folder (`<app>.d/<run>.log`) and have the reader show every file,
never a lock that makes one wait; (2) keep reading the old path until every writer is moved, install the reader first,
then move ALL writers in the same change; (3) check the helpers too: a watcher that quit when "another run takes the
file" had been leaving the first run unguarded; (4) the guard replays the overlap line for line (A starts, B starts,
A goes on, B ends, A ends) and checks each one's steps, finish and place on screen; it must fail on the old code;
(5) prove what really happened from each program's own record (its log, the remote), never from the mixed-up screen.

**A check that passes only because of the AGENT'S shell.** *Trigger:* a test passes in the
agent's session and fails for the user or another tool, or it leaves files behind only sometimes; run
`env | grep -iE '^(PYTHON|NODE|CI|LANG|LC_)'` and compare with a plain terminal. *Discrimination:* the agent's shell had
`PYTHONDONTWRITEBYTECODE=1`, so a test for "no `__pycache__` left behind" could never fail there, while the same test run elsewhere
created the folder through its own `python3 -c` calls and then failed on every later run. The code under test was fine;
the test was the culprit. *Action:* (1) reproduce in a scratch copy with the variable removed (`env -u NAME …`), one
line per suspect, until exactly one leaves the file; (2) the test deletes that variable from the environment it hands
the code under test, and its own helper calls clean up after themselves (`python3 -B`); (3) run it both ways, then
break the code in a scratch copy and watch it fail.

**A decision inherited from an older repo is unguarded when its test can't run in the new one.**
*Trigger:* the repo was copied or grown from another, its `RECURRING.md`
carries the old repo's lines, and you are about to apply a general default (an accessibility norm, a library's
recommended setting) or fix a symptom. *Discrimination:* an older web app had decided to ignore the system's
Reduce Motion setting; the line was carried into the new repo's ledger, but its only test sat in the old browser suite,
which needs the old repo's data and had never run in the new one. A session then fixed a "not glowing" status dot by
obeying Reduce Motion, from habit, which reversed a decision already on record. *Action:* (1) grep the ledger for the topic BEFORE choosing the fix, even when
the fix looks like a standard default; (2) for each old-repo decision whose guard cannot run here, add a guard that
does (a source-scan unit test needs no data) and list the rest in the project CLAUDE.md, read
every session; (3) name the old suite that doesn't run as work to port.

**A "never do X" decision is guarded by a scan for X, everywhere X can come from.** *Trigger:* the first
fix of a repeat settled a rule of the form "never X" (never obey an OS setting, never call an API from the client) and
its guard checked the instances first reported. *Discrimination:* the first guard pressed three named animations and
passed for three weeks while a redesign, ported from mockups, brought the banned OS check back on four new ones; the
mockups themselves held 18 more. A guard on instances can't see new code. *Action:* a source-scan test that fails on
the banned shape across the whole source AND the folders code is copied from (mockups, templates, an older repo's
copy), with its failure message naming what to use instead; keep the instance test as a second guard.

**A guard that reads the agent's own REASON for the output, never the output, passes anything.**
*Trigger:* a repeat comes back although every guard passed, and those guards ask the AI to record a justification
per item (a quote, a reason, a call) and then check that the justification exists. *Discrimination:* five earlier
fixes each added such a guard for "the first draft reads as copied from the last project's"; each passed the sixth
draft, because the AI wrote the reasons: a carried-over sentence kept its wording and got a matching quote beside it.
Two more causes sat next to it: an older copy check excused text the repo itself had already released, and the
carry-over guards failed only what a draft DROPPED, so keeping an old sentence whole was the cheapest way to pass.
*Action:* (1) measure the output against what it could have been copied from (share of words in order against every
earlier project's text; 14 of 23 sentences were 60%+ the last project's) and fail on that number, with only the
user's own edit as an excuse; (2) list every existing guard that rewards the old behavior (fails a drop, excuses the
repo's own text) and say so in the report; (3) run the new measure on the output that slipped through first.
**A stand-in measure made pass/fail gets written to, not met.** *Trigger:* the new guard fails an output
for lacking a surface signal (the source's own phrases, a keyword count, a length). *Discrimination:* a rule "every
sentence shares two words in a row with the brief" was meant to catch sentences that answer nothing asked for; within
one draft it had bent four sentences into borrowed phrases, which made the text worse.
*Action:* a signal that only hints at the goal prints a warning for a human read and never blocks; block only on
what IS the defect (the copy share).

**A check called from each project's own copied script reaches only the copies made after it.**
*Trigger:* the guard you add runs from a script that every job or project keeps its own copy of (a per-job build or
round script), and a new one starts by copying an older one. *Discrimination:* in a job-application repo, five checks
each ran from the job's own round script, and the repo's notes told a new job to copy an older script that ran 3 of
the 5, so a new job's first draft could skip two checks until commit time. *Action:* put every check in ONE shared runner the scripts
call (one call for the check step, one that stops before anything is written); add a repo check that fails any script
still in use that doesn't call it, its message naming the script to copy; point the docs at that script; a new check
goes into the runner only, so every project gets it at once.

**A correction kept only as "copy this script" comes back with the script.** *Trigger:* the
project's notes answer an earlier correction by naming a file to copy ("a new job copies X's build script"), and you are
about to start from that file. *Discrimination:* two weeks earlier the user had said a second document should follow the
first one's design; the notes recorded the script made that day as the one to copy, but no rule, and that script itself
drew four options, the very thing the user had corrected. So the next project planned another round of options. A script that
already does only what the user asked for is a fine thing to copy. *Action:* (1) write the correction as a rule in its own
right, with the user's words, beside the pointer to the script; (2) open the named script and check it does what the rule
says; when it doesn't, point the notes at one that does; (3) the guard runs on the old script (it must fail) and the new
one (it must pass).

**A look guard that reads an empty page is not a guard.** *Trigger:* a browser test checks how
pages look (fonts, contrast, cards) on a made-up test copy of the data. *Discrimination:* the test data had no rows for
one list page, so "small labels are never in the heading font" passed on an empty page; the
first real rows showed names in a tiny heading font, a stray column header and an empty picture slot.
*Action:* give the test data at least a few rows for every page the look tests visit, and add rows whenever a page
turns out empty; the same data serves the review copy the user looks at.

**A fix whose test can't fail the way production fails is not a guard.** *Trigger:* a fix
depends on an outside resource being there later: a file in a scratchpad or worktree, a cache, a server, a page path
saved in a record. *Discrimination:* a fix that added pictures to a review page was tested against a fixture page that
never disappears, while 44 of 57 real pages were deleted with their scratchpads and worktrees before the weekend; the
test passed and the review went back to text. *Action:* the guard deletes (or breaks) the resource the way production
does, then checks the result still holds; when the resource is known to vanish, copy what you need at the moment it
exists, and make the fallback LOUD (a red line on the
card), never a quiet degrade.

**One new test file can send the whole suite to the REAL data.** *Trigger:* a repo's tests
point the app at a temp folder through an environment variable set at the top of ONE test file, and you add a test file
or run the suite; right after any full run, `git status --short` lists data files you never edited. *Discrimination:*
all tests can pass, or fail for odd reasons, while the real records are replaced by samples: test files load in
alphabetical order, and two files that sorted earlier imported the app first, so it had already picked the real folder.
*Action:* (1) check whether the live copy was hit too, before anything else; restore only the files the run changed;
(2) every test file loads the file that sets the folder BEFORE the app; (3) add one that sorts first (`test_00_…`),
stops the run when the app's folder is not the temp one, and fails for any file that loads the app first.

**Walk the fix through what the user will most likely do NEXT, not only the odd case.**
*Trigger:* your fix closes, deletes, hides or locks something after a user's action ("Forget it", archive, dismiss,
sign out). *Discrimination:* the guard replayed the rare failure and passed, but the ordinary next step (coming back
and choosing after all) would have hit a missing file; one question from the user exposed it. *Action:* before
reporting, list the two or three things they do next (come back, undo, do it again) and run each through the real path
in the same test; prefer marking a record as ignored over deleting it.

**A test fed a message shape you INVENTED is not a guard.** *Trigger:* the code under test
reads data another program produces (a daemon's WebSocket or HTTP JSON, a CLI's `--json`, a file another app
writes), and the test builds that data by hand. *Discrimination:* the tests sent `"device": ["id": "x"]` while
the real daemon sends `"device": "Living Room Speaker"`; every test passed, and in production every message read as
"paused", so the app's off switch took a route that did nothing. A shape copied from the producer's docs is better than a
guess and still second best. *Action:* capture one real sample from the running producer (`curl` its state route,
run the CLI) and use it as the fixture, or at least one fixture in that exact shape; name where it came from in a
comment; prove the guard fails on the old code before calling the fix done.
The same holds for a LAYOUT you never saw drawn: one test pinned a list's new
box shape exactly, passed, and pinned the very shape that overlapped on desktop; the harness had no pixels. When the
test can't see the screen, the guard encodes a shape a sibling element ALREADY draws right in the user's screenshots (name
it in the test's comment), never your new theory. Check the sibling has the same NEIGHBOURS too: a second
fix copied the header's − button ("a button placed directly in its row draws right"), but the header had nothing above it and also
overflowed, hidden by the band's scroll; a third report showed the real rule (lines of buttons need a blank line
between in that toolkit). Before copying, read the screenshot for the sibling's edges, not only its middle.
- **A "does this file exist" check runs in a fresh checkout too.** *Trigger:* a pre-commit or CI check
  fails when a linked or listed file is missing. *Discrimination:* it passes where the file was made and fails in every
  new worktree or clone, because git ignores that file on purpose (private details, build output); the message reads like
  a dead link, and it blocks every commit from there. *Action:* before calling a file missing, ask
  `git check-ignore -q <path>`; an ignored file counts when the checkout the link opens has it. Test three cases:
  ignored and present there (pass), ignored and nowhere (fail), an ordinary missing file (fail).
- **Cross-boundary schema parity guard:** When one layer (e.g., Swift/TS UI) serializes shared JSON or IPC payloads read by another layer (e.g., Python/Node CLI), unit tests that construct their own hand-typed fixture dicts in the consumer will keep passing even while production falls back silently to defaults due to a mismatched field name (e.g., `"playlists"` vs `"order"`). The guard must assert key parity directly against the producer's serializer or parse a real sample produced by the upstream component.

**A rule about what the AI's replies SAY: delete the template, and guard where running sessions are reached.** *Trigger:* the repeat is a line or phrase in the agent's chat replies that an instruction file asked for (a
template sentence in CLAUDE.md, an output style, a skill). *Discrimination:* the first fix added an exception under the
template ("skip it when the reply already lists the files"); a session that had loaded the file earlier never saw the
exception, and even with it a ready-made sentence gets pasted by habit. Instruction files and the hook LIST load at
session start; a registered hook SCRIPT is read fresh on every run. *Action:* (1) remove the template outright instead
of adding a condition; (2) put the check inside an already-registered Stop hook script, with the real flagged lines as
fixtures and a quoted mention of the line allowed, so it bites in running sessions too; (3) log it in
`~/.claude/RECURRING.md`, the ledger for the AI's own replies and rules.

**A second report the SAME day means the first fix covered instances, not the class: load-test it the way
production loads it.** *Trigger:* you fixed a hang, freeze or race by moving the
named callers (two bridge calls off the main thread), and the same symptom comes back. *Discrimination:* the first fix
held for the calls it moved, but the cause was a shared resource (the dispatch pool) every caller drew on; a name-list
source scan missed a third caller reached through a shared object's method. A clean normal run proves nothing for a
load-dependent bug. *Action:* reproduce under the real load (a burst of requests while the store change reloads every
window), `sample` the stuck process and COUNT threads (100+ waiting = pool starvation, not one bad call), fix the
shared mechanism, and add a runtime guard that recreates the load; keep any source scan only as a second guard.

**Run the new guard on the OLD code before trusting a fix for an intermittent failure.** *Trigger:* a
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

**"Works sporadically" = the result depends on what came BEFORE: replay pairs, and log what drops the state.**
*Trigger:* the report says a feature works for item 1 and not for item 2, or "sometimes". *Discrimination:* every check
of the first fix opened ONE item and passed; the failure needed a longer item shown just before it, so more runs of
the same check prove nothing. A failure under load is the section above. *Action:* (1) copy the app's source to the
scratchpad and make every place that can drop the state log its reason with a time; (2) open the reported items back
and forth 20 times and count (10 of 22 failed, all with one reason); (3) after the fix, try each OTHER input that reaches
the same drop (a scroll, a press, a key, late content) at several moments: that found a second door, 26 of 34; (4)
keep that copy of the old code to run the new guard on.

**A fix that did not hold means your model of the bug is wrong: reproduce it where the user sees it
before writing another fix.** First prove the app the user ran is your build: another worktree session can reinstall a one-copy app over yours
minutes later (compare the installed app's build stamp or timestamp with your build before trusting any result). *Trigger:* a repeat report right after a fix you had
"verified". *Discrimination:* the forward To-field cursor got three fixes in one day (Tab order, an
inert frame, an activation repair), each passing a headless probe that could not show the symptom at
all (an inactive window draws no caret); a log of focus events could not either. *Action:* stop
theorizing; reproduce the exact symptom yourself in the user's real environment (the installed app, the
active window; ask in chat when that needs the user's screen) and confirm the reproduction is valid; then
bisect with ONE diagnostic build whose suspects are runtime switches, and ship only the change that
flips the measured symptom. Delete the diagnostics and any logging that did not help afterwards.

## 3. Report

First line of the reply: **`🔁 Second report of <symptom> — permanent fix`** (third, fourth…
as counted). Then, briefly: why it kept recurring (the real cause), what now makes it
impossible (the producer + the guard), and the measurement.

**A gap the fix leaves open carries its fix in the same breath.** *Trigger:* your report names
something still wrong after the fix ("one gap remains", "still possible", "except when …"). *Discrimination:* a report that ends "⚠️ One gap remains: … the card can still get stuck" with no fix states a
problem without a solution; a problem worth stating is worth a proposed fix, said briefly.
*Action:* small and safe → fix it before replying and report it as fixed; otherwise one line `❌ Not fixed: <what goes
wrong>`, then your fix in one or two lines, then the question (both options
named, a short table, answer words = column names). A fix that needs the user's OK first (a background watcher, a privacy
setting) is still named, never left out.

Tell the user where the written rule from the checklist was saved (file name and path) and what it now does, in
plain words; never as Trigger / Discrimination / Action labels.

## 4. Ledger — after EVERY defect fix, repeat or not

`RECURRING.md` at the repo root (committed, so every worktree sees it). Create it on the first
fix. A defect in how the AI's replies read or how its rules behave has no project repo: its ledger is
`~/.claude/RECURRING.md`. One line per defect, newest at the top of its section; update the count when a known
symptom returns:

```
MM-DD-YY · <symptom keywords, the words the user would use> · <Nth> report · cause: <one phrase> · fix: <what> · twins: <each place with the same shape and what was done, or "none (<why>)"> · guard: <test / check, or "none (<why no test can run>)">
```

- Symptom words are for FUTURE GREPS — write the words the user uses ("misaligned", "cut off",
  "nothing happens"), plus the component name.
- A first-time fix still gets a line (`1st report`) — that line is what turns the next mention
  into a detected repeat. A bare `guard: none` no longer passes: name why no test can run.
- A line with `guard: none` whose count reaches 2 is the ledger telling you step 2 is due.

