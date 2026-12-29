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
