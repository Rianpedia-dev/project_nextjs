# Backend Structure Document

This document outlines the backend setup for the `project_nextjs` (codeguide-starter-fullstack) starter template. It covers how the system is built, how data is stored and accessed, the APIs that connect the frontend and backend, hosting choices, infrastructure bits, security steps, and how we keep everything running smoothly.

## 1. Backend Architecture

**Overall Design**
- We use Next.js as the main framework. It handles both page routing and server-side logic in a unified way.
- Server-side code lives in Next.js API Routes, so there’s no separate Node.js server—everything runs under the Next.js umbrella.
- We follow the App Router pattern. Pages, layouts, and API code each live in clearly defined folders under `/app`.
- We use TypeScript throughout, giving us end-to-end type safety from the UI layer down to the database.

**Scalability, Maintainability & Performance**
- **Scalability:** Next.js scales automatically on Vercel’s serverless platform. Each API route can grow independently under serverless functions.
- **Maintainability:** Code is organized into clear folders (`app`, `components`, `lib`, `db`, `drizzle`). Each responsibility (UI, logic, data, utilities) lives in its own place.
- **Performance:** Server-side rendering (SSR) and static site generation (SSG) are built in. We leverage Vercel’s edge network and built-in caching to minimize response times.

## 2. Database Management

**Database Technology**
- We use **PostgreSQL**, a reliable SQL database.
- We interact with PostgreSQL through **Drizzle ORM**, a modern, type-safe ORM that lets us define tables and queries in TypeScript.

**Data Structure & Access**
- Tables are defined in `/db/schema` using Drizzle’s schema definitions.
- At runtime, the Drizzle client is initialized in `/db/index.ts`, connecting to the database using credentials from environment variables.
- Migration files in `/drizzle` keep schema changes under version control.
- We follow basic practices:
  - Use parameterized queries through Drizzle to prevent SQL injection.
  - Keep sensitive connection details out of code by using `.env` files.
  - Enforce unique constraints (e.g., unique email addresses for users).

## 3. Database Schema

Below is a human-readable explanation of the main tables, followed by SQL statements to create them.

**Tables Overview**
- **users**: Stores each user’s basic profile and login credentials.
- **sessions**: Tracks active sessions for logged-in users.
- **accounts**: Keeps third-party OAuth or external account links (if used).

**SQL Schema (PostgreSQL)**

```sql
-- users table
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name TEXT,
  email TEXT NOT NULL UNIQUE,
  hashed_password TEXT NOT NULL,
  image TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- sessions table
CREATE TABLE sessions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  expires_at TIMESTAMP WITH TIME ZONE NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- accounts table
CREATE TABLE accounts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  provider TEXT NOT NULL,
  provider_account_id TEXT NOT NULL,
  access_token TEXT,
  refresh_token TEXT,
  expires_at TIMESTAMP WITH TIME ZONE,
  token_type TEXT,
  scope TEXT,
  id_token TEXT,
  session_state TEXT,
  UNIQUE(provider, provider_account_id)
);
```  

> Note: If you add other tables (e.g., verification tokens), follow the same pattern—define them in Drizzle and create matching migration files.

## 4. API Design and Endpoints

We use **RESTful** style API Routes built into Next.js. All endpoints live under `/app/api`.

**Authentication Endpoints**
- `POST /api/auth/register`  
  Registers a new user. Expects `name`, `email`, and `password` in the request body.
- `POST /api/auth/login`  
  Logs in a user. Expects `email` and `password`. Returns a session cookie on success.
- `POST /api/auth/logout`  
  Invalidates the current session, logging the user out.
- `GET /api/auth/session`  
  Returns the active session’s user info if the user is logged in.

**Protected Data Endpoints** (future/extendable)
- `GET /api/dashboard/data`  
  Example endpoint to fetch dashboard data from the database.

