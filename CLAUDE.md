# tableau-codegen: rules for AI agents and humans

Write Tableau dashboards as code: a spec compiles to a `.twb` that opens in Tableau Desktop.
Target: Tableau Desktop 2026.2.1, which writes `version='18.1'` + a feature-flag manifest.
Read `README.md` (spec + layout), `ROADMAP.md` (scope) and `docs/FORMAT.md` (verified format facts)
before changing the compiler.

## Current status (keep this short; history lives in `ROADMAP.md` → Done)

- **Next: M1 Filters part 3, the rest** (exclude, numeric/date ranges, top-N; see `ROADMAP.md`);
  each piece needs a Desktop reference first. Single string values are done.
- **Waiting on a Desktop reference:** none requested yet (the human builds these; see
  `references/README.md`).
- The human uses Tableau Desktop 2026.2.1 on macOS, Python 3.9, Snowflake with browser SSO.

**Evidence keys** (REF-SF, REF-FILTERS, OPEN-M2, ...) appear across these docs. `REF-x` = a workbook
saved by Desktop, `OPEN-x` = the human opened our output in Desktop, `OBS` = a recorded observation.
All are defined, with where the file lives, at the top of `docs/FORMAT.md`. Most are in `private/`
(maintainer only).

## Workflow (mandatory)

