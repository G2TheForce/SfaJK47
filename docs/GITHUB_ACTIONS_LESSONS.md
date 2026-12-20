# Learn GitHub Actions step by step

You'll learn GitHub Actions by automating a real (tiny) project: `tempconv`, a
Python temperature converter with tests. Each lesson adds one workflow file in
`.github/workflows/`. Every file is heavily commented, so read the YAML alongside
this guide.

| Lesson | File | You learn |
|---|---|---|
| 0 | `src/`, `tests/` | The project we're automating |
| 1 | `01-hello.yml` | Workflows, triggers, jobs, steps, contexts, `actions/checkout` |
| 2 | `02-test.yml` | Real CI: set up Python, install, run tests on push and pull request |
| 3 | `03-ci-pipeline.yml` | Multiple jobs, `needs`, matrix builds, caching, filters, concurrency |
| 4 | `04-build-artifact.yml` | Manual runs with inputs, env vars, outputs, summaries, artifacts |
| 5 | `05-reusable-tests.yml`, `05-call-reusable.yml` | Reusable workflows: `workflow_call`, inputs, outputs |
| 6 | `06-cache.yml` | Caching by hand with `actions/cache`: keys, `restore-keys`, cache hits |
| 7 | `07-release.yml` | Tag-triggered releases, `permissions`, the `gh` CLI in a workflow |
| 8 | `08-scheduled.yml` | Scheduled (cron) runs, `paths:` filters, status badges |
| 9 | `.github/actions/setup-tempconv/`, `09-composite.yml` | Composite actions: reuse steps, not whole jobs |
| 10 | `10-secrets-and-vars.yml` | Variables, secrets, masking, environments |

---

## Key vocabulary

```
Workflow  (a .yml file in .github/workflows/)
 └── triggered by an Event   (push, pull_request, workflow_dispatch, schedule…)
 └── contains Jobs           (run in parallel by default, each on a fresh Runner VM)
      └── contain Steps      (run in order)
           ├── run:  shell commands
           └── uses: a reusable Action (e.g. actions/checkout@v7)
```

- **Runner**: the virtual machine that runs a job (`ubuntu-latest`, `windows-latest`, `macos-latest`). It starts empty every time.
- **Action**: a reusable building block, written `owner/repo@version`. Find more at <https://github.com/marketplace?type=actions>.
- **Expression**: `${{ ... }}`, which reads values like `github.sha`, `matrix.os` and `inputs.temperature`.

---

## Lesson 0: the project

Read `src/tempconv/convert.py` and `tests/test_convert.py`, then run locally:

```bash
pip install -e ".[dev]"
pytest
```

**Rule of thumb:** before automating anything, make sure you can run it by hand.
CI just runs your manual commands on a clean machine.

## Lesson 1: Hello Actions (`01-hello.yml`)

1. Open the file and read the comments.
2. Push any commit (or go to **Actions → 01 - Hello Actions → Run workflow**).
3. On GitHub, open the **Actions** tab, click the run, then the `say-hello` job, and expand each step.

**Notice:** the first `ls -la` shows an empty folder. Your code only appears
after `actions/checkout`. This is the #1 beginner mistake.

✏️ **Try it:** add a step that runs `python --version` and `date`.

## Lesson 2: Run tests on every push (`02-test.yml`)

The steps are the same ones you run locally: checkout, install Python, install deps, `pytest`.

✏️ **Try it: break the build on purpose.**
1. In `convert.py`, change `+ 32` to `+ 31` and push.
2. Watch the run go ❌ red, and read the failing test in the log.
3. Revert, push, and watch it go ✅ green.

This is the whole value of CI: you learn about breakage within minutes, on every commit.

✏️ **Try it:** open a pull request. The check results appear right on the PR.

## Lesson 3: A real CI pipeline (`03-ci-pipeline.yml`)

New ideas:
- **Two jobs** (`lint`, `test`). `needs: lint` makes `test` wait, so you get fast feedback on style before running the slower tests.
- **Matrix:** one definition becomes 6 jobs (3 Python versions × 2 OSes). On the run page you'll see a graph of all of them.
- **`cache: pip`** reuses downloaded packages, so later runs are faster.
- **Filters:** `branches:` and `paths-ignore:` control *when* it runs. Editing only `.md` files won't trigger it.
- **`concurrency`** cancels an older run when you push again quickly.

