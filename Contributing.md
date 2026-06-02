
## For external contributors

Please follow GitHub’s standard “Contributing to a project” workflow (fork → branch → PR):
<https://docs.github.com/en/get-started/exploring-projects-on-github/contributing-to-a-project>

Quick link to fork Ocelescope:
<https://github.com/promi4s/ocelescope/fork>

Open your PR against: `promi4s/ocelescope:main`

---

## Branch naming

Use a short, descriptive branch name in **kebab-case**:

`<short-description>`

Optional (recommended): prefix with an issue number if you have one:

`<issueId>-<short-description>`

Examples:

- `plugin-runner-crash`
- `add-filter-preset-dropdown`
- `update-plugin-environment-docs`
- `231-plugin-runner-crash`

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
