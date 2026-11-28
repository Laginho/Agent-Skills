# Stage 3: review and merge

Read with `SKILL.md`, the loop's owner. These are the rules stage 3 works under. A fix stage 3
writes itself follows stage 2's red-green proof (`stage2.md`).

**Stage 3 reviews against the written contract, every finding in one pass.**
A reopen is earned by one of three things: a numbered criterion the code does
not meet, a Primary-files or test-first rule broken (under the driver a script checks the
test/production split of stage 2's commits; otherwise read each commit's `git diff --stat`), or a regression — the
change broke something that worked before it. A requirement the criteria do not
state is none of these, however sensible: it becomes a `CLEAN-*` ticket (shape in `ticket-shape.md`) and the
review approves on the criteria as written. Stage 3 never rewrites a criterion's
text; only stage 1 does. Read the whole diff before writing the verdict. In the first review block,
record the affected callers, failure paths and cross-feature interactions examined,
and any not examined; the numbered criterion verdicts remain the acceptance record.
List every finding in that verdict. A re-review checks the ❌ items and the diff since the last
review; a new finding in code the previous pass already read is named as that
pass's miss. When re-reviewing after `Verdict: Repair`, check every ❌ in
`Repair plan:` and the diff `plan..HEAD` against the ticket's numbered criteria
(not the prior reviewer's wording); any diff outside `Repair plan:` is a finding
against the repair, and read each commit's `git diff --stat` (an interrupted
repair's earlier commits sit behind the last stage start). A post-repair review
may `Approve`, `Needs your call`, or `Reopen`, never `Repair`.

**Every confirmed unresolved finding has an open destination or an explicitly
accepted deferral.** On an open ticket it goes under `## Comments`; on a closed
ticket, create/link an open follow-up or record who accepted deferral, why and
integration/release impact. A comment on a closed ticket alone is not scheduled
work. Link the original ticket for history. Only stage 1 moves a comment into the body, and
when it does it adds the file to Primary files and a numbered criterion.

**Small fix, Repair, or back to stage 2.**
- *Small fix (merges without a second review):* comments, renames touching no
  tests, stale docs/ADRs, `## Comments` order, and notation tweaks with no
  numbered criterion at stake. Any fix that flips a numbered criterion from ❌
  to ✅ (a finding that would otherwise earn `Reopen`) is never a small fix: it
  is a `Repair` or a `Reopen`.
- *Repair (stage 3 fixes and hands to a fresh stage 3):* allowed only when **all**
  of these hold (otherwise `Reopen`):
  1. Repo bindings carry `Review repair: <path regex>` and the ticket has no prior
     `Verdict: Repair` (at most one Repair per ticket).
  2. Every ❌ cites a numbered criterion and has a one-line planned fix written
     before editing — no proxy question, no contract change, no open-ended
     re-authoring.
  3. Changes stay inside Primary files, outside Risk paths, and every file outside
     the tracker and test files matches `Review repair:`.
  4. All ❌ or none, within at most two criteria or one mechanical defect class,
     with ~100 changed lines outside tracker/inventory as a sanity ceiling.
  Commit protocol on the ticket branch, **without rebasing**:
  1. Ticket-only commit: `Stage: reviewing` and a `Repair plan:` block listing
     each ❌ (criterion + planned fix), with no `Verdict:` line yet.
  2. Alternating test-only (red or mutation proof) and production-only commits.
  3. Run `gate-evidence.ps1` once in the foreground.
  4. Ticket-only handoff commit: `Verdict: Repair — <what fell>`,
     `reparado em <sha>` per finding, `Gate evidence:` on its own line, and
     `Stage: to-review`.
  If the ceiling breaks or the gate stays red, convert the same block to
  `Verdict: Reopen` (`Stage: to-implement`), preserving and describing the
  commits. **Whoever authored or resumed a Repair never approves it** — finish
  as `Verdict: Repair` (`Stage: to-review`) or convert to `Verdict: Reopen`.
- *Reopen:* everything else returns to stage 2. Meaningful production behavior
  authored during review without the `Review repair:` path still needs a fresh
  independent review of the added diff before approval; record author,
  independent reviewer, examined diff and verdict in Resolution.

**Documentation the change made stale is a small fix wherever it lives.** A
comment, an ADR or a design note that now describes the old mechanism changes no
behaviour and needs no test: stage 3 corrects it in its own fix commit instead of
opening a `CLEAN-*` ticket.

**Reopening.** A review that knocks down a closed ticket sets
`Stage: to-implement`, marks which criterion fell (❌ with the reason), removes the
ledger line, and appends a review block saying what is left. The block's
verdict line is `Verdict: Reopen — <what fell>`: the driver counts those lines.

## Closing

Stage 3 closes by appending a `#### Resolution (YYYY-MM-DD)` block to the ticket —
decision, files, red-green proof, gate output — and adding the ledger line, in the
same commit as `Stage: done`.

The review's **verdict** is one line, and it is the first line of the Resolution
block: `Verdict: Approve`, or `Verdict: Needs your call: <one sentence why>`
(an unclosed review block uses `Verdict: Reopen — <what fell>` or
`Verdict: Repair — <what fell>`).
The findings follow. "Needs your call" is for anything the reviewer is not
confident about, including a small fix it made itself that it would rather have
a human glance at. A wrong "Approve" costs more than a held ticket.

**Risk paths raise `Review:`.** When the bindings have a `Risk paths:` regex,
match it against the ticket's changed files (`git diff --name-only <base>...<ticket branch>`,
review fixes included). Any match: set `Review: human` in the closing commit and
put `Risk path: <matching files>` right under the verdict line. No match leaves
`Review:` as stage 1 wrote it; stage 3 never lowers a `human`.

**Delivery disclosures.** Before closing, record `Acceptance: passed | <evidence link>`,
`Acceptance: pending | <what remains and evidence>`, or `Acceptance: unknown`.
This describes product acceptance; `Verdict: Approve` describes the ticket's
implementation.

For each contract change, pending product check or unresolved known defect use
one line: `Disclosure: decision|pending|deferred | none|integration|release|unknown | <evidence link and explanation>`.
Choose one value per column. `integration` requires resolving the item before
integration; `release` may permit session integration but remains a release
condition. Link a decision/review or open follow-up ticket.

Merge depends on the loop's base:

**Into a session branch** (a `sweatshop/*` is open):

1. Rebase the ticket branch onto the session. Verify gate evidence for that code;
   reuse the green run if no production changed during rebase or review.
2. A conflict inside the ticket's Primary files: resolve it. Outside them:
   `Stage: blocked` with the conflict under `## Comments`, commit, stop.
3. `git checkout <session>; git merge --no-ff <ticket branch>`, then the
   Resolution block, the ledger line and `Stage: done` in one commit on the
   session. No PR, no push: the driver pushes and opens the session PR when the
   run stops, every verdict in its body.

**Into the bindings' base** (no session), always through a PR:

1. Rebase onto the base; verify gate evidence, push, `gh pr create`.
2. Post the review as one PR comment, verdict first.
3. `Review: agent` and the verdict is `Approve`: wait for CI
   (`gh pr checks --watch`), then `gh pr merge --merge --delete-branch`, pull the
   base branch, set `done` there with the ledger line. Never squash.
4. `Review: human`, or the verdict is `Needs your call`: set `to-merge`, leave
   the PR open, stop.
