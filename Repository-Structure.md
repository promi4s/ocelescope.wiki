This page gives a quick overview of the repository layout and where to look when you want to change something.

---

## Top-level files

- `README.md`  
  Entry point for the repository. Contains development setup and common commands.

- `pyproject.toml`, `uv.lock`  
  Python project configuration and locked dependencies.

- `package.json`, `pnpm-lock.yaml`, `pnpm-workspace.yaml`  
  Node and pnpm workspace configuration and locked dependencies.

- `biome.json`  
  Frontend formatting and linting configuration (Biome).

- `mkdocs.yml`  
  MkDocs configuration for the documentation site.

- `docker-compose.yml`, `docker-compose.dev.yml`, `docker-bake.hcl`  
  Docker setup for production-like and development stacks, plus build configuration.

---

## Main directories

- `src/`  
  Main source code.
  - `src/frontend/`  
    All packages used for the frontend.
  - `src/backend/`  
    Backend implementation of Ocelescope.
  - `src/ocelescope/`  
    The [ocelescope](https://pypi.org/project/ocelescope/) Python library.

- `docs/`  
  Documentation of Ocelescope.

- `template/`  
  Cookiecutter template used for generating plugins.

- `data/`  
  Common object-centric event logs.

- `notebooks/`  
  Local notebook folder for experiments. Notebooks are not meant to be tracked in git.

---

## Where to make common changes

- Frontend UI changes: `src/frontend/`
- Backend API changes: `src/backend/`
- Changes to the Ocelescope Python library: `src/ocelescope/`
- Docker and dev stack changes: `docker-compose*.yml`, `docker-bake.hcl`
- Documentation site changes: `docs/` and `mkdocs.yml`
