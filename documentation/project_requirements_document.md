# Project Requirements Document (PRD)

## 1. Project Overview

**What it is:**

`project_nextjs` (a.k.a. `codeguide-starter-fullstack`) is a full-stack starter template built on Next.js. It provides a secure authentication system, a protected dashboard, a rich library of UI components, type-safe database interactions, theming support, and containerization out of the box. The goal is to give developers a solid foundation so they can launch new web applications quickly without reinventing core functionality.

**Why we’re building it:**

We want teams to skip the repetitive setup of authentication, styling, database configuration, and deployment. By pre-wiring best practices—like TypeScript safety, ESLint/Prettier formatting, and Docker for local development—this template reduces initial overhead and encourages maintainable, scalable code from day one. Success is measured by how quickly a developer can clone, configure environment variables, and start building real features on top of this base.

---

## 2. In-Scope vs. Out-of-Scope

### In-Scope (Version 1)

- User registration, login, and session management via **Better Auth**.
- A **protected dashboard** page that only authenticated users can access.
- Integration of **shadcn/ui** component library for buttons, forms, modals, etc.
- Type-safe database layer using **Drizzle ORM** with a **PostgreSQL** backend.
- Theme support (light/dark/system) through **next-themes** and **Tailwind CSS**.
- Modular project structure (`app/`, `components/`, `lib/`, `db/`, `drizzle/`).
- Docker and Docker Compose setup for local development (including Postgres).
- Deployment-optimized configuration for **Vercel**.
- Code linting and formatting via **ESLint** and **Prettier**.

### Out-of-Scope (Planned for Later)

- Dynamic data retrieval on the dashboard (it currently uses static JSON).
- Password reset, email verification, or multi-factor authentication.
- Comprehensive testing suite (unit, integration, end-to-end).
- Advanced state-management library (Zustand, Redux, etc.).
- CI/CD pipelines beyond simple Vercel deployment.
- In-depth performance tuning (beyond default Next.js optimizations).
- Expanded theming beyond light/dark (e.g., custom color palettes).

---

## 3. User Flow

**Onboarding & Authentication:**
A new user lands on the public **Sign In** or **Sign Up** page. They enter their credentials into a form built with `shadcn/ui` components. When they submit, the credentials go to a Next.js API route powered by Better Auth. If the signup or login succeeds, the user receives a session cookie and is automatically redirected to the **Dashboard**.

**Using the Dashboard:**
Once authenticated, the user sees a layout with a left-hand **sidebar** and a main content area. The sidebar lets them navigate or log out. The main area currently displays static data in tables or cards as a placeholder for future dynamic data. A **theme toggle** in the header switches between light and dark modes and stores the preference for future visits. Clicking **Sign Out** clears the session and returns them to the Sign In screen.

---

## 4. Core Features

- **Authentication Module**: Sign up, sign in, sign out, session cookies, and protected routes using Better Auth.
- **Protected Dashboard**: Server- and client-guarded pages that only render content for authenticated users.
- **UI Component Library**: Pre-built, accessible components from shadcn/ui (buttons, forms, dialogs, tables).
- **Theming**: Light/dark/system theme switching via next-themes and Tailwind CSS utilities.
- **Database Layer**: Drizzle ORM schemas and type-safe queries against PostgreSQL.
- **API Routes**: Next.js API endpoints handling auth workflows and (future) data operations.
- **Developer Tooling**: ESLint, Prettier, TypeScript, and a consistent folder structure.
- **Containerization**: Dockerfile and docker-compose for local Postgres and app services.
- **Deployment Config**: Vercel-friendly build and environment-variable setup.

---

## 5. Tech Stack & Tools

**Frontend**:
- Next.js (App Router)
- React 18+ (Functional components)
- TypeScript
- Tailwind CSS
- shadcn/ui (Radix UI + Tailwind)
- next-themes

**Backend**:
- Next.js API Routes (Node.js runtime)
- Better Auth (authentication)
- Drizzle ORM (Type-safe DB client)
- PostgreSQL (relational database)

**Tooling & Deployment**:
- Docker & Docker Compose
- Vercel (hosting)
- ESLint & Prettier (code quality)
- `.env` files for environment variables

---

## 6. Non-Functional Requirements

- **Performance**: Initial page loads under 200ms on moderate connections. API calls under 100ms.
- **Security**: All passwords hashed. HTTPS enforced in production. Environment variables for secrets. OWASP best practices.
- **Scalability**: Stateless Next.js APIs and containerized services; easy horizontal scaling.
- **Usability & Accessibility**: WCAG AA compliance for color contrast, keyboard navigation, and ARIA roles. Responsive design for mobile and desktop.
- **Reliability**: Graceful error pages for 404/500. Session expiry handled cleanly.
- **Maintainability**: Clear folder structure, consistent linting, and thorough TypeScript coverage.

---

## 7. Constraints & Assumptions

- Assumes availability of Node.js v18+ and PostgreSQL v14+ in dev and production.
- Relies on Better Auth being maintained and compatible with Next.js App Router.
- Planned deployment to Vercel but Docker-based servers should work elsewhere.
- Environment variable management via `.env` or cloud secrets is in place.
- Developers will run `npm run dev` or `docker-compose up` to start the app locally.

---

## 8. Known Issues & Potential Pitfalls

- **Static Dashboard Data**: Currently uses `data.json`. Plan to swap in real DB queries once the schema is extended.
- **API Validation**: Input schemas are not enforced. Recommendation: introduce Zod (or similar) for request validation.
- **Error Handling**: API error responses are basic. Suggest standardizing error format (status code + JSON message).
- **Env Misconfiguration**: Missing or incorrect `.env` values can break the app on startup. Provide a clear `.env.example`.
- **Authentication Edge Cases**: No password reset or account recovery flows exist—will need planning in v2.

*Quick Mitigation Ideas:*
- Add Zod schemas in API routes for request validation.
- Create a middleware to catch and format errors consistently.
- Enhance the Docker Compose file with health checks for Postgres.
- Document common `.env` pitfalls in a README section.

---

**End of PRD**

This document defines the scope, user flow, features, and technical guidelines clearly to guide all subsequent design and development artifacts. Let’s use it as the single source of truth for building and extending `codeguide-starter-fullstack`.