# AGENTS.md - ajudith-landing


Read `rafengenharia/dotnet-sdd-skills` `docs/sdd-flow.md` first: it is the flow this repo follows, agreed with the owner
on 2026-12-29. This file is the short version for this repo.


## Before writing code


1. The task arrives with the skill excerpt (for anything visual, the Angular/UX standard or its successor) and the
   acceptance criteria. If it does not, ask for them.
2. Write the four pre-code items in `gate-evidence/pre-code.md`:
   - the data contract: which content is static, which is fetched, from where, and what a missing value shows;
   - the states: loading, empty, error, full, and the mobile width that matters;
   - which test proves each rule, by name;
   - what done looks like on screen, in one sentence.


## While writing


Render the page locally and look at it at 390px and at desktop width before committing. A page nobody rendered is not
finished.


## Before a merge


- the page renders with no console error and no broken link;
- contrast checked per theme, labels not placeholders, focus visible;
- the skills pass for the commit in `gate-evidence/skills-pass.md`;
- a smoke test of the page's main path on the deployed URL.


## Never


- a real customer's data, e-mail address or phone number in the page or in a screenshot;
- a claim on the page (price, availability, integration) the product cannot back today;
- a merge to `main` without the owner's approval.
## The eight working rules (owner, 2026-12-29)

1. Triple check only for new scope or high risk; a correction inside an approved scope goes straight in, with its test.
2. A task arrives complete: skill excerpt, data contract, one example, acceptance criteria, and the commands to run.
3. One blocking check command per repo - `bash tools/skills-gate.sh` plus this repo's test command. That is the CI while
   Actions is off; no other green counts.
4. A slice is up to 2 hours, 400 changed lines, 3 files; at most two slices in review per repo.
5. Every slice has a named reviewer; a small slice gets an answer within 30 minutes; the author never approves their own.
6. A defect that escapes: revert first, then block new slices in that repo until the cause is fixed and a test proves it.
7. Every screen change carries an integration test against the real contract, not a mock of it.
8. Measure per slice: time spent, first-pass approval, escaped defects. A pace claim without them is a guess.
