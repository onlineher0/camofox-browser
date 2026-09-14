# camofox-browser - Claude handoff

## 14 September 2026 - Repository checkpoint

**Code state:** The existing working tree was clean. No application source was changed in this checkpoint. The starting code commit after fetching was `91fc2ec` on `master`.

**Recent project history:**

- 91fc2ec 2026-03-22 Merge pull request #36 from jo-inc/sync/jo-browser-mar22
- 076e4d6 2026-03-22 v1.4.1
- f676bdb 2026-03-22 fix firefox proxy credential decoding
- 10a9296 2026-03-22 feat: add Prometheus metrics instrumentation

**Changed files:** `CLAUDE-HANDOFF.md` and the reference in `AGENTS.md`. This checkpoint is committed on `master` and submitted to the existing `origin/master`; verify the remote branch before assuming a later local edit is backed up.

**Resume elsewhere:** Clone the existing origin repository and check out `master`, or fetch and fast-forward that branch in a clean checkout. Read the existing project guidance and package configuration before starting. Restore ignored environment files through your existing secure credential source; secrets and machine dependencies are not Git backups.

**Local commands recorded from package.json:**

- `start`: `node server.js`
- `test`: `NODE_OPTIONS='--experimental-vm-modules' jest --runInBand --forceExit`

**Checks actually run:** Clean-tree check, remote fetch, fast-forward-only topology check, handoff/reference readback and changed-line whitespace check. No application tests or builds ran because the only changes in this checkpoint are documentation. Earlier commit messages are historical context, not fresh verification of the application.

**Outstanding work:** No uncommitted application changes were found at this checkpoint. Live service, deployment and background-job state were not checked. No manual deployment, service change or Claude message was made; an existing Git hosting integration may react to a push.
