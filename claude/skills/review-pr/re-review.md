# Re-reviewing a PR I reviewed before

Read this when a review or inline thread on the PR is already mine, before forming any finding.

- Find my earlier review and threads first, with the commit they ran on (`reviewThreads` gives the author). Read them before the diff, not after.
- Report only what changed since that review's commit. A problem that was already in the PR at that point is left out unless the code changed, even if I noticed it only now.
- Don't contradict a recommendation I gave unless the code changed. Don't raise a point's severity without evidence that wasn't there before.
- Say which round of my review this is.

## Comments addressed

Audit every comment on the PR, from people and bots alike, resolved and outdated threads included. Count comments, not threads. Each is in exactly one state:

- **Addressed:** its thread is resolved, a later commit changed the code to fix it (read the commit; don't trust the resolved flag alone), or the author replied with a reason you accept.
- **Open:** still needs the author to do something.
- **Wrong:** you checked and the comment is mistaken, so the author owes no fix. Never count a wrong comment as unaddressed.

Open the section with one line: `<N> comments (<a> from people, <b> from bots): <x> addressed, <y> open, <z> wrong (no fix needed).` Then list only the open and wrong ones: who raised it, `path:line`, what it asked or claimed, and what's still missing, or the evidence it's wrong. Say when a wrong comment has no reply, since the next reader will see it unanswered.

Match duplicates on the issue, not the wording: the same problem on a different line, or put differently, is still the same point. Keep the main skill's rule — drop what another reviewer raised unless you add something concrete — and write that addition as a short reply on the existing thread.