**How They Work Together**
1. The frontend sends login or registration requests to the `/api/auth` routes.  
2. The server uses Better Auth (configured in `/lib/auth.ts`) to handle password hashing, session creation, and cookie management.  
3. After login, the frontend stores the session cookie automatically. Subsequent calls to protected endpoints check that cookie and verify the session in the database.

## 5. Hosting Solutions

**Cloud Provider**
- We deploy to **Vercel**, the recommended platform for Next.js apps.

**Benefits of Vercel**
- **Serverless Functions:** Each API route scales on demand without extra setup.
- **Global CDN:** Static assets and pre-rendered pages are served from edge locations around the world.
- **Cost-Effective:** Free tier for small projects, and pay-as-you-go for usage beyond that.
- **Simple Workflow:** Connect your GitHub repo, and Vercel builds and deploys automatically on every push.

**Local Development**
- We use **Docker** and **docker-compose** to spin up a local PostgreSQL instance matching production. This ensures consistency and helps catch environment-specific issues early.

## 6. Infrastructure Components

- **Edge Network & CDN** (via Vercel): Caches static pages, images, and assets close to users for fast load times.
- **Serverless Functions** (Next.js API Routes): Automatically balanced by Vercel. No manual load balancer needed.
- **Database Migrations** (Drizzle): Ensures schema changes are tracked and applied reliably.
- **Caching Strategies**:
  - HTTP caching headers for static files.
  - ISR (Incremental Static Regeneration) or SWR/client caching for dynamic data (optional future enhancement).
- **Containerization**:
  - Dockerfile and `docker-compose.yml` for local environment consistency.

## 7. Security Measures

- **Authentication & Authorization**:
  - Better Auth handles password hashing (bcrypt) and secure session cookies.
  - Protected API routes verify sessions before returning data.
- **Data Encryption**:
  - All communication happens over HTTPS (enforced by Vercel in production).
  - Sensitive environment variables (database URL, auth secrets) are stored outside the code in Vercel’s environment settings or `.env` files locally.
- **Input Validation & Sanitization**:
  - Validate request payloads in API routes (e.g., check email format, password length).
  - Use Drizzle’s parameterized queries to prevent SQL injection.
- **Rate Limiting & Monitoring** (future):  
  - Consider adding rate-limiting middleware and a WAF (Web Application Firewall) to defend against brute-force and DDoS attacks.

## 8. Monitoring and Maintenance

**Performance & Error Monitoring**
- **Vercel Analytics:** Built-in overview of usage, build times, and errors.
- **Logs:** Serverless function logs available in Vercel’s dashboard.
- **Optional Tools:** You can integrate Sentry, Logflare, or Datadog for deeper insight and alerting.

**Maintenance Strategies**
- **Database Migrations:** Use Drizzle migration files to safely evolve the schema. Run migrations during deployment.
- **Dependency Updates:** Regularly update npm packages and run `npm audit` to catch vulnerabilities.
- **Automated Testing (Recommended):** Set up unit tests (Jest), integration tests, and end-to-end tests (Cypress) in a CI pipeline.
- **Automated Deployments:** Git-based deployment on Vercel ensures each change is deployed once tests pass.

## 9. Conclusion and Overall Backend Summary

The backend of `project_nextjs` is built around Next.js API Routes, Better Auth for secure user management, Drizzle ORM for type-safe database operations, and PostgreSQL for reliable data storage. Hosted on Vercel, this setup offers automatic scaling, global performance, and a smooth developer experience from local Docker development to production deployments.

Key takeaways:
- **Unified Framework:** Next.js powers both frontend and backend under one roof.
- **Type Safety:** TypeScript and Drizzle ORM reduce runtime errors.
- **Secure & Modular:** Better Auth and clear folder structure keep code easy to navigate and maintain.
- **Ready for Growth:** Whether you need more API endpoints, external integrations, or enhanced dev tooling, this foundation is built to expand.  

With this document, anyone—technical or not—should understand how the backend is structured, where each piece lives, and how they all work together to deliver a secure, scalable, and maintainable web application.