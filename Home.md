### Home

Ocelescope is a web framework for creating tools for object-centric process mining. It provides a web application that you can run locally and extend with additional modules.

#### What you can find in this wiki

- **Getting Started**: how to run Ocelescope using Docker
- **Architecture Overview**: how the frontend and backend work together
- **Core Concepts**: OCEL, filtering, inspection, resources, and visualizations
- **Contribution Guide**: how to work on the codebase and where to implement changes
- **Troubleshooting**: common issues when running locally

#### High level architecture

Ocelescope consists of:

- a TypeScript React frontend built with [Next.js](https://nextjs.org/)
- a Python backend built with [FastAPI](https://fastapi.tiangolo.com/)

Both parts can be extended with modules:

- frontend modules can add views to the main application
- backend modules can add new routes

Ocelescope is distributed as Docker images and runs using [Docker](https://www.docker.com/).

![Overall architecture](assets/OverallArchitecture.png)

#### Current features

- Import and export of OCEL
- Filtering of OCELs
- Inspection of OCELs
- Plugins that allow running standalone process mining programs inside the Ocelescope environment. Details on how to implement these are described on the [project page](https://www.ocelescope.org/plugins/).