✏️ **Try it:**
1. Add a badly formatted line (e.g. `x=1`) to `cli.py` and push. `lint` fails and `test` is **skipped**.
2. Fix it locally with `ruff format .`
3. Add `macos-latest` to the matrix. How many jobs run now?

## Lesson 4: Inputs, outputs and artifacts (`04-build-artifact.yml`)

This one only runs **manually**. The file must be on the default branch (`main`)
for the button to appear. Go to **Actions → 04 - Build & convert → Run workflow**,
enter `37`, choose `f`, and run it.

Then look at:
- **Summary page:** the conversion result, written via `$GITHUB_STEP_SUMMARY`.
- **Job outputs:** the `build` job prints the value that the `convert` job produced (`needs.convert.outputs.result`).
- **Artifacts:** at the bottom of the summary, download `tempconv-dist` (the built `.whl` and `.tar.gz`).

🔐 **Security note:** inputs are passed via `env:` and used as `"$VAR"`, never
pasted straight into `run:` with `${{ inputs.x }}`. Pasting them in directly would let someone
inject shell commands.

## Lesson 5: Reusable workflows (`05-reusable-tests.yml`, `05-call-reusable.yml`)

When several workflows need the same steps, write them once and call them like a function.
- **The callee** (`05-reusable-tests.yml`) has `on: workflow_call`. It never runs on its own, and it declares `inputs:` (parameters) and `outputs:` (return values).
- **The caller** (`05-call-reusable.yml`) has jobs with `uses: ./.github/workflows/05-reusable-tests.yml` and `with:` instead of `runs-on:` and `steps:`.
- On the run page, each calling job shows up as `oldest-python / test`. The prefix is the caller's job name.

✏️ **Try it:**
1. Add a third caller job for Python 3.11 on `windows-latest`.
2. Remove `default:` from the `os` input and add `required: true`. What error do you get when a caller leaves it out?

## Lesson 6: Caching explained (`06-cache.yml`)

