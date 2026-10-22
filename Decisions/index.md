# Decisions Index

## Architecture Decision Records

* [ADR-001 Versioning Strategy](ADR-001-VersioningStrategy.md) - Decision to append PR numbers to version strings ({version}.{pr_number}) to ensure unique image tags across concurrent PRs targeting main branch.
* [ADR-001 OKLCH Color Space](ADR-001-OKLCH-Color-Space.md) - Decision to use OKLCH color space over HSL/sRGB for design tokens, enabling wider gamut colors and perceptually uniform lightness.
* [ADR-002 Carbon Token Overrides](ADR-002-Carbon-Token-Overrides.md) - Decision on overriding Carbon Design System tokens to create application-specific design language while maintaining framework compatibility.
* [ADR-003 HTTP Layer Contract for Ports](ADR-003-HTTP-Layer-Contract-for-Ports.md) - Canonical HTTP status-to-error model, compose() guard semantics, and the provenance rules for porting the HTTP layer into another codebase.
