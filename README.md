<div align="center">

# MOSFET

**Software Engineer · Full Stack · Systems**

*If it isn't almost impossible, it ain't that interesting.*

</div>

I build the whole thing. The database, the API on top of it, and the interface in front of that. Sometimes in C, because it's fun.

---

## What I build

| Area | What that means |
| :-- | :-- |
| **Full-stack products** | I own both ends, the API and the client that calls it |
| **Multi-role backends** | Authorization written from scratch |
| **Ticketing and workflow engines** | Real state machines, not status strings |
| **Native Windows tooling** | C++, WMI and COM, straight against the OS |
| **Rendering experiments** | C, from the ground up, no engine |

---

## Featured work

### Telos
**Project and task management platform** · [backend](https://github.com/MOSFET111/telos) · [frontend](https://github.com/MOSFET111/telos-fe)

An Express API and the React client built against its own spec. Both halves are mine.

- 37 route handlers across auth, projects, tasks and access control
- RBAC from scratch: roles, attributes, permissions, grants and resource-scoped assignments, resolved by a policy decision point
- Redis for production sessions and permission caching, with per-user and global invalidation
- Token-bucket rate limiting, Helmet, cookie sessions through Passport and bcrypt
- 22 Knex migrations, MySQL in production, SQLite for tests
- 148 Jest and Supertest tests across 25 files, unit and integration
- PDF contract uploads with MIME and size checks, served back only through the authenticated route

**The client:** 10 screens making 31 distinct calls across 21 endpoints, no mock data anywhere. One fetch wrapper with `credentials: 'include'`, so the HTTP-only session cookie does the auth and no token ever touches JS. A guard for signed-in routes, a second for owner-only screens. React 19, React Router 7, Tailwind v4, Vite, react-hook-form with zod on every form.

### DERN
**Multi-tenant service desk backend** · [code](https://github.com/MOSFET111/Dern)

Django 5.1 and DRF, built as an IT operations product.

- 23 endpoints and 7 models across three account types: client, technician, business
- Separate token auth per account type, on a custom user model
- Request lifecycle as a state machine: pending, in progress, finished, with a history trail
- Technician assignment endpoints that filter by who is already on a job

### RaySpinner
**Raycasting game in C** · [code](https://github.com/MOSFET111/RaySpinner)

A textured raycaster written from scratch on SDL2. 560 lines, one file, no engine.

- The raycasting loop from the ground up: a ray per screen column, perpendicular distance, wall height
- Procedurally generated wall textures, sampled per pixel
- Field of view, movement and rotation over a 9x9 grid
- Audio through SDL2_mixer

### DIAG *(in progress)*
**Native Windows diagnostic tool** · [code](https://github.com/MOSFET111/Diag)

C++20, about 1,100 lines, nothing outside the Windows SDK and the standard library.

- **Still to come:** report serialization, and the disk and battery collectors
- WMI and COM collectors for CPU, GPU, memory, BIOS and OS
- COM security setup, WQL queries, typed result parsing out of VARIANTs
- CLI argument parsing and structured logging

### GXChange *(in progress)*
**Marketplace front end** · [code](https://github.com/MOSFET111/GXChange)

Vue 3.5, vue-router and Tailwind v4. Five routed views and a component set I wrote for it.

### Smaller things

- **[to-do-app](https://github.com/MOSFET111/to-do-app)**: React 19 and Vite, hooks only, add, reorder and delete
- **[nix-config](https://github.com/MOSFET111/nix-config)**: my NixOS setup as a flake
- Responsive landing pages and earlier single-page sites

---

## Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=js,ts,nodejs,express,react,vue,tailwind,python,django,c,cpp,postgres,mysql,redis,docker,linux,git&perline=17" alt="stack" />

</div>

- **Everyday:** JavaScript, TypeScript, React, Node and Express, Python and Django
- **Data:** PostgreSQL, MySQL, SQLite, Knex, Redis
- **Systems:** C, C++20, Win32, WMI and COM, SDL2
- **Around it:** Docker, Linux, Git, NixOS

---

## GitHub

<div align="center">

<img height="160" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=MOSFET111&theme=tokyonight" alt="stats" />
<img height="160" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=MOSFET111&theme=tokyonight" alt="languages" />

</div>

---

## Currently digging into

- Engine internals, working through the Hazel and Kohi series in C and C++
- Permission models that stay fast when the rule set gets big
- Declarative system configuration with NixOS
- Query performance and schema design

---

<div align="center">

*I like building systems that scale. I also like knowing exactly why they work.*

</div>
