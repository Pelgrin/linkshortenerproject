---
applyTo: "app/**,components/**,data/**"
---

# Data fetching

- Fetch application data only in React Server Components. Do not fetch data in Client Components or through client-side effects, hooks, query libraries, or browser requests.
- Put all database query helpers in the project-root `data/` directory. Server Components must call these helpers to load data; keep query implementation out of component files.
- Data helpers should be focused, typed server-side functions that wrap Drizzle ORM queries using the shared database connection and schema. Keep database-specific query details inside the helpers and return values suitable for rendering.
- Do not use Drizzle ORM or raw SQL directly in Server Components or other UI components. Do not duplicate database queries at component call sites.
- Keep data helpers server-only and do not import them into Client Components or expose database access through client-callable endpoints as an alternative fetching path.
- Derive identity and enforce authorization on the server in accordance with the Clerk authentication instructions. Never trust a client-supplied user or resource ID as proof of authorization; scope queries to the authenticated user and verify resource permissions.
- Await data helpers from the Server Component that needs the data, and handle loading and errors using the existing App Router patterns. Do not hide query failures behind empty or success-shaped fallback data.
