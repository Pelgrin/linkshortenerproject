---
applyTo: "app/**,components/**"
---

# UI implementation

- Build application UI from the shadcn/ui components already installed in `components/ui` and compose them as needed. Do not create custom UI components by default. Create one only when the required behavior or presentation cannot reasonably be achieved by composing shadcn components and semantic HTML; keep it focused and explain why it is necessary.
- Before adding a component, check `components/ui` and the shadcn registry. Add missing shadcn components with the project's package runner (`npx shadcn@latest add <component>`); do not hand-roll a replacement. For current APIs, use `npx shadcn@latest info` and `npx shadcn@latest docs <component>`.
- Follow this project's shadcn configuration: Base UI primitives, the Nova style, Tailwind CSS v4, `app/globals.css` for theme tokens, `@/components/ui` for UI imports, and `lucide-react` for icons. Check the installed component source and current shadcn docs before relying on an API or prop.
- Use shadcn components for controls and common UI patterns: `Button`, `Input`, `Select`, `Field` and related form components, `Card`, `Badge`, `Alert`, `Dialog`, `Sheet`, `Table`, `Empty`, `Skeleton`, and other appropriate installed components. Use semantic HTML for page structure and content; do not replace component primitives with styled native controls or custom markup.
- Prefer component variants and semantic theme tokens such as `bg-background`, `text-foreground`, and `text-muted-foreground`. Avoid hard-coded colors and ad hoc overrides of component styling. Keep theme changes in `app/globals.css`.
- Follow shadcn composition and accessibility patterns: keep items inside their required groups, provide titles for dialogs and sheets, use the complete `Card` structure where appropriate, and connect form labels, descriptions, and validation states to their controls.
- For forms, use shadcn `FieldGroup` and `Field` components. Use `InputGroup` parts for controls inside an `InputGroup`, `ToggleGroup` for small option sets, and `FieldSet`/`FieldLegend` for related checkbox or radio options.
- Use `gap-*` for spacing rather than `space-x-*` or `space-y-*`; use `size-*` when width and height are equal. Use `cn()` for conditional classes and avoid manual dark-mode color overrides.
- This is a Next.js App Router project with React Server Components enabled. Keep components server-rendered unless client state, effects, event handlers, or browser APIs require a client component; add `"use client"` only at the necessary boundary.
