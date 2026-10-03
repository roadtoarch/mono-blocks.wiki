# Frontend Knowledge Base

Human-facing index for frontend troubleshooting and test fixes.

## Fix Guides

| Document                                                     | Description                                                                                                                                                       |
| ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Act Warnings](testing-library-act-warnings)                 | React act(...) warnings from async state updates in tests. Wrapping renders in `act()` for Transitioner, Carbon components, and AuthProvider.                     |
| [Async Test Isolation](testing-library-async-test-isolation) | Multiple elements found due to unawaited async render helper leaking DOM between Vitest tests.                                                                    |
| [Carbon ComboBox](testing-library-carbon-combobox)           | How to properly interact with IBM Carbon's ComboBox in Vitest plus Testing Library. `CustomEvent` dispatch works only on the input node; prefer real `userEvent`. |
| [No Node Access](testing-library-no-node-access)             | Replace DOM traversal like `.closest('form')` and `document.querySelector()` with semantic queries. Covers `getByTestId` gotchas with Carbon wrappers.            |
| [Prefer User Event](testing-library-prefer-user-event)       | Replace `fireEvent` with `@testing-library/user-event` for realistic browser event sequences.                                                                     |
| [TanStack Form Subscription](tanstack-form-subscription)     | `useForm` does not re-render the owning component. Subscribe with a narrow `useSelector(form.store, ...)` to read form values reactively.                         |

## Pattern Guides

| Document                                                                         | Description                                                                                                                                                                                                                                              |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Test Patterns — Formula Create Screen](testing-library-formula-create-patterns) | Patterns for FormulaConfigurationCreateForm coverage improvement: Carbon RadioButtonGroup mocking in jsdom, TanStack Form setFieldValue re-render handling, Carbon Button submit workaround, multiple identical test IDs, and FormulaInput mock pattern. |

## Testing Library Lint Fixes

- [testing-library/prefer-user-event](testing-library-prefer-user-event) — Replace `fireEvent` with `@testing-library/user-event`
- [testing-library/no-node-access](testing-library-no-node-access) — Replace DOM traversal with semantic queries
- [testing-library/act-warnings](testing-library-act-warnings) — Wrap async state updates from test router, Carbon, and AuthProvider in `act()`
