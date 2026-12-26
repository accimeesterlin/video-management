# TSC parity gate

`.github/workflows/tsc-parity.yml` runs the full-program TypeScript check
(`npx tsc --noEmit`) on GitHub-hosted runners for every pull request to
`main` and every push to `main`. It replaces the clean gate
(`tsc-check.yml`), whose first CI run failed at the tsc step: this repo
has standing diagnostics, so a zero-error requirement would block every
PR.

## Why "parity" instead of "clean"

A diagnostic is identified by the file it is in and its TS error code,
with the (line, col) position stripped. The gate requires **no new
pairs**:

- A (file, code) pair that appears in the run but not in
  `pairs-baseline.txt` → the job **fails** and prints the new pairs.
- A pair that is in the baseline but no longer appears → printed as
  info ("fixed since baseline"); it never fails the job.
- tsc's own exit code is ignored on purpose (it is non-zero because of
  the baseline). The pair diff is the verdict.

The full tsc log and the extracted pair lists are uploaded as a workflow
artifact on every run.

## Files

- `pairs-baseline.txt` — the committed baseline: **currently empty of
  pairs** (comment header only). It is harvested from the first CI run
  of the parity workflow — see the next section. Until the harvest is
  committed, the parity job fails on every run by design.
- `.github/workflows/tsc-parity.yml` — the gate itself.

## Harvesting the baseline (do this once, first)

1. Let the parity workflow run once (on the PR that introduces it, or
   on a push to `main` after it lands). It will fail, listing every
   standing (file, code) pair as new, and upload an artifact named
   `tsc-parity-<sha>` containing `pairs-branch.txt`.
2. Download that artifact and replace the contents of
   `tools/tsc-parity/pairs-baseline.txt` with the contents of
   `pairs-branch.txt` (replacing the comment header entirely).
3. Commit the new baseline in its own PR. The PR diff of
   `pairs-baseline.txt` is the review surface: every line is a
   pre-existing error being accepted as baseline. From then on the
   gate passes unless a change introduces a genuinely new pair.

## The extraction pipeline

Identical locally and in CI:

```sh
grep -oE '^[^(]+\([0-9]+,[0-9]+\): error TS[0-9]+' tsc.log \
  | sed -E 's/\([0-9]+,[0-9]+\):/:/' \
  | sort -u
```

Comparison is `comm -23 <branch pairs> <baseline>` for new pairs and
`comm -13` for fixed pairs. The workflow re-sorts the baseline with the
job's own `sort` before comparing, so collation differences between
machines cannot produce false diffs.

## Updating the baseline

Only update the baseline from a **clean main checkout** whose run you
trust (never from a feature branch — that would bless its new errors).
The CI run on `main` itself is the cleanest source: download the
`pairs-branch.txt` artifact from the latest push-to-main run, or
reproduce it locally:

1. Check out current `main`, install (`npm ci`),
   and run:
   `NODE_OPTIONS=--max-old-space-size=8192 npx tsc --noEmit --pretty false > tsc.log 2>&1`
2. Extract the pairs with the pipeline above and overwrite
   `tools/tsc-parity/pairs-baseline.txt`.
3. Commit the new baseline in its own PR. Expect the count to trend
   down over time as standing errors get fixed.

## Notes

- **Node version:** the workflow uses Node 20 — this matches the toolchain of the clean gate it replaces.
- **Install:** `npm ci` — `package-lock.json` is the only lockfile. The install step is identical to the
  clean gate this workflow replaces.
- **Making it required:** the check is advisory until a repository admin
  adds the "Full-program tsc parity" status check to the `main`
  branch-protection rule (Settings → Branches). That step is optional
  and is not done by the workflow itself.
- **Existing PRs:** a PR opened before this workflow lands picks up the
  check on its next push/synchronize once the workflow is on `main`.
