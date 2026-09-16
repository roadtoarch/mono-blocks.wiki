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
| [New API Entry Guide](New-API-Entry-Guide) | Step-by-step guide for wiring new backend entities into the frontend: schema, Resource, factory, hooks |
| [API Connection Layer](API-Connection-Layer) | Full architecture of the Koa-style middleware pipeline, Resource pattern, mock transport, and transport resolver |
| [Container-Aware Responsive Layout](Container-Aware-Responsive-Layout) | ResizeObserver-driven container breakpoints that switch React renders when a component's container shrinks |
