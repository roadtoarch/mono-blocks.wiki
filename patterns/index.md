# Patterns

Recurring design patterns and conventions used across the mono-blocks project.

* [Design System](/patterns/Design-System.md) - SPAT Multi-Tenant Design System: OKLCH tokens, typography, spacing, Carbon v11 integration, per-tenant customization
* [Per-Tenant Branding](/patterns/Per-Tenant-Branding.md) - Subdomain-based tenant resolution, Keycloak multi-client, dynamic OIDC, runtime CSS theming
* [White-Label User Management](/patterns/White-Label-User-Management.md) - Deep white-labeling + tenant-admin self-service user management via Keycloak Admin REST API
* [OKLCH Token System](/patterns/OKLCH-Token-System.md) - Perceptually uniform color space with semantic mapping to Carbon v11 `--cds-*` tokens
* [Per-Tenant Theming](/patterns/Per-Tenant-Theming.md) - Subdomain-based tenant resolution + runtime CSS custom property injection for multi-tenant branding
* [Middleware Authoring Guide](/patterns/Middleware-Authoring-Guide.md) - How to write, register, and test custom middlewares for the API Connection Layer pipeline
* [Resource Pattern Guide](/patterns/Resource-Pattern-Guide.md) - How to create typed Resource classes, extend CrudResource for CRUD entities, and handle 204 responses
* [New API Entry Guide](/patterns/New-API-Entry-Guide.md) - Step-by-step guide for wiring new backend entities: schema, Resource, factory, hooks, components
* [API Connection Layer](/patterns/API-Connection-Layer.md) - Full architecture of the Koa-style middleware pipeline, Resource pattern, mock transport, and transport resolver
* [Container-Aware Responsive Layout](/patterns/Container-Aware-Responsive-Layout.md) - ResizeObserver-driven container breakpoints that switch React renders when a component's container shrinks
* [Push-Style Side Navigation](/patterns/Push-Style-Side-Navigation.md) - Carbon `SideNav` that stays in the document flow and pushes the main content instead of overlaying it
* [Light/Dark Mode and System Preference](/patterns/Light-Dark-Mode-and-System-Preference.md) - Carbon v11 light/dark mode, system preference detection, and no-flash first paint
