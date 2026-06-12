# AGENTS.md

Guidance for AI agents working in this repository.

## What this repo is

`jotform/mobile-patches` is the central repository for **patched 3rd party
libraries** used by the mobile-monorepo. Some npm packages need fixes that are
not (yet) upstream. Instead of maintaining a separate fork repo per library,
every patched package is kept here on its **own branch**, and the monorepo pins
to that branch via a git URL.

## Branch model

- **`master`** — documentation only (`README.md`, this `AGENTS.md`). **Never put
  package source code on `master`.**
- **One branch per patched package**, named:

  ```
  <package-name>/<upstream-version>
  ```

  - `<package-name>`: the package's npm name exactly as it appears in the
    `name` field of `package.json` (e.g. `react-native-camera`). For scoped
    packages like `@react-native-masked-view/masked-view`, drop the `@scope/`
    prefix and use the bare name (e.g. `masked-view`) so the branch name has a
    single `/`.
  - `<upstream-version>`: the upstream release the patch is based on. It must
    match the `version` field in the package's `package.json`.
  - A new upstream version = a **new branch** (e.g.
    `react-native-camera/4.3.0`), not new commits on the old version branch.

Each package branch contains the full patched source of that library (unrelated
history to `master` and to other package branches).

Existing branches:

| Branch | Package | Upstream |
| --- | --- | --- |
| `rn-masked-view/0.3.1` | `@react-native-masked-view/masked-view` | `callstack/masked-view` |
| `rn-context-menu-view/1.19.0` | `react-native-context-menu-view` | `mpiannucci/react-native-context-menu-view` |

## Remotes (local-only convention)

When working on a package branch, keep two extra remotes locally (they are **not**
pushed to `origin`):

- `upstream` → the **original** library repo (e.g. `callstack/masked-view`).
  Pull new releases/commits from here and re-apply patches.
- a fork remote (e.g. `mustafauyysl/<repo>`) → where existing patches currently
  live; used as the initial source when seeding a branch.

`origin` is always `git@github.com:jotform/mobile-patches.git`. Package branches
track `origin` so `git push` sends patch commits back to mobile-patches.

## How the monorepo consumes a patch

In the monorepo `package.json`:

```jsonc
"react-native-context-menu-view": "https://github.com/jotform/mobile-patches.git#react-native-context-menu-view/1.19.0"
```

The branch name encodes the version, so it is obvious which patched build is in
use.

## Common tasks

### Seed a new patched package from an existing fork

```bash
# 1. fetch the fork that already holds the patches
git remote add fork <fork-url>
git fetch fork

# 2. read the version from the fork's package.json -> determines branch name
git show fork/<fork-branch>:package.json | grep '"version"'

# 3. create the version branch from the fork content
git checkout -b <package-name>/<version> fork/<fork-branch>

# 4. wire the ORIGINAL repo as upstream (read it from package.json "repository")
git remote add upstream <original-repo-url>
git fetch upstream --tags
git describe --tags   # sanity-check: should be v<version>-N-g... (N = patch count)

# 5. publish the branch — DEVELOPER ONLY, after manual testing.
#    The agent stops before this; a human runs the push.
git push -u origin <package-name>/<version>

# 6. update the monorepo package.json to point at
#    https://github.com/jotform/mobile-patches.git#<package-name>/<version>
```

### Pull new upstream commits onto an existing version

```bash
git checkout <package-name>/<version>
git fetch upstream
git merge upstream/<tag-or-branch>   # resolve conflicts, keep our patches
git push                             # DEVELOPER ONLY, after manual testing
```

### Bump to a new upstream version

Create a fresh branch (`<package-name>/<new-version>`), bring in the new upstream
source, re-apply the patches, push, then update the monorepo reference.

## Rules for agents

- **Do not push directly.** The agent (Cursor) must not run `git push`. Prepare
  the work locally on the package branch and stop there. A human developer is
  expected to test the patch and push it manually. No pull request is required —
  the gate is manual developer testing, not review.
- Keep `master` to docs only.
- One package per branch; never mix packages on a branch.
- Branch version must equal the package's `package.json` version.
- After seeding/updating a branch, verify with `git describe --tags` that it sits
  on top of the matching upstream tag.
- Changing the repo default branch needs admin and cannot be done with normal
  push/triage access.