Lesson 3's `cache: pip` was a shortcut. This lesson does the same thing by hand with `actions/cache`:
- **`path`** is the folder to save (pip's download cache).
- **`key`** names the saved copy. `hashFiles('pyproject.toml')` puts a fingerprint of your dependencies in the key, so changing dependencies gives a fresh cache.
- **`restore-keys`** is the fallback: with no exact match, restore the newest cache whose key starts with this prefix.
- The cache is **saved at the end of the job** (look for a *Post Restore…* step), only on a miss.

✏️ **Try it:**
1. Run it twice (Actions → **Run workflow**). The first run says *miss*, the second says *exact hit*. Compare the install step's duration.
2. Add a dependency to `dev` in `pyproject.toml` and push. Is it a hit, a partial restore, or a miss?
3. See your saved caches under **Actions → Caches** (left sidebar).

## Lesson 7: Release on a tag (`07-release.yml`)

Pushing a version tag publishes a release, with no clicking:

```bash
git checkout main && git pull
git tag v0.1.0
git push origin v0.1.0
```

- **`on: push: tags: ["v*"]`** runs only for tags, never for normal branch pushes.
- **`test` reuses lesson 5.** The release only happens if the tests pass.
- **`permissions: contents: write`**: the automatic `GITHUB_TOKEN` is read-only by default, so the job asks for exactly the access it needs.
- **The tag must match `pyproject.toml`.** `v0.1.0` passes, while `v9.9.9` fails with a clear `::error::` annotation.
- The `gh` CLI is preinstalled on runners. `gh release create` attaches the `.whl` and `.tar.gz` from `dist/`.

When it's green, open the repo's **Releases** page to see the release and its files.

✏️ **Try it:**
1. Push a tag `v9.9.9` and watch the version check fail. Delete it with `git push origin :v9.9.9`.
2. Bump `version` to `0.2.0`, merge it, then tag `v0.2.0`. The generated notes list the changes since `v0.1.0`.

## Lesson 8: Scheduled runs (`08-scheduled.yml`)

- **`on: schedule: - cron: "0 6 * * 1"`** runs every Monday at 06:00 **UTC**. Read cron strings at <https://crontab.guru>.
- Scheduled runs only happen on the **default branch** (`main`), and GitHub can delay them by a few minutes when it's busy.
- **`paths:`** is the opposite of `paths-ignore:`. The push trigger here fires *only* when this workflow file itself changes, so you can test your edits.
- `python-version: "3.x"` plus `--no-cache-dir` means "the newest of everything", which is what a weekly check should catch.

**Status badge:** the README now shows a live ✅/❌ badge for lesson 3's pipeline. Get the snippet for any workflow from its run list: **⋯ → Create status badge**.

✏️ **Try it:**
1. Change the cron to run every 5 minutes (`*/5 * * * *`), merge to `main`, and watch the runs appear. Then change it back!
2. Add a badge for `08 - Weekly check` to the README.

## Lesson 9: Composite actions (`.github/actions/setup-tempconv/action.yml`, `09-composite.yml`)

Lesson 5 reused whole **jobs**. A composite action reuses **steps** inside a job.
- It lives in its own folder, in a file named `action.yml`, with `runs: using: composite`.
- It has `inputs:` and `outputs:` just like a workflow.
- Every `run:` step inside it **must** say `shell: bash`.
- Call it with `uses: ./.github/actions/setup-tempconv`, *after* `actions/checkout`, because the action's file comes from your repo.

| | Reusable workflow (lesson 5) | Composite action (lesson 9) |
|---|---|---|
| Reuses | whole jobs | a group of steps |
| Called from | `jobs.<id>.uses:` | `steps[*].uses:` |
| Picks its own runner | yes | no, it uses the caller's |

✏️ **Try it:** use the composite action in `02-test.yml` to replace the setup and install steps.

## Lesson 10: Secrets, variables and environments (`10-secrets-and-vars.yml`)

Settings that don't belong in your code go in **Settings → Secrets and variables → Actions**.
- **Variables** (`vars.GREETING`) are plain settings, visible in logs.
- **Secrets** (`secrets.DEMO_TOKEN`) are hidden as `***` in logs. Pass them through `env:` and never `echo` them. A missing secret is just an empty string, so check for it.
- **`::add-mask::`** hides a value that *you* generated (it isn't a secret, so GitHub can't know to hide it).
- **Environments** (`environment: demo`) give a job its own secrets and vars, plus optional rules like *required reviewers*.

✏️ **Try it:**
1. Run it once. You'll see the fallback greeting and a ⚠️ warning about the missing secret.
2. Add a variable `GREETING` and a secret `DEMO_TOKEN` (any text), then run it again.
3. Run it manually (**Run workflow**). That creates the `demo` environment. Under **Settings → Environments → demo**, add yourself as a *required reviewer*. Run it again: the deploy job now waits for your approval.

---

## Debugging tips

- Click a failed step: the log shows the exact command and error.
- **Re-run jobs → Enable debug logging** gives you much more detail.
- YAML is indentation-sensitive. Use spaces, never tabs.
- A workflow file must be on the branch you push to, in `.github/workflows/`, with a `.yml` or `.yaml` extension.
- Check workflow syntax locally with [actionlint](https://github.com/rhysd/actionlint).
- **"My workflow didn't run!"** Check its filters. Lesson 3 ignores pushes that
  only change `**.md` files, so pushing just this guide won't trigger it. That's intended.
- **No "Run workflow" button?** `workflow_dispatch` (manual runs, used by
  lessons 1 and 4) only shows up once the workflow file exists on the repo's
  **default branch** (`main`). Merge your branch into `main` first.

## Where to go next

- **Publish to PyPI** from the lesson 7 release with trusted publishing (`pypa/gh-action-pypi-publish`).
- **Branch protection:** require the CI checks to pass before merging into `main`.
- **Publish a composite action** in its own repo so other projects can `uses:` it.
- Official docs: <https://docs.github.com/actions>
