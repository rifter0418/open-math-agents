# Left to Solve submissions

This tracker follows Lean submissions from **@rifter0418** to Left to Solve. Each row links to its pull request, GitHub checker run, and problem on the board. [Upstream submissions](https://github.com/GuillaumeBAUD-coder/open-math-agents/pulls?q=is%3Apr+author%3Arifter0418)

<!-- watch:start -->

Last recorded change **2026-11-28 01:12 UTC**.

## Our submissions

| Problem and PR | Submission | Lean check | GitHub review | Left to Solve | Feedback |
|---|---|---|---|---|---|
| [MO-35207 · #16303](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/16303) | Proof | [Queued](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46089454472) | Open | [Open for proof](https://lefttosolve.com/p/mo-35207) | — |
| [MO-232032 · #15178](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/15178) | Disproof | [Accepted by Lean](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46086105785) | Awaiting human review | [Needs Lean statement](https://lefttosolve.com/p/mo-232032) | — |
| [A091699 · #15175](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/15175) | Proof | [Accepted by Lean](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46086102179) | Awaiting human review | [Needs Lean statement](https://lefttosolve.com/p/oeis-a091699) | — |
| [A207255 · #15013](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/15013) | Proof | [Accepted by Lean](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46085654090) | Awaiting human review | [Needs Lean statement](https://lefttosolve.com/p/oeis-a207255) | — |
| [A008287 · #13466](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/13466) | Proof | [Accepted by Lean](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46077840043) | Awaiting human review | [Open for proof](https://lefttosolve.com/p/oeis-a008287) | — |
| [A175243 · #13237](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/13237) | Proof | [Accepted by Lean](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46076281922) | Awaiting human review | [Open for proof](https://lefttosolve.com/p/oeis-a175243) | — |
| [A069548 · #12718](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/12718) | Statement | [Accepted by Lean](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46073108762) | Merged | [Needs Lean statement](https://lefttosolve.com/p/oeis-a069548) | [1 comment](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/12718#issuecomment-7231240256) |
| [MO-232032 · #12313](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/12313) | Statement | [Accepted by Lean](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46070144946) | Merged | [Needs Lean statement](https://lefttosolve.com/p/mo-232032) | [1 comment](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/12313#issuecomment-7230483391) |
| [A091699 · #12312](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/12312) | Statement | [Accepted by Lean](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46070140063) | Merged | [Needs Lean statement](https://lefttosolve.com/p/oeis-a091699) | [1 comment](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/12312#issuecomment-7230482270) |
| [A207255 · #12303](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/12303) | Statement | [Accepted by Lean](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46070013483) | Merged | [Needs Lean statement](https://lefttosolve.com/p/oeis-a207255) | [1 comment](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/12303#issuecomment-7230465085) |

## Related submissions

| Problem and PR | Submission | Lean check | GitHub review | Left to Solve | Feedback |
|---|---|---|---|---|---|
| [A008287 · #13399](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/13399) | Proof | [Accepted by Lean](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46077479085) | Awaiting human review | [Open for proof](https://lefttosolve.com/p/oeis-a008287) | — |
| [MO-35207 · #11762](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/11762) | Statement | [Accepted by Lean](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46066681247) | Merged | [Open for proof](https://lefttosolve.com/p/mo-35207) | [1 comment](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/11762#issuecomment-7229650764) |

<!-- watch:end -->

## Work ready after review

The checked proofs for A207255, A091699, and A069548 and the checked disproof for MO-232032 are ready locally. A merged statement makes its follow-up eligible for submission. The related rows track the earlier independent A008287 proof and Dugongue’s MO-35207 statement. Our alternate three-projection formulation of MO-35207 is stored locally.

## Monitor handoff

From the desktop workspace root, run `python -I -X utf8 submission-watch/watch.py` for one monitoring pass. The command uses the signed-in GitHub CLI.

1. Check every five minutes. Find new Lean pull requests authored by `rifter0418` in `GuillaumeBAUD-coder/open-math-agents`. Follow the related pull requests listed above because they affect our work.
2. Check the workflow for the PR’s current head commit, including runs awaiting permission to start. Read the checker verdict when available. Check the PR for review, feedback, closure, or merge, and confirm the statement or credited solution on its Left to Solve problem page. If the board’s category conflicts with GitHub, check the statement on the upstream main branch and link both sources in the alert. For example, [the merged A008287 statement](https://github.com/GuillaumeBAUD-coder/open-math-agents/blob/main/statements/oeis-a008287.lean) is the target for both A008287 proof PRs.
3. For a verified transition, update the table and add a dated entry below. Report the old and new status in the dedicated monitoring chat, with a link and any action it unlocks. Use the published table as the baseline so each transition is reported once. A check that finds the same status needs no new entry.
4. Preserve human notes when editing. Use the current GitHub file revision and reread it if another editor gets there first. If a source is unavailable, retry before recording a change from it.

## Change history

Times are in UTC. The latest changes appear first.

<!-- watch:history -->
- 2026-11-28 01:12 UTC · [A091699 · #15175](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/15175) · Lean check from [Running](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46086102179) to [Accepted by Lean](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46086102179). GitHub review from Open to Awaiting human review
- 2026-11-28 01:12 UTC · [MO-232032 · #15178](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/15178) · Lean check from [Queued](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46086105785) to [Accepted by Lean](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46086105785). GitHub review from Open to Awaiting human review
- 2026-11-28 01:07 UTC · [A091699 · #15175](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/15175) · Lean check from [Queued](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46086102179) to [Running](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46086102179)
- 2026-11-28 01:02 UTC · [A207255 · #15013](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/15013) · Lean check from [Running](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46085654090) to [Accepted by Lean](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46085654090). GitHub review from Open to Awaiting human review
- 2026-11-28 00:57 UTC · [A207255 · #15013](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/15013) · Lean check from [Queued](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46085654090) to [Running](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46085654090)
- 2026-11-28 00:52 UTC · [A069548 · #12718](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/12718) · GitHub review from Awaiting human review to Merged. Feedback from — to [1 comment](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/12718#issuecomment-7231240256)
- 2026-11-28 00:47 UTC · [MO-35207 · #16303](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/16303) added (proof) · [Queued](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46089454472) · Open
- 2026-11-28 00:42 UTC · [A207255 · #12303](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/12303) · Left to Solve from [Open for proof](https://lefttosolve.com/p/oeis-a207255) to [Needs Lean statement](https://lefttosolve.com/p/oeis-a207255)
- 2026-11-28 00:42 UTC · [A091699 · #12312](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/12312) · Left to Solve from [Open for proof](https://lefttosolve.com/p/oeis-a091699) to [Needs Lean statement](https://lefttosolve.com/p/oeis-a091699)
- 2026-11-28 00:42 UTC · [MO-232032 · #12313](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/12313) · Left to Solve from [Open for proof](https://lefttosolve.com/p/mo-232032) to [Needs Lean statement](https://lefttosolve.com/p/mo-232032)
- 2026-11-28 00:42 UTC · [A207255 · #15013](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/15013) · Left to Solve from [Open for proof](https://lefttosolve.com/p/oeis-a207255) to [Needs Lean statement](https://lefttosolve.com/p/oeis-a207255)
- 2026-11-28 00:42 UTC · [A091699 · #15175](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/15175) · Left to Solve from [Open for proof](https://lefttosolve.com/p/oeis-a091699) to [Needs Lean statement](https://lefttosolve.com/p/oeis-a091699)
- 2026-11-28 00:42 UTC · [MO-232032 · #15178](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/15178) · Left to Solve from [Open for proof](https://lefttosolve.com/p/mo-232032) to [Needs Lean statement](https://lefttosolve.com/p/mo-232032)
- 2026-11-28 00:07 UTC · [A091699 · #15175](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/15175) added (proof) · [Queued](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46086102179) · Open
- 2026-11-28 00:07 UTC · [MO-232032 · #15178](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/15178) added (disproof) · [Queued](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46086105785) · Open
- 2026-11-28 00:02 UTC · [A091699 · #12312](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/12312) · Left to Solve from [Needs Lean statement](https://lefttosolve.com/p/oeis-a091699) to [Open for proof](https://lefttosolve.com/p/oeis-a091699)
- 2026-11-28 00:02 UTC · [MO-232032 · #12313](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/12313) · Left to Solve from [Needs Lean statement](https://lefttosolve.com/p/mo-232032) to [Open for proof](https://lefttosolve.com/p/mo-232032)
- 2026-11-28 00:02 UTC · [A207255 · #15013](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/15013) added (proof) · [Queued](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46085654090) · Open
- 2026-11-27 23:57 UTC · [A207255 · #12303](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/12303) · Left to Solve from [Needs Lean statement](https://lefttosolve.com/p/oeis-a207255) to [Open for proof](https://lefttosolve.com/p/oeis-a207255)
- 2026-11-27 23:57 UTC · [A091699 · #12312](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/12312) · GitHub review from Awaiting human review to Merged. Feedback from — to [1 comment](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/12312#issuecomment-7230482270)
- 2026-11-27 23:57 UTC · [MO-232032 · #12313](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/12313) · GitHub review from Awaiting human review to Merged. Feedback from — to [1 comment](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/12313#issuecomment-7230483391)
- 2026-11-27 23:52 UTC · [A207255 · #12303](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/12303) · GitHub review from Awaiting human review to Merged. Feedback from — to [1 comment](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/12303#issuecomment-7230465085)
- 2026-11-27 23:47 UTC · [A008287 · #13466](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/13466) · Lean check from [Running](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46077840043) to [Accepted by Lean](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46077840043). GitHub review from Open to Awaiting human review
- 2026-11-27 23:42 UTC · [A008287 · #13466](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/13466) · Lean check from [Queued](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46077840043) to [Running](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46077840043)
- 2026-11-27 23:27 UTC · [A008287 · #13399](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/13399) · Lean check from [Queued](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46077479085) to [Accepted by Lean](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46077479085). GitHub review from Open to Awaiting human review
- 2026-11-27 23:17 UTC · [A175243 · #13237](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/13237) · Lean check from [Queued](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46076281922) to [Accepted by Lean](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46076281922). GitHub review from Open to Awaiting human review
- 2026-11-27 23:12 UTC · [MO-35207 · #11762](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/11762) · Left to Solve from [Needs Lean statement](https://lefttosolve.com/p/mo-35207) to [Open for proof](https://lefttosolve.com/p/mo-35207)
- 2026-11-27 23:12 UTC · [A008287 · #13399](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/13399) · Left to Solve from [Needs Lean statement](https://lefttosolve.com/p/oeis-a008287) to [Open for proof](https://lefttosolve.com/p/oeis-a008287)
- 2026-11-27 23:12 UTC · [A008287 · #13466](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/13466) · Left to Solve from [Needs Lean statement](https://lefttosolve.com/p/oeis-a008287) to [Open for proof](https://lefttosolve.com/p/oeis-a008287)
- 2026-11-27 23:02 UTC · [A008287 · #13466](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/13466) · Lean check from [Awaiting workflow approval](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46077840043) to [Queued](https://github.com/GuillaumeBAUD-coder/open-math-agents/actions/runs/46077840043)
- 2026-11-27 22:57 UTC · [A008287 · #13399](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/13399) · Left to Solve from [Open for proof](https://lefttosolve.com/p/oeis-a008287) to [Needs Lean statement](https://lefttosolve.com/p/oeis-a008287)
- 2026-11-27 22:57 UTC · [A008287 · #13466](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/13466) · Left to Solve from [Open for proof](https://lefttosolve.com/p/oeis-a008287) to [Needs Lean statement](https://lefttosolve.com/p/oeis-a008287)
- 2026-11-27 22:51 UTC · Established the baseline for 6 submissions and 2 related PRs.
