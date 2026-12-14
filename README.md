# ✈️ Aeroplan

**Sistema de gestión para empresas de aeroaplicación agrícola** (fumigación aérea de cultivos).
Reemplaza las planillas en papel y las hojas de cálculo con las que se maneja el día a día de la operación: vuelos, pilotos, aviones, productos y cobros, en un solo lugar.

> 🔒 **Código privado.** Este repositorio es solo una presentación del proyecto. Demo disponible a pedido.

<!-- CAPTURA PRINCIPAL: dashboard o video corto de demo -->
<!-- ![Aeroplan](./img/demo.gif) -->

---

## El problema

Una empresa de aeroaplicación registra cada vuelo a mano: qué piloto voló, en qué avión, sobre qué cultivo y para qué productor, cuántas horas, qué producto aplicó y cuánto le tiene que cobrar. A eso se suman el libro de vuelo de cada piloto, el vencimiento de licencias y el mantenimiento de los aviones. Con todo en papel, cruzar esa información lleva horas y los errores se pagan caros.

## Qué hace

- 📋 **Planillas de vuelo y de operador**: carga rápida de cada vuelo con cultivo, zona, producto aplicado y tiempo de vuelo.
- 👨‍✈️ **Pilotos**: libro de vuelo digital, licencias, habilitaciones y avisos de vencimiento.
- 🛩️ **Flota y mantenimiento**: horas por avión, planes de mantenimiento y cambio de piezas.
- 🧪 **Productos químicos**: control de stock y de lo aplicado en cada tratamiento.
- 💰 **Cuentas y cobros**: saldo por productor, movimientos, balance y costo por hora de vuelo.
- 🗺️ **Recorridos**: visitas a campo sobre mapa.
- 📄 **Reportes en PDF y Excel** listos para mandar al cliente.
- 🏢 **Multi-empresa**: varias empresas usan el mismo sistema con sus datos totalmente separados, con suscripciones y un panel de administración de plataforma.
- 🔐 **Roles y permisos** por usuario, auditoría de acciones y cierre de sesiones a distancia.

## Capturas

_Próximamente._

<!-- Agregar 3 o 4 capturas: dashboard, planilla de vuelo, libro del piloto, reporte PDF -->

## Arquitectura

```mermaid
flowchart LR
    U[Usuario<br/>navegador / celular] --> CF[Cloudflare Tunnel]
    CF --> FE[Frontend<br/>Next.js]
    CF --> API[API REST<br/>Spring Boot]
    API --> DB[(PostgreSQL)]
```

- El servidor no expone ningún puerto a internet: todo el tráfico entra por un túnel saliente de Cloudflare.
- Todo corre en contenedores Docker, con despliegue automático desde GitHub Actions.
- La base de datos evoluciona con migraciones versionadas (Flyway).

## Stack

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3-6DB33F?style=flat&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js_15-000000?style=flat&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat&logo=cloudflare&logoColor=white)

- **Backend:** Java 21, Spring Boot 3, Spring Security con JWT, JPA, Flyway, Apache POI.
- **Frontend:** Next.js 15, React 19, TypeScript, Tailwind CSS, Zod, Leaflet (mapas), jsPDF.
- **Calidad:** más de 130 archivos de pruebas automáticas — Vitest y Playwright en el frontend, JUnit con Testcontainers (PostgreSQL real) en el backend, y CI en cada cambio.

## Estado

En producción.

---

Desarrollado por [Pedro Kazlauskas](https://github.com/PK4210).
