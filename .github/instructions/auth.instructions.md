---
applyTo: "**/*"
---

# Authentication

- Use Clerk (`@clerk/nextjs`) as the only authentication and session provider in this app. Do not add a different auth provider or implement authentication independently with custom passwords, sessions, cookies, or JWTs.
- Before generating or changing Clerk-related code, invoke and follow the `clerk-nextjs-patterns` skill in `.agents/skills/clerk-nextjs-patterns`. Consult the relevant reference for the code being changed and follow patterns compatible with the installed Clerk and Next.js versions.
- Use Clerk's server APIs to establish identity and protect server-rendered pages, Route Handlers, and Server Actions as appropriate. Use Clerk's client APIs only in Client Components. Middleware integration belongs in the existing `proxy.ts`; do not treat middleware alone as resource-level authorization.
- Keep public routes public where intended. Enforce authentication and authorization on the server at each protected resource or operation; UI visibility is not an access-control boundary.
- Derive the acting user's identity from Clerk on the server. Do not trust a user ID supplied by the client as proof of identity. Scope database reads and writes to the authenticated Clerk user and check resource permissions before returning or mutating data.
- Keep authorization decisions in Clerk-backed checks and application permission logic. Do not create a parallel user/session identity system or silently fall back to another auth mechanism if Clerk is unavailable.
