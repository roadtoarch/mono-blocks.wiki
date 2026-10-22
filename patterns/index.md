# Patterns Index

* [Design System](/patterns/Design-System.md) - SPAT Multi-Tenant Design System: OKLCH tokens, typography, spacing, Carbon v11 integration, per-tenant customization
* [Per-Tenant Branding](/patterns/Per-Tenant-Branding.md) - Subdomain-based tenant resolution, Keycloak multi-client, dynamic OIDC, runtime CSS theming
* [White-Label User Management](/patterns/White-Label-User-Management.md) - Deep white-labeling + tenant-admin self-service user management via Keycloak Admin REST API
* [OKLCH Token System](/patterns/OKLCH-Token-System.md) - Perceptually uniform color space with semantic mapping to Carbon v11 `--cds-*` tokens
* [Per-Tenant Theming](/patterns/Per-Tenant-Theming.md) - Subdomain-based tenant resolution + runtime CSS custom property injection for multi-tenant branding
* [Middleware Authoring Guide](/patterns/Middleware-Authoring-Guide.md) - How to write, register, and test custom middlewares for the API Connection Layer pipeline
* [Resource Pattern Guide](/patterns/Resource-Pattern-Guide.md) - How to create typed Resource classes, extend CrudResource for CRUD entities, and handle 204 responses
* [New API Entry Guide](/patterns/New-API-Entry-Guide.md) - Step-by-step guide for wiring new backend entities: schema, Resource, entity-type registration, hooks, components
* [API Connection Layer Pattern](/patterns/API-Connection-Layer-Pattern.md) - Full architecture of the Koa-style middleware pipeline, Resource pattern, mock transport, and transport resolver
* [Porting the HTTP Layer to Another Project](/patterns/Porting-HTTP-Layer-to-Another-Project.md) - Self-contained normative guide for copying the HTTP/API layer into a codebase that authenticates with AWS Amplify v6 + Cognito
* [Typed Query-String URLs](/patterns/Typed-Query-String-URLs.md) - Type-safe query strings in TanStack Router — zod schema, validateSearch, loaderDeps, and typed Link/navigate writers
* [Router Pattern Guide](/patterns/Router-Pattern-Guide.md) - Building a file-based TanStack Router app — the router's real extension seams for offline gating, RBAC, redirect hardening, feature flags, and telemetry
* [Container-Aware Responsive Layout](/patterns/Container-Aware-Responsive-Layout.md) - ResizeObserver-driven container breakpoints that switch React renders when a component's container shrinks
* [Push-Style Side Navigation](/patterns/Push-Style-Side-Navigation.md) - Carbon `SideNav` that stays in the document flow and pushes the main content instead of overlaying it
* [Light/Dark Mode and System Preference](/patterns/Light-Dark-Mode-and-System-Preference.md) - Carbon v11 light/dark mode, system preference detection, and no-flash first paint
* [MicrometricsConfig YAML](/patterns/MicrometricsConfig%20YAML.md) - Complete approach to Micrometer metrics configuration using purely YAML-driven settings under management.metrics*, replacing the previous Java-based HrsMetricConfiguration class.
