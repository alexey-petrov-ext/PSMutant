# PSMutant: patch branch for a consuming project

This repository carries changes to [PSMutant](https://github.com/Fortigi/PSMutant) that the
the consuming project test tier needs, until they are merged upstream. It is not a separate product. Every
change is meant for upstream, except the fork-only files listed below.

## Branches

| Branch | Content |
|---|---|
| `main` | Mirror of `Fortigi/PSMutant` `main`. Never commit here. |
| `upstream/<topic>` | One upstream pull request per branch, based on `main`. Each one has its regression tests, keeps the gates of `CLAUDE.md` (100 % coverage, 100 % self-mutation, lint, complexity) and has nothing fork-specific. Each bumps `ModuleVersion` and adds a `CHANGELOG.md` entry, as upstream asks of a change that ships. |
| `patched` (default) | `main` + the commits of all `upstream/*` branches + fork-only commits. Releases are tagged here. |

### Changes waiting for upstream

| Branch | Change | Upstream issue / PR |
|---|---|---|
| `upstream/changed-lines` | `-ChangedLine` narrows a `-ChangedFile` run to the changed lines of each named file. A mutant is kept when a named line lies between its first and its last line. A changed file without a key is mutated whole. ModuleVersion 0.10.0. Based on `main` at `240b644`. | PR [#331](https://github.com/Fortigi/PSMutant/pull/331) |
| `upstream/uncovered-mutants` | The full report lists each mutant the covered-lines filter removed in `uncoveredMutants`, with its file and line. An argument of a parameter attribute, such as `Mandatory = $true`, counts as covered when a line of its function's body ran. ModuleVersion 0.10.0. Based on `main` at `240b644` (0.9.3, not yet released upstream). | PR [#328](https://github.com/Fortigi/PSMutant/pull/328) |
| `upstream/failed-block-errors` | A run that fails with no failed test, such as a failed `AfterAll` or a TestDrive that Pester could not remove, says what failed. The worker green refusal gives one line of each error that Pester kept on a block or a test file, and a `Killed` row with an empty `KilledBy` carries them in the optional field `KilledByError`. Since commit `2de2bfb`, which PR #330 does not hold yet, the refusal also gives the first line of the error of each failed test. ModuleVersion 0.10.0. Based on `main` at `240b644`. | PR [#330](https://github.com/Fortigi/PSMutant/pull/330), for issue [#329](https://github.com/Fortigi/PSMutant/issues/329) |
| `upstream/worker-death` | A worker start that fails by accident, or a sandbox file that another process holds, no longer stops the run. The write of a mutant and each restore of the sandbox wait while another process holds the file (Windows errors 32 and 33), 300 times 100 ms apart. A new worker process is started again, up to 3 times, when the first one ended during its start, or when it opened its runspace without a debugger. The second case is a race of the PowerShell client, and the process lives on; `patched` has it since `v0.10.0-patched.6`. ModuleVersion 0.10.0. Based on `main` at `240b644`. | PR [#333](https://github.com/Fortigi/PSMutant/pull/333), for issue [#332](https://github.com/Fortigi/PSMutant/issues/332) |
| `upstream/baseline-per-file` | The baseline gives each test file a Pester run of its own, in a runspace of its own. PowerShell clears its cache of compiled script files at about 1024 entries, and a line breakpoint does not bind to a compile made after the clear, so in one run over all test files the lines of a later test file read as not run. The covered lines of all runs are joined, and the baseline is green when every run is. `patched` has it since `v0.10.0-patched.8`. Since commit `82bb4f9`, the baseline runs its test files side by side when `workers` is above one, in up to that many worker processes, each over a copy of the sandbox of its own; `patched` has it since `v0.10.0-patched.9`. ModuleVersion 0.10.0. Based on `main` at `240b644`. | PR [#335](https://github.com/Fortigi/PSMutant/pull/335) |
| `upstream/green-check-spread` | The check before the first mutant runs each covering suite in one worker, the next one free, and the workers run different suites side by side, where each suite ran in every worker at once. Once no suite is left in the queue, each idle worker runs a suite that is still timed once more, as load only, and these runs stop when the last suite is timed. Each suite is so timed under the load of its mutants, and its time is the deadline of its mutants as measured. Before commit `4dd9106`, a suite timed while some workers had no suite left was scaled up by workers over the fewest running, which gave a suite timed alone a deadline 8 times too long. `patched` has it since `v0.10.0-patched.10`, and the load runs since `v0.10.0-patched.14`. ModuleVersion 0.10.0. Based on `main` at `240b644`. | PR [#337](https://github.com/Fortigi/PSMutant/pull/337), for issue [#336](https://github.com/Fortigi/PSMutant/issues/336) |
| `upstream/worker-tree` | A worker process that is ended, after a timeout, a crash or at the end of the run, takes the processes that its tests started with it: `Process.Kill($true)` ends the worker and its descendants, and no other process. A worker that ends by itself because the run was killed still leaves its descendants. `patched` has it since `v0.10.0-patched.12`; the tag `v0.10.0-patched.11` has no release, because a test of `upstream/worker-death` let the worker start the process that held its file. ModuleVersion 0.10.0. Based on `main` at `240b644`. | not filed yet |
| `upstream/test-registry-off` | Each Pester run that PSMutant starts sets `TestRegistry.Enabled` to `$false`, where the Pester has the setting (5.3.0 and later): the baseline, the script of each mutant's run, the bounded child script and the dependency measure of `-Incremental`. On Windows the test registry creates a key below `HKCU:\Software\Pester` for each run, and on a computer whose key held about 1570 empty leftover subkeys each run waited 29 to 121 s on it. A suite that uses the `TestRegistry:` drive fails under PSMutant. `patched` has it since `v0.10.0-patched.13`. ModuleVersion 0.10.0. Based on `main` at `240b644`. | not filed yet |
| `upstream/run-budget-each-turn` | The whole-run budget of `runTimeoutSeconds` is checked at the start of each turn of the scheduler, and the scheduler also wakes at the end of the budget. It was checked only when the oldest mutant in flight gave its result, so a mutant that hung within its own deadline held the run past its budget with no output. The failure now names each mutant still in flight, with its file, its line and its seconds so far. `patched` has it since `v0.10.0-patched.14`. ModuleVersion 0.10.0. Based on `main` at `240b644`. | not filed yet |

Each commit on a topic branch ends its subject with its upstream issue, as `(#309)`, the form
that upstream uses. When a pull request merges, remove its branch from this table and from the
update steps below.

The two earlier topics are upstream now: `upstream/measured-deadline` merged as
[#310](https://github.com/Fortigi/PSMutant/issues/310), and upstream fixed
[#309](https://github.com/Fortigi/PSMutant/issues/309) with a named pipe in v0.9.2. Since
`v0.10.0-patched.1`, `patched` holds neither branch.

### Fork-only files

- `FORK.md` (this file).
- `fork/New-PSMutantForkPackage.ps1`: writes the release zip and its `.sha256` file.
- `Prerelease` in `PSMutant.psd1`, so that a fork build does not pass for the gallery release of
  the same `ModuleVersion`.
- `timeout-minutes: 90` of the job `gates` in `.github/workflows/ci.yml`, in place of 60. The
  self-mutation of `patched` holds every topic branch, and its Linux leg takes 47 to 50 minutes.

## Updating from upstream

```bash
git remote add upstream https://github.com/Fortigi/PSMutant.git   # once
git fetch upstream
old_main=$(git rev-parse main)
git checkout main && git merge --ff-only upstream/main
for b in upstream/changed-lines upstream/uncovered-mutants upstream/failed-block-errors upstream/worker-death upstream/baseline-per-file upstream/green-check-spread upstream/worker-tree upstream/test-registry-off upstream/run-budget-each-turn; do
  git rebase main "$b"
done
git rebase --onto main "$old_main" patched   # replays topic commits + fork-only commits
git push --force-with-lease origin main 'upstream/*' patched
```

- Several topics bump `ModuleVersion` and add a `CHANGELOG.md` section for the same version. On
  `patched` those sections are one. When upstream merges one topic, rebase the others on it and
  give them the next version, or the same one when upstream has not released it yet.
- If git reports a commit as already upstream during the rebase, drop it. When a topic is merged
  upstream, delete its branch and remove its row above.
- Consumers pin release zips (version + SHA-256), not branch commits, so rewriting `patched`
  does not affect them.
- Exit: when no patches are left, pin the gallery release again and archive this repository.

## Releases

Tag `patched` with `v<ModuleVersion>-patched.<n>`, for example `v0.10.0-patched.1`. Set
`Prerelease = 'patched<n>'` in `PSMutant.psd1` in the same commit. Then:

```powershell
./fork/New-PSMutantForkPackage.ps1 -Release patched.1
```

writes `dist/PSMutant-<ModuleVersion>-patched.<n>.zip` and its `.sha256` file. Attach both to the
GitHub release of the tag. The zip holds what `publish.yml` stages for the gallery, at its root:

```
PSMutant.psd1, PSMutant.psm1   the module
src/, schemas/                 the code and the published schemas
LICENSE, README.md
```

This fork keeps `publish.yml` as upstream has it, but the workflow is disabled in the Actions
settings of the fork, so a pushed tag `v*` starts no run. The fork also has no `PSGALLERY_API_KEY`
secret, so a run would publish nothing to the gallery. Keep the workflow disabled.

## Checking a change

The gates are the ones of `CLAUDE.md`, with Pester 6.2.0 (`.github/pins.env`):

```powershell
Import-Module Pester -RequiredVersion 6.2.0 -Force
./tools/Invoke-PSMutantAnalyzer.ps1
./tools/Measure-PSMutantCoverage.ps1
./tools/New-PSMutantScopedConfig.ps1 -Run
```

On Windows without Developer Mode, the two symlink tests of `tests/Sandbox.Tests.ps1` fail with
"Administrator privilege required for this operation", on `main` too, and the coverage of
`PSMutation.Sandbox.ps1` is then below 100 %. `ci.yml` runs on Linux and Windows, where they pass.
It starts on a push to `main` only, and this fork keeps the file as upstream has it, so start it by
hand on a topic branch: `gh workflow run ci.yml --ref upstream/<topic>`.

`New-PSMutantScopedConfig.ps1 -Run` copies no `workers` value, so its mutants run in the host
process. The mutant `-gt -> -le` at `PSMutation.Runner.ps1:1595` then makes a Runner test call
`[Environment]::Exit(3)`, and the host ends without a report. On such a run, write the scoped
config with `workers: 3`, as `psmutant.self.config.json` has, and start `Invoke-PSMutation` on it.
