# MOSFET

**Software Engineer • Full Stack • Systems**

I build the whole thing: the database, the API on top of it, and the interface in front of that. Sometimes in C, because it is fun.

---

## What I Build

- Full-stack products where I own both ends, the API and the client that calls it
- Multi-role backends with authorization written from scratch
- Ticketing and workflow engines with real state machines
- Native Windows tooling in C++ (WMI, COM, hardware)
- Raycasting and rendering experiments in C
- Whatever the problem actually needs

If it is not almost impossible, it Ain't that interesting.

---

## Featured Work

### Telos: project and task management platform

A real product with two halves, both mine: an Express API, and the React client built against its own spec.

**Backend** · [telos](https://github.com/MOSFET111/telos)

- 37 route handlers across auth, projects, tasks and access control
- RBAC from scratch: roles, attributes, permissions, grants and resource-scoped assignments, resolved by a policy decision point
- Redis for production sessions and for permission caching, with per-user and global invalidation
- Token-bucket rate limiting, Helmet, cookie sessions through Passport and bcrypt
- 22 Knex migrations, MySQL in production, SQLite for tests
- 148 Jest and Supertest tests across 25 files, unit and integration
- PDF contract uploads with MIME and size checks, served back only through the authenticated route

**Frontend** · [telos-fe](https://github.com/MOSFET111/telos-fe)

- 10 screens making 31 distinct calls across 21 API endpoints. No mock data anywhere in it.
- One fetch wrapper with `credentials: 'include'`, so the HTTP-only session cookie does the auth. No tokens in JS.
- A guard for signed-in routes, and a second one for owner-only screens
- React 19, React Router 7, Tailwind v4, Vite, react-hook-form with zod on every form

### DERN: multi-tenant service desk backend

Django 5.1 and DRF, built as an IT operations product. [Code](https://github.com/MOSFET111/Dern)

- 23 endpoints and 7 models across three account types: client, technician, business
- Separate token auth per account type, on a custom user model
- Request lifecycle as a state machine: pending, in progress, finished, with a history trail
- Technician assignment endpoints that filter by who is already on a job

### DIAG: native Windows diagnostic tool (in progress)

C++20, about 1,100 lines, nothing outside the Windows SDK and the standard library. [Code](https://github.com/MOSFET111/Diag)

- Still building: report serialization, and the disk and battery collectors
- WMI and COM collectors for CPU, GPU, memory, BIOS and OS
- COM security setup, WQL queries, typed result parsing out of VARIANTs
- CLI argument parsing and structured logging

### RaySpinner: raycasting game in C

A textured raycaster written from scratch on SDL2. 560 lines, one file, no engine. [Code](https://github.com/MOSFET111/RaySpinner)

- The raycasting loop from the ground up: ray casting per screen column, perpendicular distance, wall height
- Procedurally generated wall textures, sampled per pixel
- Field of view, movement and rotation over a 9x9 map grid
- Audio through SDL2_mixer

### GXChange: marketplace front end (in progress)

Vue 3.5, vue-router and Tailwind v4: five routed views and a component set I wrote for it. [Code](https://github.com/MOSFET111/GXChange)

### Smaller things

- **[to-do-app](https://github.com/MOSFET111/to-do-app)**: React 19 and Vite, hooks only, add, reorder and delete tasks
- **[nix-config](https://github.com/MOSFET111/nix-config)**: my NixOS setup as a flake
- Responsive landing pages and earlier single-page sites

---

## Stack

![Stack](https://skillicons.dev/icons?i=js,ts,nodejs,express,react,vue,tailwind,python,django,c,cpp,postgres,mysql,redis,docker,linux,git&perline=17)

- **Everyday:** JavaScript, TypeScript, React, Node and Express, Python and Django
- **Data:** PostgreSQL, MySQL, SQLite, Knex, Redis
- **Systems:** C, C++20, Win32, WMI and COM, SDL2
- **Around it:** Docker, Linux, Git, NixOS

---

## GitHub Stats

<table>
  <tr>
    <td><img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=MOSFET111&theme=tokyonight" alt="GitHub stats" /></td>
    <td><img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=MOSFET111&theme=tokyonight" alt="Top languages" /></td>
  </tr>
</table>

---

## Currently digging into

- Engine internals, working through the Hazel and Kohi engine series in C and C++
- Permission models that stay fast when the rule set gets big
- Declarative system configuration with NixOS
- Query performance and schema design

---

> I like building systems that scale. I also like knowing exactly why they work.
