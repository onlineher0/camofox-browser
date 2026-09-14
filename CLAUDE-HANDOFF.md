## 14 September 2026 - Railway repair verified

**No action needed for the reported build failure.** Source commit `b71101ca9a7b31ee09fcfb371f4f0fb3566cd754` is on `origin/master`. Railway deployment `21f3427d-1ec4-4872-8d07-f8bd5163d43b` completed with status `SUCCESS`. Runtime logs show Node `v22.23.2`, Camoufox launched and the browser pre-warmed. The public `/health` returned HTTP 200 with `ok`, `browserConnected` and `browserRunning` true, and zero consecutive failures.

The successful deployment used the checked-in build watch paths. This follow-up changes only the handoff, so it should not start another container build. The prior failure remains in Railway history as evidence; it is not the current deployment.

**Checks and limitations:** The real Railway Linux build passed `npm ci --omit=dev`, browser installation, image export and startup. This supersedes the earlier lack of a local Docker test. Local lockfile validation and an independent focused review passed; Spark was unavailable due to quota. The install reported 13 dependency advisories (5 moderate, 8 high); no dependency upgrade or `audit fix --force` was performed as part of this focused build repair. Dependency maintenance is a separate follow-up, not an unresolved instance of this build failure.

## 14 September 2026 - Railway native dependency build repair

The documentation-only checkpoint `deb1c119` triggered Railway build `4fb552b8-296f-47b3-94e6-90c69def2b62`, which failed before deployment. The previous deployment `6144613e-56bc-41d3-bed1-9bb741a913ea` remained active; its public `/health` returned HTTP 200 with the browser connected during diagnosis.

**Cause:** The old Docker build ignored the committed npm lockfile and installed dependencies under Node 20.20.2. `language-tags@2.1.0` requires Node 22+, and `better-sqlite3` could not find a Node 20 prebuilt binary. Its compilation fallback failed because `make` was missing.

**Files and behaviour:** `Dockerfile` now uses `node:22-bookworm-slim`, adds `make` and `g++` alongside the existing Python package, copies `package-lock.json`, and uses `npm ci --omit=dev`. `railway.json` watches all actual container inputs, including itself and a future `.dockerignore`, so documentation-only updates can skip rebuilding. Browser assets, service routes and startup command are preserved.

**Checks:** Dependency engine constraints and lockfile reviewed; `npm ci --omit=dev --ignore-scripts --dry-run` passed locally on Node 24. Independent focused Codex review completed with no required change. GPT-5.3-Codex-Spark was attempted but did not review: its quota was exhausted, with reset reported for 19 September. Docker is not installed locally, so no local Linux container build is claimed. The following push should trigger Railway; final build, health and remote status must be checked before calling the repair deployed.

**Status/next step:** Commit and push this repair on `master`, verify Railway deployment and `/health`, then add the measured result here. Preserve the previous working deployment until the replacement is healthy. No billing, credentials, service count or paid data settings were changed.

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
