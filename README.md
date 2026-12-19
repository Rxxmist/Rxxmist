<div align="center">

<h1>Rxxmis</h1>

<sub>DEVOPS ENGINEERING &nbsp; / &nbsp; INFRASTRUCTURE &nbsp; / &nbsp; AUTOMATION</sub>

<br />
<br />

<strong>From source code to reliable systems.</strong>

<br />

<em>Curious about how software is built, deployed, and operated.</em>

<br />
<br />

<a href="#current-build">Current build</a> &nbsp;·&nbsp;
<a href="#engineering-toolkit">Toolkit</a> &nbsp;·&nbsp;
<a href="#engineering-direction">Direction</a>

</div>

---

## Current build

### Finance Core

![Status: Early development](https://img.shields.io/badge/STATUS-EARLY%20DEVELOPMENT-0D9488?style=flat-square&labelColor=1E293B)
![Architecture: Local-first](https://img.shields.io/badge/ARCHITECTURE-LOCAL--FIRST-2563EB?style=flat-square&labelColor=1E293B)

An offline-first personal finance application for Android and iOS, designed to give users more control over their financial data.

The planned product brings together multi-currency accounts, customizable categories, transaction tracking, budgets, analytics, recurring payments and optional cloud synchronization.

**Target architecture**

```mermaid
flowchart LR
    mobile["Flutter / Dart"] --- local[("SQLite / Drift")]
    mobile -. Optional sync .-> api["FastAPI / Python"]
    api --- db[("PostgreSQL")]
```

| Layer | Planned technologies |
| :--- | :--- |
| Client & local storage | Flutter · Dart · SQLite · Drift |
| API & persistence | Python · FastAPI · PostgreSQL |
| Data access & migrations | SQLAlchemy · Alembic |
| Delivery & infrastructure | Docker Compose · GitHub Actions |

I'm using Finance Core as a hands-on engineering project to learn how architecture, testing, data integrity, deployment, and infrastructure fit together across a complete application lifecycle.

## Engineering toolkit

Tools in my current development environment and hands-on exploration:

<p>
  <img alt="Git" src="https://img.shields.io/badge/Git-1E293B?style=for-the-badge&logo=git&logoColor=F05032" />
  <img alt="GitHub" src="https://img.shields.io/badge/GitHub-1E293B?style=for-the-badge&logo=github&logoColor=FFFFFF" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-1E293B?style=for-the-badge&logo=docker&logoColor=2496ED" />
  <img alt="Python" src="https://img.shields.io/badge/Python-1E293B?style=for-the-badge&logo=python&logoColor=FFD343" />
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-1E293B?style=for-the-badge&logo=flutter&logoColor=54C5F8" />
  <img alt="macOS" src="https://img.shields.io/badge/macOS-1E293B?style=for-the-badge&logo=apple&logoColor=FFFFFF" />
</p>

## Engineering direction

I'm developing my skills in DevOps with a focus on understanding systems, not just assembling tools.

```text
$ engineering --focus

  FOUNDATION     Linux · Networking · Git · Shell
  AUTOMATION     Python · Containers · CI/CD
  SYSTEMS        Backend · Databases · Architecture
  INFRASTRUCTURE Cloud · IaC · Kubernetes
  RELIABILITY    Observability · Security · Recovery
```

My long-term goal is to design, automate, and operate reliable infrastructure while continuing to improve my technical English and deepen my understanding of software engineering.

---

<div align="center">

<samp>BUILD. UNDERSTAND. IMPROVE.</samp>

<sub>Every project is an opportunity to become a better engineer.</sub>

</div>

