Plugins in Ocelescope run in a **fixed environment** which is installed in the **ocelescope-backend** package.

We therefore introduced optional dependencies in the **ocelescope** package to manage the plugin environment. This means that plugin environment dependencies are listed as optional dependencies in the **ocelescope** package.

```toml title="src/ocelescope/pyproject.toml"
[project]
name = "ocelescope"
version = "0.2.0"
# ...

[project.optional-dependencies]
plugin = ["networkx>=3.5"]
# ...
```

If you want to add or update a package, use [uv](https://docs.astral.sh/uv/concepts/projects/dependencies/#optional-dependencies) with:

```sh
uv add --package ocelescope --optional plugin <package-name>
```

External users should create an issue using the issue template [**"Package update"**](https://github.com/promi4s/ocelescope/issues/new?template=plugin-package-request.yml) and provide the package name and the version (or version constraint). Maintainers will then review and implement the update.

## Documentation

To allow users to see which packages are available for plugins, we also have a section in the documentation page:
<https://www.ocelescope.org/plugins/enviroment/>

Both lists are updated using macros defined in `docs/main.py`:

- The packages listed for the Ocelescope environment are **automatically generated** from `src/ocelescope/pyproject.toml`.
- The **complete installed environment** (`pip freeze`) list currently has to be **updated manually** using the `pnpm docs:update` command.

This generates a new freeze list in the `docs/` directory which can then be copied to the documentation page.

## Relevant links (repo)

- `src/ocelescope/pyproject.toml`: <https://github.com/promi4s/ocelescope/blob/main/src/ocelescope/pyproject.toml>
- `docs/main.py`: <https://github.com/promi4s/ocelescope/blob/main/docs/main.py>
- “Package update” issue template: <https://github.com/promi4s/ocelescope/blob/main/.github/ISSUE_TEMPLATE/plugin-package-request.yml>
