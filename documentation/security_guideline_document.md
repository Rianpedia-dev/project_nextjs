# Security Guidelines for `project_nextjs` (codeguide-starter-fullstack)

This document outlines security best practices tailored to the `project_nextjs` starter template. It synthesizes Core Security Principles with the project’s existing architecture, technologies, and workflows to ensure a robust, defense-in-depth posture.

---

## 1. Secure Authentication & Access Control

### 1.1. Authentication Hardening

- Enforce strong password policies:
  - Minimum length of 12 characters.
  - Require a mix of uppercase, lowercase, digits, and symbols.
  - Prevent reuse of previous passwords (store password history hashes).
- Use a modern hashing algorithm (e.g., Argon2id or bcrypt with work factor ≥12) via Better Auth’s configuration.
- Implement account lockouts or exponential back-off after consecutive failed logins to mitigate brute-force attacks.
- Add email verification on sign-up flows to confirm ownership and prevent fake accounts.

### 1.2. Session Management

- Switch to signed, HttpOnly, Secure cookies for session tokens:
  - Set `Secure; HttpOnly; SameSite=Strict`.
  - Enforce short idle timeouts (e.g., 15 min) and absolute timeouts (e.g., 8 h).
- Rotate session identifiers upon privilege elevation (e.g., after MFA or role changes).  
- Provide explicit logout endpoints that revoke sessions on the server side.

### 1.3. Multi-Factor Authentication (MFA)

- Offer TOTP-based MFA (e.g., Google Authenticator) for high-risk or admin accounts.
- Store MFA secrets encrypted at rest and require validation on every login or sensitive action.

### 1.4. Role-Based Access Control (RBAC)

- Define roles (e.g., `user`, `admin`) in your Drizzle schema.
- Enforce server-side permission checks in each API route and getServerSideProps/client component.
- Principle of least privilege: only grant access to routes/data strictly needed by each role.

---

## 2. Input Handling & Output Encoding

### 2.1. Server-Side Validation

- Use schema validation (e.g., Zod) for all API inputs:
  ```ts
  const loginSchema = z.object({
    email: z.string().email(),
    password: z.string().min(12)
  });
  ```
- Validate request payloads before invoking Better Auth, database queries, or business logic.

### 2.2. Preventing Injection Attacks

- Always use prepared statements or Drizzle ORM’s query builder to parameterize SQL.
- Never interpolate user input directly into raw SQL or shell commands.

### 2.3. Cross-Site Scripting (XSS) Mitigation

- Escape or sanitize any user-supplied strings rendered in React components.
- Enable a strict Content Security Policy (CSP) in HTTP response headers:
  ```
  Content-Security-Policy: default-src 'self';
    script-src 'self';
    style-src 'self' 'unsafe-inline';
    img-src 'self' data:;
  ```

### 2.4. Secure Redirects

- Maintain an allow-list of valid redirect URLs.
- Reject or sanitize any `redirect` query parameter not on the list.

---

## 3. Data Protection & Privacy

### 3.1. Encryption in Transit & at Rest

- Enforce HTTPS with TLS 1.2+ for all client/server and internal API calls.
- Configure Vercel or your reverse proxy to redirect HTTP → HTTPS.
- Enable PostgreSQL’s SSL mode and verify certificates.

### 3.2. Secrets Management

- Remove all secrets from `.env` files in source control.  
- Use a secrets manager (AWS Secrets Manager, HashiCorp Vault) for production keys.
- Rotate secrets regularly and upon personnel changes.

### 3.3. Minimizing PII Exposure

- Only request and store essential user attributes.
- Mask or truncate PII in logs (never log full emails or SSNs).
- Implement a data retention policy and secure deletion for stale user data.

---

## 4. API & Service Security

### 4.1. Endpoint Hardening

- Apply authentication middleware on every API route under `/app/api`.
- Reject unexpected HTTP methods; explicitly allow only GET, POST, PUT, DELETE as needed.

### 4.2. Rate Limiting & Throttling

- Integrate a rate-limiter (e.g., Redis‐backed) for authentication and sensitive endpoints.
- Block or slow down high-frequency IPs to mitigate DoS and brute-force.

### 4.3. CORS Configuration

- Set `Access-Control-Allow-Origin` strictly to your front-end domain(s).
- Disallow credentials from untrusted origins.  

### 4.4. API Versioning

- Prefix critical endpoints with `/v1/` to allow safe evolution and deprecation.

---

## 5. Web Application Security Hygiene

### 5.1. CSRF Protection

- Use anti-CSRF tokens (e.g., `next-csrf`) on all state-changing requests.
- Set `SameSite=Strict` on cookies to reduce cross-site leaks.

### 5.2. Security Response Headers

- `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `Referrer-Policy: no-referrer-when-downgrade`

### 5.3. Secure Client-Side Storage

- Avoid storing tokens or PII in `localStorage` or `sessionStorage`.
- Prefer HttpOnly, Secure cookies for authentication data.

---

## 6. Infrastructure & Configuration Management

### 6.1. Docker & Container Hardening

- Use minimal base images (e.g., `node:20-alpine`).
- Run containers as non-root users.
- Scan images for known vulnerabilities (e.g., `Trivy`).

### 6.2. Configuration Drift & Updates

- Regularly apply security patches to OS packages and npm dependencies.
- Automate dependency scans (e.g., `npm audit`, GitHub Dependabot).

### 6.3. Disable Debug in Production

- Ensure `NODE_ENV=production` in Vercel or Docker.
- Remove or gate logs that may expose internal stack traces.

---

## 7. Dependency Management

- Maintain a lockfile (`package-lock.json`) and commit it.
- Audit transitive dependencies monthly and upgrade proactively.
- Remove unused packages to minimize the attack surface.

---

## 8. Continuous Testing & Monitoring

- Integrate unit tests for authentication logic, input validators, and database interactions.
- Use E2E tests (Cypress/Playwright) for key user flows (sign-up, sign-in, dashboard access).
- Implement runtime monitoring and alerting (e.g., Sentry for error tracking).

---

## 9. Next Steps & Recommendations

1. **Adopt Zod schemas** for all API route inputs/outputs.
2. **Implement MFA** for admin roles and sensitive operations.
3. **Conduct periodic security audits** and penetration tests.
4. **Automate CI/CD** to run linting, tests, and vulnerability scans on every pull request.
5. **Review and refine CSP** after adding third-party integrations.

By following these guidelines, `project_nextjs` will benefit from a layered, secure foundation ready for production deployment and future growth.
