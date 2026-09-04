# Patterns

Recurring solutions and conventions found across the mono-blocks codebase. Each pattern documents its canonical example, anti-patterns, and when to apply it.

| Entry | Description |
|---|---|
| [Design System](Design-System) | SPAT Multi-Tenant Design System: OKLCH tokens, typography, spacing, Carbon v11 integration, per-tenant customization |
| [Per-Tenant Branding](Per-Tenant-Branding) | Subdomain-based tenant resolution, Keycloak multi-client, dynamic OIDC, runtime CSS theming |
| [White-Label User Management](White-Label-User-Management) | Deep white-labeling + tenant-admin self-service user management via Keycloak Admin REST API |
| [OKLCH Token System](OKLCH-Token-System) | Perceptually uniform color space with semantic mapping to Carbon v11 `--cds-*` tokens |
| [Per-Tenant Theming](Per-Tenant-Theming) | Subdomain-based tenant resolution + runtime CSS custom property injection for multi-tenant branding |
