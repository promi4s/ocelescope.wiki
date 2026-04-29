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

## Run in development (non-Docker)

Before starting, make sure the backend env file exists:

- Rename `src/backend/.env.example` → `src/backend/.env`
- Open `src/backend/.env` and set the example environment variables.

If you use plugins, keep the **plugin directory outside** `src/backend/` (otherwise the backend auto-reloader can trigger endless reloads).

Run both frontend and backend in dev (combined):

```sh
pnpm run dev:app
```

Or run each separately:

```sh
pnpm run dev:frontend
```

```sh
pnpm run dev:backend
```

Frontend: <http://localhost:3000>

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
pnpm run docker:prod
```
