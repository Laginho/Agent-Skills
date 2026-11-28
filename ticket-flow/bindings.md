# Bindings block for a repo without one

Ask for the two values, write the block where it belongs, then get on with the
work. Do not copy this skill into the repo — one copy of the standard is the point.

    ## Bindings do fluxo (skill `ticket-flow`)

    - Gate: `<command that runs typecheck + lint + tests>`
    - Base branch: `<name>`
    - Test files: `<regex>`
    - Risk paths: `<regex>` (optional: changed files that hold the ticket for the human)
    - Review repair: `<regex>` (optional: path regex for files stage 3 may repair directly before handing to a fresh stage 3)
    - Sync gate: `<command>` (optional: a fuller gate the foreman runs once per session, at the sync)
    - PR gate: `<command>` (optional: a fuller gate `pr-review-loop` runs once per PR, before approval)

Models are not a repo binding: the lineups are global, in `sweatshop/lineups.md`,
and the driver refuses a `Models` line in a repo's block. The lineup's reviewer has
to be enough for any ticket; the more expensive reviewer is kept for the
`Review: human` PR and for pre-release audits.

`Test files:` is optional: a regex for test fixtures kept beside production code,
which a test-only commit may touch. The usual test paths need no line.

`Risk paths:` is optional: a regex for the files where a bug costs the most
(user data, correctness core, the gate itself, deploy). A ticket whose diff
touches one gets `Review: human` from stage 3 (`stage3.md`).

`Review repair:` is optional: a path regex enabling stage 3 to execute at most
one bounded, deterministic `Verdict: Repair` per ticket (with test-first
commits and fresh gate evidence) and hand it off to a fresh stage 3 instead of
reopening to stage 2 (`stage3.md`). Absent, stage 3 cannot hand off `to-review`.

Tracker paths and ticket shape do **not** go in this block. They are already in
`docs/agents/issue-tracker.md`.
