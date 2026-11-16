<p align="center"><img src="https://raw.githubusercontent.com/YoungAndDigitalLearning/.github/main/images/branding/ydl-logo.svg" alt="Young & Digital Learning logo" width="220"></p>

<h1 align="center">Young & Digital Learning — Project Wiki</h1>

<p align="center">
  <!-- Website Online/Offline -->
  <a target="_blank" rel="noopener noreferrer" href="https://younganddigitallearning.github.io/">
    <img src="https://img.shields.io/website?url=https%3A%2F%2Fyounganddigitallearning.github.io%2F&style=for-the-badge&logo=githubpages&label=Demo&up_message=online&down_message=offline" alt="Public interactive demo availability">
  </a>
  <!-- API Docs Online/Offline -->
  <a target="_blank" rel="noopener noreferrer" href="https://younganddigitallearning.github.io/ydl-api/">
    <img src="https://img.shields.io/website?url=https%3A%2F%2Fyounganddigitallearning.github.io%2Fydl-api%2F&style=for-the-badge&logo=swagger&label=API%20Docs&up_message=online&down_message=offline" alt="Archived API documentation availability">
  </a>
</p>

<p align="center">
  <!-- GitHub - Last commit -->
  <a target="_blank" rel="noopener noreferrer" href="https://github.com/YoungAndDigitalLearning/ydl/commits/feature/local-demo">
    <img src="https://img.shields.io/github/last-commit/YoungAndDigitalLearning/ydl/feature/local-demo?style=for-the-badge&logo=github&label=Last%20Commit" alt="Last commit on the local demo development branch">
  </a>
</p>

**A university software engineering project developed at Technische Universität Berlin (TU Berlin), in collaboration with the Sprach- und Kulturbörse (SKB).**

Young & Digital Learning combines an original **Vue 2 frontend**, a **Django REST Framework API**, and **MariaDB**. The legacy full-stack application has been restored for local demonstration using Docker Compose. The organization also provides an interactive **backend-free GitHub Pages demo** and an archived, **read-only Swagger API reference**.

<p align="center"><a href="https://younganddigitallearning.github.io/"><strong>Launch Interactive Demo</strong></a> · <a href="https://younganddigitallearning.github.io/ydl-api/"><strong>Browse Archived REST API</strong></a> · <a href="https://github.com/YoungAndDigitalLearning"><strong>Organization Portfolio</strong></a></p>

> **Project status:** Historical academic application and local restoration. Public demo accounts and sample content are fictional; the public Pages sites do not connect to a live Django backend.

> **Project preservation notice**
>
> This wiki documents both the original university project
> and its later restoration for portfolio demonstration.
> The public GitHub Pages application uses fictional,
> browser-local data and does not expose the historical
> Django backend.
>
> The restored source code is available on the
> [`feature/local-demo` branches](Repository-Guide).

## Explore the documentation

| Start here                                                                                                 | What you will find                                         |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| [Feature showcase](https://github.com/YoungAndDigitalLearning/ydl/wiki/Feature-Showcase)                   | Student, teacher, and mobile screenshots with explanations |
| [Architecture](https://github.com/YoungAndDigitalLearning/ydl/wiki/Project-Architecture)                   | Original full-stack system versus the static browser demo  |
| [Repository guide](https://github.com/YoungAndDigitalLearning/ydl/wiki/Repository-Guide)                   | Purpose of all five GitHub organization repositories       |
| [Frontend architecture](https://github.com/YoungAndDigitalLearning/ydl/wiki/Frontend-Architecture)         | Vue components, routes, Vuex, and API abstraction          |
| [Backend and REST API](https://github.com/YoungAndDigitalLearning/ydl/wiki/Backend-and-REST-API)           | Django apps, models, API groups, Swagger reference         |
| [Local development](https://github.com/YoungAndDigitalLearning/ydl/wiki/Local-Development)                 | Docker services, database migrations, fictional seed data  |
| [Public demo mode](https://github.com/YoungAndDigitalLearning/ydl/wiki/Public-Demo-Mode)                   | Browser-only mock data, local persistence, and reset       |
| [Deployment and hosting](https://github.com/YoungAndDigitalLearning/ydl/wiki/Deployment-and-Hosting)       | Vue Pages deployment and static API documentation          |
| [Screenshots and portfolio](https://github.com/YoungAndDigitalLearning/ydl/wiki/Screenshots-and-Portfolio) | Playwright screenshots, naming, and image locations        |
| [Historical server setup](https://github.com/YoungAndDigitalLearning/ydl/wiki/Historical-Server-Setup)     | Archived Ubuntu/Nginx/Gunicorn deployment context          |

## At a glance

```mermaid
flowchart LR
  subgraph Local["Local full-stack application"]
    V["Vue 2 frontend"] -->|"REST / JWT"| A["Django REST Framework"]
    A --> DB[("MariaDB")]
  end
  subgraph Public["Public GitHub Pages"]
    D["Interactive Vue demo"] --> M["Browser mock API"]
    S["Read-only Swagger UI"] --> O["Exported OpenAPI 2.0 JSON"]
  end
```

## Screenshot preview

<p align="center"><img src="https://raw.githubusercontent.com/YoungAndDigitalLearning/.github/main/images/screenshots/student/02-dashboard.png" alt="Student dashboard with course navigation and events" width="940"></p>

For the complete illustrated tour, see the [feature showcase](https://github.com/YoungAndDigitalLearning/ydl/wiki/Feature-Showcase).

## Project Versions

Young & Digital Learning is preserved in two development states:

| Version                       | Branch               | Description                                                                                                                    |
| ----------------------------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **Original academic project** | `main` / `master`    | Historical application source code from the university project, with updated documentation and repository links.               |
| **Restored local demo**       | `feature/local-demo` | Docker-based restoration, fictional sample data, frontend improvements, browser-based mock API, and GitHub Pages demo support. |

The original implementation has intentionally been kept separate from the later restoration work.

The public interactive demo is built from the restored frontend, while the Django backend remains available for local full-stack development.

**Development branches:**

- [Main project — local demo](https://github.com/YoungAndDigitalLearning/ydl/tree/feature/local-demo)
- [Frontend — local demo](https://github.com/YoungAndDigitalLearning/ydl-front/tree/feature/local-demo)
- [Backend — local demo](https://github.com/YoungAndDigitalLearning/ydl-api/tree/feature/local-demo)

For example, the Django `seed_demo.py` management command belongs to the restored backend branch and is not part of the original academic implementation.

## Academic context

- **Institution:** Technische Universität Berlin (TU Berlin)
- **Course:** Programming Lab: Social Networking (_Programmierpraktikum Soziale Netzwerke_)
- **Collaboration:** Sprach- und Kulturbörse (SKB)
- **Original project:** Academic full-stack web application, developed around 2018
- **Current presentation:** Local legacy restoration, fictional demonstration data, public static portfolio

The name also appears historically as _Y&D Learning_, _YD Learning_, or _Young And Digital Learning_.
