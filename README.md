# mobile-patches

Central repository for maintaining patched 3rd party libraries used by the
**mobile-monorepo**.

Some npm packages need fixes, forward-ports, or local changes that are not (yet)
available upstream. Instead of forking each library into its own repository and
juggling many forks, every patched package is maintained here on its own branch.
The monorepo then consumes a package directly from this repo by pinning to the
relevant branch.

## Repository layout

- **`master`** — contains **only this README**. No package source code lives on
  `master`.
- **One branch per patched package**, named after the package and the upstream
  version it is based on:

  ```
  <short-package-name>/<upstream-version>
  ```

  Each such branch contains the **full source of the forked package** (a fork of
  the upstream library), with our patches applied on top.

### Branch naming

| Package | Upstream version | Branch |
| --- | --- | --- |
| `@react-native-masked-view/masked-view` | `0.3.1` | `rn-masked-view/0.3.1` |

- `<short-package-name>` is a readable short name for the package (drop the npm
  scope, abbreviate where it helps), e.g. `rn-masked-view`.
- `<upstream-version>` is the upstream release the branch is based on, so it is
  always clear which version we patched.
- A new upstream version means a **new branch** (e.g. `rn-masked-view/0.4.0`),
  not new commits on the old version branch.

## Each branch tracks its upstream

Every package branch is tied to the upstream library as a git remote, so we can
pull new upstream commits and re-apply our patches on top.

```bash
# while on a package branch, e.g. rn-masked-view/0.3.1
git remote add upstream https://github.com/<upstream-owner>/<upstream-repo>.git
git fetch upstream
```

## How the monorepo consumes a patch

In the monorepo `package.json`, reference this repo and the package branch via a
git URL with `#<branch>`:

```jsonc
// before — pointing at a fork's default branch
"@react-native-masked-view/masked-view": "https://github.com/mustafauyysl/masked-view.git#master"

// after — pinned to a patched, versioned branch in mobile-patches
"@react-native-masked-view/masked-view": "https://github.com/mustafauyysl/mobile-patches.git#rn-masked-view/0.3.1"
```

Because the branch name encodes the version, it is obvious from the monorepo
which upstream version is in use and that it is a patched build.

## Workflows

### Add a new patched package

1. Create an orphan branch named `<short-package-name>/<upstream-version>`:

   ```bash
   git checkout --orphan rn-masked-view/0.3.1
   git rm -rf .
   ```

2. Add the upstream source for the target version (clone/copy the upstream repo
   at that tag), then add upstream as a remote for future pulls:

   ```bash
   git remote add upstream https://github.com/<upstream-owner>/<upstream-repo>.git
   git fetch upstream
   ```

3. Apply your patches, commit, and push the branch:

   ```bash
   git push -u origin rn-masked-view/0.3.1
   ```

4. Update the monorepo `package.json` to point at
   `mobile-patches.git#rn-masked-view/0.3.1`.

### Pull new upstream commits onto an existing version

```bash
git checkout rn-masked-view/0.3.1
git fetch upstream
git merge upstream/<tag-or-branch>   # or rebase, depending on the package
# resolve conflicts, keep our patches
git push
```

### Bump to a new upstream version

Create a fresh branch for the new version (e.g. `rn-masked-view/0.4.0`), bring in
the new upstream source, re-apply the patches, push, and update the monorepo
reference to the new branch.

## Conventions

- `master` stays README-only.
- One package per branch; never mix packages on a single branch.
- The version in the branch name always reflects the upstream version that was
  patched.
- Keep upstream wired as a remote on each branch so updates stay easy to pull.
