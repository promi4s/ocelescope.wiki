## For external contributors

Please follow GitHub’s standard “Contributing to a project” workflow (fork → branch → PR):
<https://docs.github.com/en/get-started/exploring-projects-on-github/contributing-to-a-project>

Quick link to fork Ocelescope:
<https://github.com/promi4s/ocelescope/fork>

Open your PR against: `promi4s/ocelescope:main`

---

## Branch naming

Use:

`<type>/<short-description>`

Types (pick one):

- `fix` — bug fix
- `feat` — new feature
- `docs` — documentation
- `chore` — maintenance/refactor/tooling
- `ci` — CI/CD changes

Examples:

- `fix/plugin-runner-crash`
- `feat/add-filter-preset-dropdown`
- `docs/update-plugin-environment-docs`
- `chore/refactor-plugin-update-script`
- `ci/improve-docs-build`

---

## PR titles

### Gitmoji (PR titles only)

We use gitmoji **in PR titles only**:
<https://gitmoji.dev/>

Format:

`<gitmoji> <short description>`

Examples:

- 🐛 `Fix plugin runner crash on missing metadata`
- ✨ `Add filter preset dropdown`
- 📝 `Update plugin environment documentation`
- ♻️ `Refactor plugin update script`
- ⬆️ `Update plugin environment dependencies`

---

## What a PR should contain

- **Summary:** what changed and why
- **Related issue:** link or `Closes #<id>` (if applicable)
- **How to test:** steps/commands to verify
- **Screenshots/logs:** if it affects UI or runtime behavior
