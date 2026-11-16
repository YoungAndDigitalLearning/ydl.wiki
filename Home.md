<p align="center"><img src="https://raw.githubusercontent.com/YoungAndDigitalLearning/.github/main/images/branding/ydl-logo.svg" alt="Young & Digital Learning logo" width="220"></p>

# Young & Digital Learning — Project Wiki

<p align="center">
  <!-- Website Online/Offline -->
  <a target="_blank" rel="noopener noreferrer" href="https://younganddigitallearning.github.io/">
    <img src="https://img.shields.io/website?url=https%3A%2F%2Fyounganddigitallearning.github.io%2F&style=for-the-badge&logo=githubpages&label=Demo&up_message=online&down_message=offline" alt="Public interactive demo availability">
  </a>
  <!-- <a target="_blank" rel="noopener noreferrer" href="https://github.com/YoungAndDigitalLearning/younganddigitallearning.github.io/actions/workflows/deploy.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/YoungAndDigitalLearning/younganddigitallearning.github.io/deploy.yml?branch=main&style=for-the-badge&logo=githubactions&label=Demo%20Deploy" alt="Frontend demo deployment workflow status">
  </a> -->
  <!-- API Docs Online/Offline -->
  <a target="_blank" rel="noopener noreferrer" href="https://younganddigitallearning.github.io/ydl-api/">
    <img src="https://img.shields.io/website?url=https%3A%2F%2Fyounganddigitallearning.github.io%2Fydl-api%2F&style=for-the-badge&logo=swagger&label=API%20Docs&up_message=online&down_message=offline" alt="Archived API documentation availability">
  </a>
  </br>
  <!-- GitHub - Last commit -->
  <a target="_blank" rel="noopener noreferrer" href="https://github.com/YoungAndDigitalLearning/ydl/commits/feature/local-demo">
    <img src="https://img.shields.io/github/last-commit/YoungAndDigitalLearning/ydl/feature/local-demo?style=for-the-badge&logo=github&label=Last%20Commit" alt="Last commit on the local demo development branch">
  </a>
</p>

**A university software engineering project developed at Technische Universität Berlin (TU Berlin), in collaboration with the Sprach- und Kulturbörse (SKB).**

Young & Digital Learning combines an original **Vue 2 frontend**, a **Django REST Framework API**, and **MariaDB**. The legacy full-stack application has been restored for local demonstration using Docker Compose. The organization also provides an interactive **backend-free GitHub Pages demo** and an archived, **read-only Swagger API reference**.

<p align="center"><a href="https://younganddigitallearning.github.io/"><strong>Launch Interactive Demo</strong></a> · <a href="https://younganddigitallearning.github.io/ydl-api/"><strong>Browse Archived REST API</strong></a> · <a href="https://github.com/YoungAndDigitalLearning"><strong>Organization Portfolio</strong></a></p>

> **Project status:** Historical academic application and local restoration. Public demo accounts and sample content are fictional; the public Pages sites do not connect to a live Django backend.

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

## Academic context

- **Institution:** Technische Universität Berlin (TU Berlin)
- **Course:** Programming Lab: Social Networking (_Programmierpraktikum Soziale Netzwerke_)
- **Collaboration:** Sprach- und Kulturbörse (SKB)
- **Original project:** Academic full-stack web application, developed around 2018
- **Current presentation:** Local legacy restoration, fictional demonstration data, public static portfolio

The name also appears historically as _Y&D Learning_, _YD Learning_, or _Young And Digital Learning_.
