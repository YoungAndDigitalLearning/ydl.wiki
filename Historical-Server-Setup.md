# 🕰️ Historical Server Setup (Archive)

The original Young & Digital Learning project was designed for a self-managed Linux server. The existing 2018-era instructions document work with **Python 3.6**, **Node.js 10**, **MariaDB**, **Nginx**, **Gunicorn** and **Supervisor**.

> **Historical documentation only — do not run these commands unchanged on a modern public server.** Some referenced package repositories, installation scripts, dependencies and runtime versions are outdated or unsupported. The restored Django 2 application should remain local unless it undergoes security review and modernization.

## Legacy deployment model

```mermaid
flowchart TD
  Visitor["Browser"] --> Nginx["Nginx web server / reverse proxy"]
  Nginx --> Vue["Built Vue static files"]
  Nginx --> Gunicorn["Gunicorn / Django WSGI"]
  Gunicorn --> Django["Django REST Framework"]
  Django --> Maria[("MariaDB")]
  Supervisor["Supervisor"] -.-> Gunicorn
```

This is a conceptual reconstruction of the original hosting layout from the archived instructions, not an audited production deployment diagram.

## Original material preserved in source repositories

- [Server-setup-manual.md](https://github.com/YoungAndDigitalLearning/ydl-api/blob/master/Server-setup-manual.md) — Long-form historical operating-system and software installation notes.
- [ServerSetup.md](https://github.com/YoungAndDigitalLearning/ydl-api/blob/master/ServerSetup.md) — Shorter backend initialization notes.
- [Setup.md](https://github.com/YoungAndDigitalLearning/ydl-front/blob/master/Setup.md) — Original Vue/Node frontend build notes.

These files remain useful as **technical history**, not as instructions for today's local restoration. They include deprecated dependencies and some example commands with outdated conventions.

## Current alternatives

| Purpose                                            | Use instead                                                                                                    |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Run the entire application locally                 | [Local Development](https://github.com/YoungAndDigitalLearning/ydl/wiki/Local-Development) with Docker Compose |
| Demonstrate student and teacher workflows publicly | [Public Demo Mode](https://github.com/YoungAndDigitalLearning/ydl/wiki/Public-Demo-Mode)                       |
| Explore the original backend contract              | [Archived API Documentation](https://younganddigitallearning.github.io/ydl-api/)                               |
| Understand the static deployment                   | [Deployment and Hosting](https://github.com/YoungAndDigitalLearning/ydl/wiki/Deployment-and-Hosting)           |

Do not expose historic private files, SQL dumps, environment variables, credentials or unreviewed admin endpoints in any public deployment.
