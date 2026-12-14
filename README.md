# ✈️ Aeroplan

**Management system for agricultural aerial application companies** (crop-dusting).
It replaces the paper forms and spreadsheets used to run day-to-day operations — flights, pilots, aircraft, chemicals and billing — with a single platform.

> 🔒 **Private source code.** This repository is a project showcase only. Live demo available on request.

<p align="center">
  <a href="https://www.youtube.com/watch?v=s6TnMlXVRbU"><img src="https://img.youtube.com/vi/s6TnMlXVRbU/maxresdefault.jpg" alt="Aeroplan: from flight log to invoice"></a>
  <br><sub>▶️ <b>Demo:</b> from flight log to invoice (click to watch on YouTube · Spanish audio)</sub>
</p>

---

## The problem

An aerial application company records every flight by hand: which pilot flew, which aircraft, over which crop, for which farmer, how many hours, which product was applied and how much to bill. On top of that come each pilot's logbook, license expirations and aircraft maintenance. With everything on paper, cross-checking that information takes hours and mistakes are expensive.

## Features

- 📋 **Flight and ground-crew logs**: fast entry of every flight with crop, area, applied product and flight time.
- 👨‍✈️ **Pilots**: digital logbook, licenses, ratings and expiration alerts.
- 🛩️ **Fleet and maintenance**: hours per aircraft, maintenance plans and part replacements.
- 🧪 **Chemicals**: stock control and tracking of what was applied in each treatment.
- 💰 **Accounts and billing**: balance per farmer, transactions, financial summary and cost per flight hour.
- 🗺️ **Map**: fields and on-site visit routes on an interactive map.
- 📄 **PDF and Excel reports** ready to send to clients.
- 🏢 **Multi-company**: several companies share the same system with fully isolated data, subscriptions and a platform admin panel.
- 🔐 **Per-user roles and permissions**, audit trail and remote session revocation.

## Video demos

| From flight log to invoice | Fleet up to date | Fields on the map |
| :---: | :---: | :---: |
| <a href="https://www.youtube.com/watch?v=s6TnMlXVRbU"><img src="https://img.youtube.com/vi/s6TnMlXVRbU/maxresdefault.jpg" alt="From flight log to invoice" width="260"></a> | <a href="https://www.youtube.com/watch?v=y7nL9-E2flE"><img src="https://img.youtube.com/vi/y7nL9-E2flE/maxresdefault.jpg" alt="Fleet up to date" width="260"></a> | <a href="https://www.youtube.com/watch?v=gvgFnYIBuGA"><img src="https://img.youtube.com/vi/gvgFnYIBuGA/maxresdefault.jpg" alt="Fields on the map" width="260"></a> |
| From recording a flight to billing the farmer | Hours, maintenance and parts for each aircraft | Fields and routes on the map |

## Architecture

```mermaid
flowchart LR
    U[User<br/>browser / phone] --> CF[Cloudflare Tunnel]
    CF --> FE[Frontend<br/>Next.js]
    CF --> API[REST API<br/>Spring Boot]
    API --> DB[(PostgreSQL)]
```

- The server exposes no ports to the internet: all traffic comes in through an outbound Cloudflare tunnel.
- Everything runs in Docker containers, with automated deployment from GitHub Actions.
- The database evolves through versioned migrations (Flyway).

## Tech stack

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3-6DB33F?style=flat&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js_15-000000?style=flat&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat&logo=cloudflare&logoColor=white)

- **Backend:** Java 21, Spring Boot 3, Spring Security with JWT, JPA, Flyway, Apache POI.
- **Frontend:** Next.js 15, React 19, TypeScript, Tailwind CSS, Zod, Leaflet (maps), jsPDF.
- **Quality:** 130+ automated test files — Vitest and Playwright on the frontend, JUnit with Testcontainers (real PostgreSQL) on the backend, and CI on every change.

## Status

In production.

---

Built by [Pedro Kazlauskas](https://github.com/PK4210).
