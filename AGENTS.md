# Agent Instructions

Curated list of projects built with [Freya](https://github.com/freya-rs/freya). All contributions go through GitHub issues — pull requests are closed automatically.

## Proposing a project

1. Check the project is not already in `README.md`.
2. Open an issue with the `project-proposal` label:

   ```sh
   gh issue create --title "[Project] Name" --label project-proposal \
     --body "Project: ...
   Repository: https://github.com/owner/repo
   Description: ...
   Category: ...
   Website: ...
   Proposed by: ..."
   ```

3. Do not edit `README.md` or open a pull request.

## Reviewing proposals

Periodically review open issues:

```sh
gh issue list --label project-proposal --state open
```

For each issue:

- Verify the project is public, not already listed, uses Freya, and fits a category.
- **Approve:** add an entry in alphabetical order:

  ```markdown
  - <img src="LOGO_URL" width="16" height="16" alt=""> [Name](REPO_URL) ⭐ 123 - Description. · updated this month
  ```

  Use the repository's logo or app icon, then commit and push to `main`, comment, and close the issue.
- **Decline:** comment the reason and close the issue.
- Close any open pull requests, asking the author to open an issue instead. Never merge PRs or use branches for listing updates.
