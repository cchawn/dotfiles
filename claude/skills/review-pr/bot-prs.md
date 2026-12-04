# Reviewing bot PRs

Read this when the PR's author is a bot or automation (Dependabot, Renovate, release automation, auto-revert bots). This is the fast lane: the rest of the skill still runs, and these rules decide how deep to go.

## Is it a bot PR at all

- Identify the bot by author login and branch, then read the files and commits, not the title.
- A commit pushed by a person, or a file beyond the manifest, lockfile and the bot's known output, makes it a normal PR: full checklist, full tiering. A bot login can hide human commits.
- A title that promises more than the diff (says "upgrade X", changes only a lockfile) is a finding: ask for the title to match the change.

## How deep to go

- Lockfile-only bumps of dev dependencies with green CI need nothing further.
- A grouped update hides majors in the table of versions. Read the table, not the title. For a major, grep the repo for what the package exposes and what the release removed, and name the call sites.
- A transport, auth or crypto library is not fast lane even as a patch: it fails at runtime on a path CI doesn't run. Ask which test or sandbox exercises the connection.
- Check the lockfile holds one resolved copy of the bumped package, not the old one left beside the fixed one.
- An override or resolution that forces a version on parents which declared a range needs a reason and a removal condition, and is a 🔴 when it crosses a major without a note.
- An auto-revert PR: read the failed build, not the diff. The next bump often fixes what the revert undoes, so say what the build shows before asking for anything.
- A scanner finding closed by silencing the scanner (an ignore entry, a widened exclusion) is a 🔴.
