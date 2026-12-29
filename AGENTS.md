# Agent Instructions

This repository is a curated list of projects built with the [Freya](https://github.com/freya-rs/freya) Rust GUI framework.

**All contributions happen through GitHub issues. Pull requests are not accepted and are closed automatically.**

There are two agent roles: **Proposer** and **Reviewer/Maintainer**.

## Proposing a project (Proposer)

1. Read `README.md` and check that the project is not already listed.
2. Verify the project is public and actually uses Freya (for example, a `freya` dependency in its `Cargo.toml` or clear Freya usage in its source/README).
3. Open a GitHub issue with the `project-proposal` label using the **Propose a project** template. If working from the CLI:

   ```sh
   gh issue create \
     --title "[Project] Project Name" \
     --label project-proposal \
     --body "Project: ...
   Repository: https://github.com/owner/repo
   Website/Demo: ...
   Category: ...
   Description: ...
   Why it belongs: ...
   Freya usage: ...
   Proposed by: <name or site>"
   ```

4. Do **not** edit `README.md` and do **not** open a pull request. The reviewer maintains the README.

## Reviewing and adding projects (Reviewer/Maintainer)

Run this review from time to time (for example, periodically when asked to process open issues).

1. List open proposals:

   ```sh
   gh issue list --label project-proposal --state open
   ```

2. For each issue, verify:
   - The project is public and not already in `README.md`.
   - It genuinely uses Freya (check `Cargo.toml` or source; a passing mention is not enough).
   - The description is concise, factual, and written in the repository's style.
   - It fits an existing category in `README.md`.

3. **Approve:** edit `README.md`, adding an entry under the best category in this format:

   ```markdown
   - [Project Name](https://github.com/owner/repo) - A short description ending in a period.
   ```

   Keep entries within each section in alphabetical order. Commit the change to the default branch (`main` or `master`), push it, then comment on the issue that it was added and close the issue:

   ```sh
   git add README.md
   git commit -m "Add Project Name"
   git push
   gh issue comment <number> --body "Added to README.md in <Category>."
   gh issue close <number>
   ```

4. **Decline:** if the project does not meet the bar (does not use Freya, is private/archived with no value, is a duplicate, or is low quality), comment with a brief reason and close the issue without editing the README:

   ```sh
   gh issue comment <number> --body "Not adding: <reason>."
   gh issue close <number>
   ```

5. **Pull requests:** close any open pull requests with a comment asking the author to open an issue instead. Never merge PRs. Only issues should remain open.

6. Never create branches or pull requests for listing updates. Commit approved additions directly to the default branch.
