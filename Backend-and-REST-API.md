# ⚙️ Backend and REST API

The original backend is in [`ydl-api`](https://github.com/YoungAndDigitalLearning/ydl-api). It is a legacy **Python 3.6 / Django 2 / Django REST Framework** application, backed by MariaDB in the restored local environment.

## Important repository structure

```text
📦 ydl-api/
┣ 📂 ydl_api/
┃ ┣ 📄 manage.py
┃ ┣ 📂 api/
┃ ┃ ┣ 📄 models.py           # Users, courses, messages, resources, etc.
┃ ┃ ┣ 📄 serializers.py      # REST response shapes
┃ ┃ ┣ 📄 views.py            # ViewSets and endpoints
┃ ┃ ┣ 📄 urls.py
┃ ┃ ┣ 📂 migrations/
┃ ┃ ┗ 📂 management/commands/
┃ ┃   ┗ 📄 seed_demo.py      # Fictional repeatable sample content
┃ ┣ 📂 quiz/
┃ ┃ ┣ 📄 models.py
┃ ┃ ┣ 📄 serializers.py
┃ ┃ ┗ 📄 views.py
┃ ┗ 📂 ydl_api/
┃   ┣ 📄 settings.py
┃   └ 📄 urls.py
┣ 📂 api-docs/
┃ ┣ 📄 openapi.json           # Archived exported API contract
┃ ┣ 📄 index.html            # Static Swagger UI shell
┃ ┣ 📄 app.js
┃ ┗ 📂 vendor/               # Versioned Swagger UI runtime
┣ 📂 scripts/
┃ ┣ 📄 export_openapi.py
┃ ┗ 📄 prepare_api_docs.sh
┣ 📄 Pipfile
┗ 📄 Pipfile.lock
```

## Documented REST endpoint groups

The public **OpenAPI 2.0** export describes the original Django API. The major groups include:

| Group                | Representative paths                                             | Purpose                                      |
| -------------------- | ---------------------------------------------------------------- | -------------------------------------------- |
| Authentication       | `POST /token/auth/`, `/token/refresh/`, `/token/verify/`         | JWT-based session operations                 |
| Users and enrollment | `GET /users/`, `GET /users/{id}`, `PUT /students/{user}`         | User accounts and student course memberships |
| Courses              | `GET/POST /courses/`, `GET/PUT/PATCH/DELETE /courses/{id}`       | Course content and management                |
| Announcements        | `GET/POST /announcements/`                                       | News on the landing page                     |
| Forum                | `GET/POST /posts/`, `GET/PUT/PATCH/DELETE /posts/{id}`           | Discussions and posts                        |
| Messages             | `GET/POST /messages/`                                            | User messages                                |
| Quiz                 | `GET/POST /quiz/tests/`, `GET/PUT/PATCH/DELETE /quiz/tests/{id}` | Quiz definitions and tasks                   |
| Resources            | `GET/POST /resources/`, `/resources/{id}`                        | Learning materials                           |

These are **examples from the exported schema**, not a guarantee of secure or usable live endpoints. The archived schema can differ from features simulated in the latest browser-only demo.

<p align="center"><a href="https://younganddigitallearning.github.io/ydl-api/"><strong>Open Swagger Reference</strong></a> · <a href="https://younganddigitallearning.github.io/ydl-api/openapi.json"><strong>Download OpenAPI JSON</strong></a></p>

## Backend relationships

```mermaid
flowchart TD
  User["User"] --> Student["Student / course enrollment"]
  User --> Teacher["Teacher"]
  Teacher --> Course["Course"]
  Student --> Course
  Course --> Post["Forum posts"]
  Course --> Quiz["Quiz tests and tasks"]
  Course --> Event["Calendar entries"]
  Course --> Resource["Learning resources"]
  Post --> Reply["Replies / child posts"]
```

Conceptual relationships; refer to `models.py` for exact fields and Django relationships.

## Archived API documentation

The Swagger UI reference is generated from the locally running Django endpoint `/?format=openapi`, sanitized to use `api.example.invalid` as a non-operational host, and published as static JSON + UI files. **Try it out** is disabled. There is no public API server.

```mermaid
flowchart LR
  Local["Local Django /?format=openapi"] --> Export["export_openapi.py"]
  Export --> JSON["api-docs/openapi.json"]
  JSON --> Swagger["Read-only Swagger UI"]
  Swagger --> Pages["GitHub Pages /ydl-api/"]
```

## Important safety and maintenance notes

The historical backend is not a modern production-ready service. Some legacy endpoint permissions were permissive; do not expose it publicly without a dedicated security review and modernization. The static UI is safe as a **non-executable reference** only because no live backend is provided and submissions are disabled.

Do not publish old database dumps, real accounts, secrets, credentials or environment files.

**Next:** [Local development](https://github.com/YoungAndDigitalLearning/ydl/wiki/Local-Development) · [Deployment and hosting](https://github.com/YoungAndDigitalLearning/ydl/wiki/Deployment-and-Hosting)
