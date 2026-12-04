# Lenses

Lenses add repo- or area-specific rules on top of [review-checklist.md](review-checklist.md). Each lens is one file in `local/lenses/` (gitignored, like `local/config.md`, so work specifics stay out of the tracked skill), named for what it reviews, and listed in `local/config.md` with the paths it covers.

## Applying them

- Apply every lens whose paths match the diff, not just the first match. The base checklist applies too.
- When two lenses tier the same finding differently, use the stricter tier and name the lens in the report. Report the finding once.
- A lens may raise an unconfirmed claim to 🔴 only where it says so; otherwise step 7's 🟠 default stands.
- Say in the report which lenses applied, and which changed paths had none.

## Writing one

- Model it on review-checklist.md: **What to look for** with the blocking cases marked, a **Don't flag** list for what a repo tool, bot or convention already owns, and a **Verify** section with the commands that prove the findings.
- Write it from evidence: merged and reverted PRs in that area, and what reviewers actually raised. Cite the PRs. A rule with no example behind it doesn't belong in a lens.
- Name paths exactly as the diff shows them.
- Add it to `local/config.md`; nothing in the tracked skill needs to change.
