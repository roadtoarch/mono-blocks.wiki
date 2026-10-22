# Patterns

Recurring solutions and conventions found across the mono-blocks codebase. Each pattern documents its canonical example, anti-patterns, and when to apply it.

| Entry | Description |
|---|---|
| [Design System](Design-System) | SPAT Multi-Tenant Design System: OKLCH tokens, typography, spacing, Carbon v11 integration, per-tenant customization |
| [Per-Tenant Branding](Per-Tenant-Branding) | Subdomain-based tenant resolution, Keycloak multi-client, dynamic OIDC, runtime CSS theming |
| [White-Label User Management](White-Label-User-Management) | Deep white-labeling + tenant-admin self-service user management via Keycloak Admin REST API |
| [OKLCH Token System](OKLCH-Token-System) | Perceptually uniform color space with semantic mapping to Carbon v11 `--cds-*` tokens |
| [Per-Tenant Theming](Per-Tenant-Theming) | Subdomain-based tenant resolution + runtime CSS custom property injection for multi-tenant branding |
| [Middleware Authoring Guide](Middleware-Authoring-Guide) | How to write, register, and test custom middlewares for the API Connection Layer pipeline |
| [Resource Pattern Guide](Resource-Pattern-Guide) | How to create typed Resource classes, extend CrudResource for CRUD entities, and handle 204 responses |
| [New API Entry Guide](New-API-Entry-Guide) | Step-by-step guide for wiring new backend entities into the frontend: schema, Resource, entity-type registration, hooks |
| [API Connection Layer Pattern](API-Connection-Layer-Pattern) | Full architecture of the Koa-style middleware pipeline, Resource pattern, mock transport, and transport resolver |
| [Porting the HTTP Layer to Another Project](Porting-HTTP-Layer-to-Another-Project) | Self-contained normative guide for copying the HTTP/API layer into a codebase that authenticates with AWS Amplify v6 + Cognito |
| [Typed Query-String URLs](Typed-Query-String-URLs) | Type-safe query strings in TanStack Router — zod schema, validateSearch, loaderDeps, and typed Link/navigate writers |
| [Router Pattern Guide](Router-Pattern-Guide) | Building a file-based TanStack Router app — the router's real extension seams for offline gating, RBAC, redirect hardening, feature flags, and telemetry |
| [Container-Aware Responsive Layout](Container-Aware-Responsive-Layout) | ResizeObserver-driven container breakpoints that switch React renders when a component's container shrinks |
| [Push-Style Side Navigation](Push-Style-Side-Navigation) | Carbon `SideNav` that stays in the document flow and pushes the main content instead of overlaying it |
| [Light/Dark Mode and System Preference](Light-Dark-Mode-and-System-Preference) | Carbon v11 light/dark mode, system preference detection, and no-flash first paint |
| [MicrometricsConfig YAML](MicrometricsConfig%20YAML) | Micrometer metrics configuration driven entirely by YAML under `management.metrics*` |
