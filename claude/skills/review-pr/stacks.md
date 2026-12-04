# Reviewing a PR in a stack

Read this when the PR's base isn't the default branch. A PR in a stack is judged as part of the stack, not alone, but findings stay on this PR's own diff.

1. **Map the stack.** Walk `baseRefName` up to the default branch with `gh pr view`, and note each parent PR's number, state (open, merged, closed, force-pushed), CI and review state. Name this PR's position (k of n) and the merge order: what must merge first.
2. **Compare pins and versions with the default branch.** List every pin, version and shared key the diff writes or reads: Dockerfile `FROM` and `ARG`, tool version files and locks, action refs, chart versions, `Chart.lock`. Compare each with `git show "origin/<default branch>:<path>"`. The stack's base can predate a change on the default branch, so a pin the diff relies on may have moved since. A pin in the stack that diverges from the default branch's is a 🔴.
3. **Check contracts across the stack.** For each symbol, route, config key, schema field, image tag or pin this diff changes or relies on, grep the sibling PRs' diffs (`gh pr diff <n>`, for those names only) for a PR that changes or removes it. A contract one PR changes and another uses is a finding on whichever lands second.
4. **Flag overlap above.** A PR higher in the stack that reverts, renames or duplicates something here is a finding.
5. **Read CI in context.** CI on a stacked head ran against its base, not the default branch. Say so in the report, and don't count it as evidence for the default branch.

Add one **Stack** line to the report: position k of n, merge order, cross-PR findings (or "none found").