0. **Fast lane: docs-only changes go straight to `main`.** If every file touched is Markdown outside
   `.claude/` and `.github/` (status updates, recording an `OPEN-x`/`OBS`, roadmap edits, typos),
   commit on `main` and push; steps 1–6 don't apply. The hooks enforce the file rule and still run
   the tests and leak check; CI runs on the push. Not for: new `REF-x` facts or changes to the rules
   in this file (Workflow, Evidence rule, Scope, Data hygiene), which need a PR; or docs owed by a
   code change, which belong in that change's PR.
   - **AI agents get a fast-lane review before pushing.** The human's own docs pushes skip it.
     a. Run `git fetch origin`, then `git pull --rebase`. Make the change as **one** commit on
        `main`, leave the working tree clean, and don't push.
     b. Run a **fresh** `pr-reviewer` in fast-lane mode (Workflow step 5's fallback applies if the
        agent type isn't registered). Pass it the human's own words verbatim for any `OPEN-x`/`OBS`.
     c. On `FAST-LANE: APPROVE` it reports the commit's tree hash. Amend only the message:
        `git commit --amend --only --no-edit --trailer "Fast-lane-review: APPROVE tree <hash>"`.
        Check that `git rev-parse main^{tree}` still prints that hash, then push.
     d. A rejected push, a rebase, or any edit after the approval means a **new** review. Never
        push a denied change or a tree the reviewer didn't approve.
     e. On `FAST-LANE: DENY`, either fix the problem and ask a new reviewer, or move the commit to
        a branch (`git branch chore/<slug>`, then `git reset --keep origin/main`) and follow
        Workflow steps 1–6.
     f. Nothing enforces the trailer, so it's a record, not proof. If an agent pushed without an
        approval, it tells the human, gets a fast-lane review of each pushed commit after the fact,
        then fixes forward or reverts.
1. **Otherwise, never commit to `main`.** Branch per change: `feat/<roadmap-id>-<slug>`, `fix/<slug>`,
   `chore/<slug>` (`chore/` for tooling).
2. **One roadmap item per PR.** Name the item from `ROADMAP.md` in the PR. Unrelated refactors,
   "while I was here" changes, and features not on the roadmap go in a separate PR or nowhere.
3. **Update the docs in the same PR** as the change it describes:
   - "Current status" above, if the next step or open reference requests change;
   - `ROADMAP.md` → Done, for a finished item (one line, with the PR number);
   - `docs/FORMAT.md`: new facts with their evidence keys, and anything a Desktop open has since
     verified;
   - `README.md`, when the spec changes.

   Docs work on its own goes through the fast lane (step 0), but never as a follow-up to a change
   that skipped this step.
4. **Check, then open the PR.**
   - Run `python3 -m unittest discover tests` and `python3 scripts/check_leaks.py --require-denylist`.
     Both must pass.
   - Outside contributors have no `private/denylist.txt`, so `--require-denylist` (and the pre-commit
     hook, which runs it) exits 2 ("NOT VERIFIED"). Don't enable the hooks; run the tests and
     `python3 scripts/check_leaks.py` (generic rules) by hand, and say so in the PR. The maintainer's
     review runs the full check.
   - Open the PR with the template filled in. CI must be green.
5. **Independent review.** Run the `pr-reviewer` agent on the PR (fresh context, not a fork of the
   authoring session). If the session didn't start in this repo, the agent type isn't registered:
   spawn a fresh general-purpose agent told to follow `.claude/agents/pr-reviewer.md` for PR #n.
   - It posts `VERDICT: APPROVE` or `VERDICT: CHANGES REQUESTED` as a PR comment. Link that comment
     in the template's Review section.
   - Verify each blocking item yourself, fix it, push, wait for green CI, and re-review with a
     **new** fresh agent until approved.
6. **The authoring agent squash-merges** when all of these hold:
   - the latest fresh `pr-reviewer` verdict is `VERDICT: APPROVE`, and no commit was pushed after
     that comment (any later push means a new review first);
   - `gh pr checks <n>` shows every check passing (nothing enforces this on GitHub's side);
   - if the PR changes generated XML, **or** the reviewer lists a human check before merge: the
     human has said, in their own words, that the check passed (for XML, that the generated
     workbook opened in Tableau Desktop and looked right). Quote their words in a PR comment. Don't
     merge on a guess or on silence.

   Merge with `gh pr merge <n> --squash --delete-branch`, after checking `gh api user --jq .login`
   prints `calreed-prof`. Never use `--admin`. Then record any Desktop open as an `OPEN-x` in
   `docs/FORMAT.md` through the fast lane (step 0). The human can still merge themselves, or say
   "hold" on any PR.

## Evidence rule (no guessing the file format)

Tableau's real format is only partly documented, and the published XSD doesn't match Desktop.
- Every change to what the compiler emits must be backed by a workbook **saved by Tableau Desktop**
  under `references/<feature>/` (or `private/references/` if it holds company data, then
  summarised in the PR), plus a test that checks the generated XML against it.
- Do not invent element names, attributes or enum values. If no reference shows it, get one:
  ask the human to build the smallest example in Desktop, following `references/README.md`.
- PR descriptions say what was verified and how; "should work" is not evidence.

## Scope guardrails

- Stdlib-only Python, compatible with 3.9. New dependencies need a roadmap item that says why.
- Keep the spec small and declarative. A spec key is added only when a real dashboard needs it.
- Prefer clear spec errors (`SpecError`) over silently emitting XML Tableau may reject.

## Data hygiene

- Real company workbooks, specs and connection details live only in `private/` (git-ignored).
- Committed examples use placeholders (`your_account.snowflakecomputing.com`, `YOUR_WAREHOUSE`).
- New Desktop references: follow `references/README.md` (Save As into a new folder, `clean`, a
  `spec.json`, `lock`, `check`). Replace server, username, database, schema and table names before
  committing.
- `scripts/check_leaks.py` must pass. CI checks generic rules only (it has no company denylist);
  the pre-commit hook and the reviewer also check `private/denylist.txt` via `--require-denylist`.
- Maintainer setup: this is the human's personal GitHub repo (owner `calreed-prof`). The `gh` CLI has more than one
  account signed in: before any push, check `gh api user --jq .login` prints `calreed-prof`
  (switch with `gh auth switch`).
- The git hooks are local and opt-in (`git config core.hooksPath githooks`) and can be bypassed with
  `--no-verify`; never bypass them. GitHub can't enforce review on this plan, so the rules rely on discipline.

## Commands

```bash
python3 -m tabgen build <spec.json> [-o out.twb] [--open]
python3 -m tabgen introspect <existing.twb>     # connections/columns/calcs -> spec JSON
python3 -m unittest discover tests
python3 scripts/check_leaks.py --require-denylist
python3 scripts/refdiff.py clean <desktop-saved.twb>   # strip fingerprints/thumbnails
python3 scripts/refdiff.py diff <reference.twb> <generated.twb>
python3 scripts/refdiff.py check <reference-dir>        # claimed XML vs Desktop (tests run it too)
python3 scripts/refdiff.py lock <reference-dir>         # read-only + SHA-256 in LOCK.json
git config core.hooksPath githooks              # once per clone
```
