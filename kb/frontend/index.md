# Frontend

* [Frontend Kb](/kb/frontend/Frontend KB.md) - Fix guides for common frontend lint warnings and Testing Library issues.
* [Frontendknowledgeindex](/kb/frontend/FrontendKnowledgeIndex.md) - Human-facing index for frontend troubleshooting and test fixes.
* [Testing Library Async Test Isolation](/kb/frontend/testing-library-async-test-isolation.md) - Fix for multiple elements found due to unawaited async render helper leaking DOM between Vitest tests.
* [Testing Library Act Warnings](/kb/frontend/testing-library-act-warnings.md) - `act(...)` warnings print to stderr during `vitest` runs:
* [Testing Library Carbon Combobox](/kb/frontend/testing-library-carbon-combobox.md) - Carbon's ComboBox does NOT respond to raw DOM events (`CustomEvent`, `dispatchEvent`) in most cases. It manages its own 
* [Testing Library No Node Access](/kb/frontend/testing-library-no-node-access.md) - Using `.closest('form')`, `document.querySelector()`, or other DOM traversal methods directly on elements triggers the `
* [Testing Library Prefer User Event](/kb/frontend/testing-library-prefer-user-event.md) - Using `fireEvent.change()` and `fireEvent.blur()` in React Testing Library tests triggers the `testing-library/prefer-us
* [Test Patterns — Formula Create Screen](/kb/frontend/testing-library-formula-create-patterns.md) - Test patterns for Carbon RadioButtonGroup mocking, TanStack Form setFieldValue, Carbon Button submit, multiple test IDs, and FormulaInput mocking.
* [TanStack Form Subscription](/kb/frontend/tanstack-form-subscription.md) - `useForm` does not re-render the owning component; subscribe with a narrow `useSelector(form.store, ...)` to read form values reactively.
