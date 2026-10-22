# Frontend

* [Frontendknowledgeindex](/kb/frontend/FrontendKnowledgeIndex.md) - Human-facing index for frontend troubleshooting and test fixes.
* [Testing Library Async Test Isolation](/kb/frontend/testing-library-async-test-isolation.md) - Vitest reports a duplicate-element error in a test that follows a test using an async render helper — the previous test left its rendered DOM tree in place.
* [Testing Library Act Warnings](/kb/frontend/testing-library-act-warnings.md) - `act(...)` warnings print to stderr during `vitest` runs when an async state update lands after the test's synchronous code finishes.
* [Testing Library Carbon Combobox](/kb/frontend/testing-library-carbon-combobox.md) - Carbon's ComboBox does not respond to raw DOM events (`CustomEvent`, `dispatchEvent`) in most cases; it manages its own state and only fires `onChange` on real user interaction.
* [Testing Library No Node Access](/kb/frontend/testing-library-no-node-access.md) - Using `.closest('form')`, `document.querySelector()`, or other DOM traversal methods directly on elements triggers the `testing-library/no-node-access` lint warning.
* [Testing Library Prefer User Event](/kb/frontend/testing-library-prefer-user-event.md) - Using `fireEvent.change()` and `fireEvent.blur()` in React Testing Library tests triggers the `testing-library/prefer-user-event` lint warning.
* [Test Patterns — Formula Create Screen](/kb/frontend/testing-library-formula-create-patterns.md) - Test patterns for Carbon RadioButtonGroup mocking, TanStack Form setFieldValue, Carbon Button submit, multiple test IDs, and FormulaInput mocking.
* [TanStack Form Subscription](/kb/frontend/tanstack-form-subscription.md) - `useForm` does not re-render the owning component; subscribe with a narrow `useSelector(form.store, ...)` to read form values reactively.
