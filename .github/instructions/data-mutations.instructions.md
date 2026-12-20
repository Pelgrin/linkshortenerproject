---
applyTo: "app/**,components/**,data/**,actions/**"
---

# Data mutations

- Perform all application data mutations through Next.js Server Actions. Do not mutate data from Client Components, Route Handlers, or other request paths.
- Invoke Server Actions from Client Components in response to user interactions. Keep the action boundary explicit; do not call database helpers from Client Components.
- Give every Server Action strict, explicit TypeScript argument types. Do not accept `FormData` or use a `FormData` type; map form fields to a typed input object before calling the action.
- Validate every value received by a Server Action with a Zod schema on the server before using it. Treat all client-provided values as untrusted, even when the caller uses TypeScript types.
- Keep Server Actions focused on input validation, Clerk-backed identity and authorization checks, and coordinating the operation. Derive the acting user's identity on the server; never trust a client-supplied user ID.
- Put database mutation helpers in the project-root `data/` directory. Helpers must use the shared database connection and schema to wrap Drizzle ORM queries, and must enforce resource scoping and permissions through trusted server-side identity or authorized inputs.
- Server Actions must call these data helpers rather than access the database directly. Do not run Drizzle queries or raw SQL in Server Actions, and do not put database queries in Client Components.
- Keep database helpers server-only and do not expose them to Client Components. Return only the data the caller needs.
- Type action results explicitly and handle validation, authorization, and database failures using the project's established error-handling patterns. Do not hide failures behind success-shaped or empty fallback values.
