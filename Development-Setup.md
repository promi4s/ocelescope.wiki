These instructions are intended for developing Ocelescope locally.

## Prerequisites

- [Docker](https://www.docker.com/)
- [uv](https://docs.astral.sh/uv/)
- [pnpm](https://pnpm.io/)

Notes:

- Use the Node version from `.nvmrc` (using `nvm` is recommended).

> Warning  
> Development on Windows is currently not a primary target. If you are on Windows, use WSL.

---

## Initial setup

```sh
pnpm run init
```

---

## Run in development (Docker)

```sh
pnpm run docker:dev
```

Frontend: <http://localhost:3000>

Stop containers:

```sh
pnpm run docker:down
```

---

## Run in production-like mode (Docker)

```sh
docker compose up --build
```
