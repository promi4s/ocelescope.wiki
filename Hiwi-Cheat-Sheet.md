Cheat sheet for **non-dev HiWis**. Pick the section you need.

## Prerequisites (install once)

- [git](https://git-scm.com/install)
- [uv](https://docs.astral.sh/uv/getting-started/installation/)
- [docker](https://docs.docker.com/get-started/get-docker/)

---

## Clone the repository (get the code)

```bash
git clone https://github.com/promi4s/ocelescope.git
cd ocelescope
```

**Update to the newest version (inside the repo folder):**

```bash
git pull
```

---

## Run the current experimental app locally (Docker)

**Start (inside the repo root):**

```bash
git pull
docker compose up --build -d
```

Open: <http://localhost:3000>

**Stop:**

```bash
docker compose down
```

---

## Install the main tool (published / stable)

Follow **Getting Started** on the project page:  
<https://www.ocelescope.org/>

---

## Install the Python library (for your own Python project)

**Stable release (PyPI):**

```bash
uv add ocelescope
```

<https://pypi.org/project/ocelescope/>

**Latest state (GitHub, experimental):**

```bash
uv add "git+https://github.com/promi4s/ocelescope.git#subdirectory=src/ocelescope"
```

**Refresh / update ocelescope:**

```sh
uv lock --upgrade-package ocelescope
uv sync
```

---

## Helpful links

- Project page: <https://www.ocelescope.org/>
- Ocelescope plugin template: <https://github.com/promi4s/plugin-template>
