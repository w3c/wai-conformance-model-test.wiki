If you've done this before and are only here for a refresher,
[jump to the Sync Process section](#sync-process).

## Background

Initial development of this repository took place under https://github.com/accessiblecommunity/fixable, as a joint effort between W3C and Accessible Community.
In the future, the Web Accessibility Initiative and Accessible Community will each have different use cases and goals in mind; for this reason, this repository was created, and is not listed as a GitHub fork, as pull requests are eventually expected to be unique on each side.

There will be cases, especially in the short term to address initial feedback, where we will be interested in incorporating updates from the Accessible Community repository to this one. This page, aimed at administrators/maintainers of this repository, outlines the current preparations necessary and process involved.

## Preparation

1. Clone this repository:
   ```sh
   git clone git@github.com:w3c/wai-conformance-model-test.git
   cd wai-conformance-model-test
   ```
2. Add the Accessible Community repository as another remote, and fetch its history:
   ```sh
   git remote add ac https://github.com/accessiblecommunity/fixable.git
   git fetch ac
   ```
   In this example, the Accessible Community repository is set up as the `ac` remote,
   using an HTTPS checkout intended for read-only purposes
   (assuming that you may not have write access to both repositories)
3. Optionally, to avoid ambiguity, rename the `origin` remote to e.g. `w3c`:
   ```sh
   git remote rename origin w3c
   ```
4. Check out the Accessible Community repository's main branch under an alternate name:
   ```sh
   git checkout -b ac-main ac/main
   ```
5. Switch back to this repository's main branch before starting any work unique to this repository:
   ```sh
   git checkout main
   ```

Completing the above steps will result in this repository's main branch present locally under `main`,
and the Accessible Community repository's main branch present locally under `ac-main`.

## Sync Process

Because the two repositories' commit histories have diverged,
synchronizing commits from one repository to the other involves cherry-picking commits,
in order to maintain a linear history on the `main` branch.

1. Ensure both `main` branches are up-to-date:
   ```sh
   git checkout ac-main
   git pull
   git checkout main
   git pull
   ```
2. Identify the commit(s) of interest to port from the Accessible Community repository,
   either via `git log ac-main` locally, or via GitHub's
   [commit history view](https://github.com/accessiblecommunity/fixable/commits/main/)
3. Cherry-pick each commit to the main branch targeting this repository:
   ```sh
   git checkout main
   git cherry-pick <commit hash> [<subsequent commit hash>...]
   ```
   Be sure to cherry-pick in chronological order (earliest-first) to minimize potential for conflicts.
4. While still on this repository's main branch from step 3, push the new commits:
   ```sh
   git push
   ```

For assistance in the event of complex merge conflicts,
[Ken Franqueiro](https://www.w3.org/staff/wai/#kfranqueiro)
currently has the most familiarity with this repository's history.