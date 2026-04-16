This is a cheat sheet for non-dev Hiwis.

To run any of these make sure you have installed:

- [git](https://git-scm.com/install)
- [uv](https://docs.astral.sh/uv/getting-started/installation/)
- [docker](https://docs.docker.com/get-started/get-docker/)

## Cloning the Repository

Before doing anything you have to clone the repo.

```sh
git clone https://github.com/promi4s/ocelescope.git
```

If you are not sure if you have the newest version of the project run

```sh
git pull
```

inside the directory

## Installing the main tool

If you are wanting to install the current published version of the main tool follow the Getting Started Section of the [Project Page](https://www.ocelescope.org/)

If you want to look at the current experimental version run the following commands inside the project root.

```sh
git pull
docker compose up --build -d
```

this will run the current state of ocelescope and runs on [http://localhost:3000](http://localhost:3000). To stop the application from running just run

```sh
docker compose down
```

## Installing the library

If you want to install the current to [PyPi](https://pypi.org/project/ocelescope/) published version of the library run to your python project

```sh
uv add ocelescope
```

If you want to install latest state of the ocelescope library

```sh
uv add git+https://github.com/promi4s/ocelescope.git#subdirectory=src/ocelescope
```

if you want to want to install the latest template

## Helpful links

- [Project Page](https://www.ocelescope.org/)
- [Ocelescope Plugin Template](https://github.com/promi4s/plugin-template)
