---
type: Index
title: Knowledge Base Fix Guides
description: Flat list of the knowledge base fix guides and troubleshooting notes by domain, every entry linking to a page that exists in this wiki
last_updated: '2026-10-21'
---

# Knowledge Base Fix Guides

Fix guides organized by domain. Every link below resolves to a page in this wiki. The collection-level index is [Knowledge Base Index](KnowledgeBaseIndex).

## Frontend

Testing Library, Vitest, and TanStack Form fix guides. Collection index: [Frontend Knowledge Base](FrontendKnowledgeIndex).

- [React Testing Library act(...) Warnings](testing-library-act-warnings) — `act(...)` warnings print to stderr during `vitest` runs when an async state update lands after the test's synchronous code finishes.
- [Testing Library async test isolation](testing-library-async-test-isolation) — Vitest reports a duplicate-element error when a previous test left its rendered DOM in place because the async render helper was never awaited.
- [Interacting with Carbon ComboBox in Tests](testing-library-carbon-combobox) — Carbon's ComboBox does not respond to raw DOM events (`CustomEvent`, `dispatchEvent`) in most cases; it manages its own state and only fires `onChange` on real user interaction.
- [testing-library/no-node-access](testing-library-no-node-access) — `.closest('form')`, `document.querySelector()`, and other DOM traversal on elements triggers the lint warning; replace it with semantic queries.
- [testing-library/prefer-user-event](testing-library-prefer-user-event) — `fireEvent.change()` and `fireEvent.blur()` trigger the lint warning; replace them with `@testing-library/user-event`.
- [Test Patterns — Formula Create Screen](testing-library-formula-create-patterns) — Carbon RadioButtonGroup mocking, TanStack Form `setFieldValue`, Carbon Button submit, multiple identical test IDs, and the FormulaInput mock pattern.
- [TanStack Form `useForm` does not re-render the owning component](tanstack-form-subscription) — subscribe with a narrow `useSelector(form.store, ...)` to read form values reactively.

## Backend

Maven build fix guides. Collection index: [Backend Knowledge Base](BackendKnowledgeIndex).

- [CycloneDX Maven Plugin Spurious Draft-4 Validator Warnings](cyclonedx-maven-plugin-schema-version-fix) — spurious JSON Schema Draft-2020-12 "Unknown keyword" warnings from `cyclonedx-maven-plugin`, resolved by pinning `<schemaVersion>1.4</schemaVersion>`.
- [Lombok sun.misc.Unsafe Deprecation Warning on Java 21+](lombok-sun.misc-unsafe-deprecation-warning) — `sun.misc.Unsafe` deprecation warnings during annotation processing on Java 21+, resolved by overriding the Lombok version to 1.18.34 through a Maven property.

## Testing

Cypress end-to-end guidance. Collection index: [Cypress Knowledge Base](CypressKnowledgeIndex).

- [Developer Guide](developer-guide) — environment setup, configuration, running tests, and extending the test suite.
- [Step Reference](step-reference) — the complete list of Gherkin step definitions available for writing test scenarios.
- [UX/UI Guide for Developers](ux-ui-developers) — the internal implementation of the UI/UX quality check system.
- [Writing Scenarios](writing-scenarios) — a guide for writing Gherkin test scenarios; no coding experience required.

## Upstream documents

Four backend documents referenced by earlier revisions of this page are **not** part of this wiki. They live in the upstream `nr-waste-plus` repository and are listed here by name only:

- Correlation-ID Audit Trigger — Deferred Binding and Test Hygiene
- Database Trigger Audit Process
- District Average Parity Fixtures
- Spring Boot Tracing in Integration Tests
