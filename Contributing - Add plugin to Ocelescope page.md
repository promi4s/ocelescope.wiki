Currently the plugins are only listed in the [Getting Started section](https://www.ocelescope.org/#example-plugins) of the documentation.  
These are generated using [MkDocs macros (Material theme)](https://mkdocs-macros-plugin.readthedocs.io/en/latest/) defined in `docs/main.py`.

## Add a plugin to the documentation

To add a new plugin to the documentation, add an entry to `docs/data/plugins.json` (append it to the end of the list using the information from the request ticket).

Example structure:

```json
[
  {
    "name": "PM4PY Discovery",
    "description": "Discover object-centric process models through the discovery algorithms of the [PM4PY](https://processintelligence.solutions/pm4py) python library",
    "repo": "Grkmr/pm4py-discovery",
    "repo_url": "https://github.com/Grkmr/pm4py-discovery",
    "download_url": "https://github.com/Grkmr/pm4py-discovery/releases/download/v1.0.3/Pm4pyDiscovery.zip"
  },
  {
    "name": "TOTeM",
    "description": "Generate Temporal Object Type Models ([:material-book-open-variant: TOTeM](https://doi.org/10.1007/978-3-031-70418-5_7)) to uncover type-level temporal and cardinality relations in event logs",
    "repo": "Grkmr/TOTeM",
    "repo_url": "https://github.com/Grkmr/TOTeM",
    "download_url": "https://github.com/Grkmr/TOTeM/releases/download/v1.6/Totem.zip"
  }
]
```

### Notes

- `repo_url` and `download_url` do not have to be filled out manually. You can generate/update them using:
  - `pnpm run docs:update`, or
  - `uv run scripts/update_plugins.py`

- To run `scripts/update_plugins.py`, you need the `docs` dependency group installed:

```sh
uv sync --group docs
```

### Plugin publication policy

Currently we only allow plugins that are published as **release artifacts** in the plugin repository.

If you want to add a plugin that is not yet published, you can still add it to `plugins.json` and set `download_url` to a direct link to a `.zip` file in the repository. Once the plugin is published, update `download_url` to point to the official release artifact.

## Relevant files (repo)

- Plugin list source (edit this):  
  <https://github.com/promi4s/ocelescope/blob/main/docs/data/plugins.json>

- MkDocs macros that generate the plugin cards/listing:  
  <https://github.com/promi4s/ocelescope/blob/main/docs/main.py>

- Script to update/generate plugin URLs / metadata:  
  <https://github.com/promi4s/ocelescope/blob/main/scripts/update_plugins.py>

- Docs entry page where “Example Plugins” are rendered:  
  <https://github.com/promi4s/ocelescope/blob/main/docs/index.md>

- MkDocs configuration (site + plugins configuration):  
  <https://github.com/promi4s/ocelescope/blob/main/mkdocs.yml>

- Issue template for requesting a plugin to be listed:  
  <https://github.com/promi4s/ocelescope/issues/new?template=plugin-submission.yml>
