# 📦 Repository Guide

All project repositories are under the [YoungAndDigitalLearning organization](https://github.com/YoungAndDigitalLearning). The organization profile is the visual portfolio; this wiki documents architecture, development and hosting in more depth.

## All organization repositories

| Repository                                                                                                          | Purpose                                              | Maintains                                                                                        |
| ------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| [`.github`](https://github.com/YoungAndDigitalLearning/.github)                                                     | Organization profile and shared documentation assets | `profile/README.md`, branding, portfolio screenshots                                             |
| [`ydl`](https://github.com/YoungAndDigitalLearning/ydl)                                                             | Main integration repository                          | Docker Compose, Dockerfiles, submodule commit pointers, Playwright screenshot tooling            |
| [`ydl-front`](https://github.com/YoungAndDigitalLearning/ydl-front)                                                 | Vue 2 source repository                              | Components, router, Vuex store, mock adapter, Webpack build                                      |
| [`ydl-api`](https://github.com/YoungAndDigitalLearning/ydl-api)                                                     | Django REST API source                               | Models, migrations, serializers, API endpoints, seeded demo data, archived OpenAPI documentation |
| [`younganddigitallearning.github.io`](https://github.com/YoungAndDigitalLearning/younganddigitallearning.github.io) | Organization GitHub Pages site                       | Published static artifacts of the frontend demo, not a separate frontend source fork             |

## Organization layout

```text
📦 YoungAndDigitalLearning/
┣ 📂 .github/                         # Organization profile and portfolio media
┃ ┣ 📂 profile/
┃ ┃ ┗ 📄 README.md
┃ ┗ 📂 images/
┃   ┣ 📂 branding/
┃   ┗ 📂 screenshots/
┣ 📂 ydl/                             # Main integration repository
┃ ┣ 📂 ydl-front/                     # Git submodule
┃ ┣ 📂 ydl-api/                       # Git submodule
┃ ┣ 📂 screenshots/                   # Playwright captures
┃ ┣ 📂 docker/                        # Legacy runtime containers
┃ ┗ 📄 compose.yaml
┣ 📂 ydl-front/                       # Standalone Vue source repository
┣ 📂 ydl-api/                         # Standalone Django source repository
┗ 📂 younganddigitallearning.github.io/ # Published Vue static build
```

This is a conceptual view of **separate Git repositories**; the organization is not a single filesystem folder on GitHub.

## Submodules and pinned revisions

The main [`ydl`](https://github.com/YoungAndDigitalLearning/ydl) repository stores **commit pointers** to `ydl-front` and `ydl-api`. Even if their working branches are both named `feature/local-demo`, a parent Git commit pins a specific revision rather than a moving branch name.

```mermaid
flowchart TD
  Y["ydl integration repository"] -->|"gitlink: pinned commit"| F["ydl-front repository"]
  Y -->|"gitlink: pinned commit"| A["ydl-api repository"]
  F --> FD["Vue application and mock demo"]
  A --> AD["Django API and OpenAPI snapshot"]
```

Clone the integration repository with both submodules:

```bash
git clone --branch feature/local-demo --recurse-submodules \
  https://github.com/YoungAndDigitalLearning/ydl.git
cd ydl
git submodule status
```

Submodules may appear in a **detached HEAD** state after a fresh clone: this is normal for pinned revisions. When developing, check out the intended branch _inside each submodule_ and push the changed submodule repositories before committing the updated pointers in `ydl`.

## Where documentation belongs

- **`.github/profile/README.md`:** Screenshots and short portfolio introduction.
- **`ydl/README.md`:** First-time contributor orientation and local run commands.
- **`ydl-front/README.md` / `ydl-api/README.md`:** Component-specific implementation notes.
- **`ydl` Wiki:** Architectural reasoning, workflows, feature walkthroughs and historical context.
- **Pages repository README:** Explains the published static build and deployment.

**Next:** [Project architecture](https://github.com/YoungAndDigitalLearning/ydl/wiki/Project-Architecture) · [Local development](https://github.com/YoungAndDigitalLearning/ydl/wiki/Local-Development)
