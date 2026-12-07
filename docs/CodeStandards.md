# Playwright + TypeScript Framework Standards & Rules

> **Purpose:** Defines common best practices to be followed consistently across the framework.
> Assumes TypeScript strict mode, Playwright with Page Object Model architecture, and a multi-engineer team.

---

## Table of Contents

1. [Variable Rules](#1-variable-rules)
2. [File Naming Rules](#2-file-naming-rules)
3. [Function and Method Rules](#3-function-and-method-rules)
4. [Class and Page Object Rules](#4-class-and-page-object-rules)
5. [Locator and Selector Rules](#5-locator-and-selector-rules)
6. [Test Structure Rules](#6-test-structure-rules)
7. [Assertion Rules](#7-assertion-rules)
8. [Async/Await and Promise Rules](#8-asyncawait-and-promise-rules)
9. [Error Handling and Logging Rules](#9-error-handling-and-logging-rules)
10. [Imports and Exports Rules](#10-imports-and-exports-rules)
11. [Comments and Documentation Rules](#11-comments-and-documentation-rules)
12. [Types and Interfaces Rules](#12-types-and-interfaces-rules)
13. [Test Data and Fixture Rules](#13-test-data-and-fixture-rules)
14. [Wait and Retry Rules](#14-wait-and-retry-rules)
15. [API and Network Rules](#15-api-and-network-rules)
16. [Project Structure Rules](#16-project-structure-rules)

---

## 1. Variable Rules

### JavaScript Rules

- Variable names must not be reserved keywords.
- Variable names must not be literals (`true`, `false`, `null`, `undefined`).
- Variable names must not start with a number.
- Variable names must not contain special characters.
- Variable names must not contain spaces.
- Variable names must be unique.
- Variable names are case-sensitive.
- Constant variables should be declared with UPPERCASE only.

### JavaScript Additional

- Variable names can contain letters (a–z, A–Z), digits (0–9), underscores (`_`), and dollar signs (`$`).
- Variable names must start with a letter, underscore (`_`), or dollar sign (`$`) — but not a digit.
- JavaScript variable names are Unicode-aware, so they can technically include Unicode characters (though not recommended for readability).
- You cannot declare the same variable twice using `let` or `const` in the same scope.
- `const` variables must be initialized at the time of declaration.
- `const` variables cannot be reassigned after declaration.
- Avoid using JavaScript built-in object names (like `Object`, `Array`, `String`) as variable names to prevent confusion or conflicts.
- Variable names should not shadow variables in the same scope unnecessarily.

### TypeScript Rules

- **Naming Rules (Same as JavaScript)**
  - Must not be reserved keywords (`class`, `function`, `let`, etc.).
  - Must not be literals (`true`, `false`, `null`, `undefined`).
  - Must not start with a number.
  - Must not contain spaces.
  - Must not contain special characters (except `_` and `$`).
  - Must start with a letter, `_`, or `$`.
  - Can contain letters, digits, `_`, and `$`.
  - Variable names are case-sensitive.

- **Declaration Rules**
  - Variables must be declared using: `let`, `const`, `var` (not recommended, but valid).
  - `const` variables: Must be initialized at declaration & cannot be reassigned.
  - You cannot redeclare a variable with `let` or `const` in the same scope.
  - `var` allows redeclaration in the same scope (but should be avoided).

- **Type Rules (TypeScript-Specific)**
  - TypeScript supports static typing.
  - If a type is declared, the variable must follow that type.
  - If no type is given, TypeScript uses type inference.
  - Variables cannot change type after being inferred.

- **Strict Mode Rules (When strict is enabled)**
  - Variables cannot be used before assignment.
  - `any` type is discouraged (and restricted in strict mode if configured).
  - `null` and `undefined` must be explicitly allowed if `strictNullChecks` is enabled.

---

## 2. File Naming Rules

### General Rules

- All file names must use camelCase (e.g., `customerPage.ts`, `orderSelectors.ts`).
- File names must be descriptive and reflect the single responsibility of the file.
- File names must not contain spaces, special characters, or uppercase-leading letters.
- File extensions must always be `.ts` for TypeScript source files.
- Test files must use the `.spec.ts` extension (e.g., `customer.spec.ts`).
- Do not use generic names like `utils.ts`, `helpers.ts`, or `common.ts` at top level — nest them under descriptive folders instead.

### Page Object Files

- Page object files must be suffixed with `Page` (e.g., `customerPage.ts`, `homePage.ts`).
- Each page object file must map to a single page or major UI component.
- The base page object must be named `basePage.ts`.
- Page object files must reside under the `pages/` directory.

### Test Files

- Test files must use the `.spec.ts` suffix (e.g., `inventory.spec.ts`, `equippedGymSearch.spec.ts`).
- Test file names should describe the feature or module under test.
- Group related test files in subdirectories by feature (e.g., `tests/earnedStore/`, `tests/settings/`).
- Do not place test logic or assertions in non-`.spec.ts` files.

### Selector / Constant Files

- Selector files must be suffixed with `Selectors` (e.g., `earnedStoreSelectors.ts`, `customerSelectors.ts`).
- Selector files must reside under the `constants/selectors/` directory.
- Constant files must be grouped by module or feature domain.

### Type Definition Files

- Type files must be suffixed with `.types.ts` (e.g., `customer.types.ts`, `order.types.ts`).
- Type files must reside under the `types/` directory.
- Use a single `global.d.ts` for ambient / module-augmentation declarations only.

### Utility / Helper Files

- Utility files must reside under the `utils/` directory, grouped by concern (e.g., `utils/api/`, `utils/assertions/`, `utils/locator/`).
- Helper files must reside under the `helpers/` directory.
- Fixture files must include "fixture" or "Fixture" in the name (e.g., `customFixture.ts`).

### Configuration Files

- Config loader files must be suffixed with `ConfigLoader` (e.g., `orderManagerConfigLoader.ts`).
- Environment-specific config should live in `appsettings.json` with `appsettings.example.json` as the template.
- Do not commit secrets or real credentials in config file names or content.

### Forbidden Patterns

- ❌ Do not use PascalCase for file names (`MyPage.ts`) — use camelCase (`myPage.ts`).
- ❌ Do not use kebab-case for TypeScript source files (`my-page.ts`) — use camelCase.
- ❌ Do not use `index.ts` barrel files unless the module genuinely has a public API surface.
- ❌ Do not abbreviate file names beyond recognition (e.g., `cust.ts` instead of `customerPage.ts`).

---

## 3. Function and Method Rules

### Naming Rules

- Functions and methods must use camelCase (e.g., `openSearchPage`, `verifySearchResults`).
- Names must clearly describe the action or purpose — prefer verb + noun pattern (e.g., `getPageUrl`, `clickOnSaveButton`, `verifyLookAndFeel`).
- Boolean-returning methods should start with `is`, `has`, `should`, or `can` (e.g., `hasSearchResultDataRows`, `isVisible`).
- Private helper methods should have descriptive names — do not use single letters or abbreviations.
- Avoid generic names like `handle`, `process`, `doStuff`, or `run` without further qualification.

### Parameter Rules

- Prefer named parameters or option objects over long positional parameter lists (3+ params).
- Always type parameters explicitly — do not rely on implicit `any`.
- Use default parameter values where a sensible default exists (e.g., `requiredColumnIndex = 4`).
- Mark optional parameters with `?` rather than accepting `undefined` explicitly.
- Do not use boolean parameters to control branching — use descriptive enums or option objects instead.

### Return Type Rules

- Always declare explicit return types on public methods (e.g., `async openPage(): Promise<void>`).
- Do not return `any` — always use the narrowest applicable type.
- Methods that return a Locator or element reference should type it as `Locator`, not `any`.
- Void-returning async methods must be typed as `Promise<void>`.

### Size and Responsibility Rules

- Each function/method should do one thing — follow the Single Responsibility Principle.
- If a method exceeds ~40 lines, consider extracting helper methods.
- Page object methods should either perform an action OR return data — not both.
- Do not mix navigation, interaction, and assertion in a single method unless it is a high-level scenario orchestrator.

### Async / Sync Rules

- All methods that interact with the browser or page must be `async` and return a `Promise`.
- Always `await` async calls — do not fire and forget.
- See [Async/Await and Promise Rules](#8-asyncawait-and-promise-rules) for detailed async/await standards.

### Visibility Rules

- Use `private` for internal helper methods that should not be called from tests.
- Use `protected` for methods intended to be used only by subclass page objects.
- Default to `public` only for methods called from test files or cross-page interactions.
- Use `readonly` for properties that should not be reassigned after construction.

### Forbidden Patterns

- ❌ Do not use function declarations at module scope in page objects — use class methods.
- ❌ Do not define arrow functions on class prototypes — use standard method syntax.
- ❌ Do not use `Function` type — always type callbacks with explicit signatures.
- ❌ Do not nest function definitions more than one level deep.

---

## 4. Class and Page Object Rules

### Naming Rules

- Class names must use PascalCase (e.g., `CustomerPage`, `BasePage`, `EquippedGymsPage`).
- Page object classes must be suffixed with `Page` (e.g., `HomePage`, `LoginPage`).
- Selector/constant classes must be suffixed with `Selectors` (e.g., `EarnedStoreSelectors`).
- Type/interface names must use PascalCase (e.g., `CustomerSearchResults`, `BasicInfoTabData`).

### Inheritance Rules

- All page object classes must extend `BasePage`.
- `BasePage` must encapsulate common page interactions (navigation, waiting, input, clicking).
- Do not create deep inheritance chains (max 2 levels: `BasePage` → `FeaturePage`).
- Use composition over inheritance when sharing behavior across unrelated pages.
  - Example: Inject a `HomePage` instance rather than extending it.

### Constructor Rules

- Page objects must accept a Playwright `Page` instance in the constructor.
- Call `super(page)` as the first statement in the constructor.
- Initialize dependent page objects (e.g., `homePage`, `customerPage`) in the constructor.
- Mark the `page` parameter as `protected readonly` in `BasePage`.
- Do not perform async operations in constructors — use factory methods or `init()` instead.

### Property Rules

- Use `private readonly` for page-specific constants (e.g., `pageName`).
- Use `private` for internal locator caches or state.
- Do not expose Playwright internals (`Page`, `BrowserContext`) as public properties.
- Static properties in Selector classes must use `snake_case` to distinguish them from instance members.

### Structure Rules

- One page object per file — do not combine multiple page classes in one file.
- Organize methods in this order: constructor → public navigation methods → public action methods → public getter/assertion methods → private helpers.
- Keep page objects focused — if a page has distinct sections (tabs, dialogs), consider separate page objects per section.
- Do not place test assertions inside page objects unless wrapped in dedicated `verify`/`assert` methods.
  - Rationale: Tests should own the assertion intent; page objects should expose data or state.

### Fixture Integration Rules

- Register all page objects as fixtures in the custom fixture file (`customFixture.ts`).
- Fixtures must instantiate page objects with the Playwright page — do not use global state.
- Fixture names must match the camelCase version of the class (e.g., `EquippedGymsPage` → `equippedGymsPage`).

### Forbidden Patterns

- ❌ Do not use default exports for classes — use named exports.
- ❌ Do not instantiate page objects inside test files directly — use fixtures.
- ❌ Do not store test data or environment config in page objects.
- ❌ Do not create god-objects — if a page object exceeds ~500 lines, decompose it.
- ❌ Do not mix PascalCase and camelCase inconsistently for class names (e.g., `quotingPage` should be `QuotingPage`).

---

## 5. Locator and Selector Rules

### General Principles

- Prefer Playwright's built-in locator strategies in this priority order:
  1. `getByRole()` — most resilient, accessibility-aware
  2. `getByText()`, `getByLabel()`, `getByPlaceholder()` — user-visible text
  3. `getByTestId()` or `qa-label` attributes — stable custom attributes
  4. `page.locator()` with CSS selectors — when built-in strategies don't apply
  5. XPath — last resort only
- Never use fragile selectors tied to DOM structure (e.g., `div > div > span:nth-child(3)`).
- Never rely on auto-generated class names or IDs that may change across builds.

### Custom Attribute Selectors (qa-label pattern)

- Use the `qa-label` attribute for locating elements when role/text selectors are insufficient.
- Centralize `qa-label`-based XPath construction in `WrapperLocator` (or equivalent utility).
- Selector constants must live in dedicated Selectors classes under `constants/selectors/`.
- Each module/page must have its own Selectors class (e.g., `EarnedStoreSelectors`, `CustomerSelectors`).

### Selector Constant Rules

- Selector constants must use static properties with `snake_case` naming.
- Names must be descriptive and reflect the UI element (e.g., `status_dropdown`, `filter_button`).
- Use meaningful column index constants rather than magic numbers (e.g., `result_rogue_id_column_index = 4`).
- Group selectors by page section with comment headers.

### Locator Usage in Page Objects

- Do not store locators as class-level properties initialized at construction time — Playwright locators are lazy and should be created when needed.
- Use method-scoped locators: define them inside the method that uses them.
- Chain locators for specificity (e.g., `page.locator('table').locator('tbody > tr')`).
- Use `.first()`, `.nth()`, `.last()` deliberately — document why a specific index is expected.
- Always pass `{ exact: true }` to text-based locators when exact matching is required.

### Waiting and Visibility

- Do not use hard-coded waits (`page.waitForTimeout`) — use locator-based waits.
- Use `expect(locator).toBeVisible()` or `waitForSelector` for dynamic elements.
- Use `waitForLoadState('networkidle')` sparingly — prefer waiting for specific elements.
- Handle loading spinners/overlays explicitly before interacting with elements beneath them.

### Forbidden Patterns

- ❌ Do not use `page.$()` or `page.$$()` — use `page.locator()` with Playwright's recommended API.
- ❌ Do not construct selectors by string concatenation in test files — centralize in selectors or wrapper utilities.
- ❌ Do not hard-code text that may be localized/translated without a plan for i18n.
- ❌ Do not use CSS `:nth-child` or positional selectors without documenting why.
- ❌ Do not duplicate selector strings across multiple files — define once, import everywhere.

---

## 6. Test Structure Rules

### File Organization

- Each test file must focus on a single feature or functional area.
- Group related test files under feature subdirectories (e.g., `tests/earnedStore/`, `tests/settings/`).
- Test data must live in a separate `data/` directory or data file — not inline in tests.
- Import `test` and `expect` from the custom fixture file, not directly from `@playwright/test`.

### Test Suite Structure

- Use `test.describe()` to group related test cases.
- Each `test.describe()` block must have a descriptive name matching the feature under test.
- Attach Azure DevOps suite tags at the describe level: `{ tag: '@TestSuiteId=XXXXX' }`.
- Do not nest `test.describe()` blocks more than 2 levels deep.

### Test Case Rules

- Each `test()` must have a clear, descriptive title starting with a verb (e.g., "Verify", "Validate", "Check").
- Keep test titles concise but unambiguous — they appear in reports.
- Attach test-case-level tags: `{ tag: ['@TestCaseId=XXXXX', '@regression', '@na'] }`.
- Separate region/environment tags (`@na`, `@eu`, `@au`) and test-type tags (`@regression`, `@smokeprod`).
- Each test must be independent — do not rely on execution order or shared mutable state.

### Setup and Teardown

- Use `test.beforeEach()` for common preconditions (navigation, login verification).
- Use `test.afterEach()` for cleanup only when necessary (e.g., deleting test data).
- Do not use `test.beforeAll()` / `test.afterAll()` for browser-dependent setup — those share context across workers unsafely.
- Keep `beforeEach` lightweight — heavy setup should be in the test or a helper.

### Fixture Usage

- Destructure only the fixtures needed by each test — do not import unused fixtures.
- Page objects must be obtained via fixtures, not instantiated manually in tests.
- Region-aware tests must destructure and use the `region` fixture.

### Test Body Rules

- Follow **Arrange → Act → Assert (AAA)** pattern within each test.
- Keep tests short and focused — one logical scenario per test.
- Do not put complex logic (loops, conditionals) in test bodies — extract to page object methods.
- Call page object methods for all browser interactions — tests should read like a specification.
- Do not share state between tests using variables declared outside `test()` blocks.

### Tagging and Filtering

- Every test must have at least a `@TestCaseId` tag.
- Use `@smokeprod` for critical-path tests that run in production smoke.
- Use `@regression` for broader coverage tests.
- Region tags (`@na`, `@eu`, `@au`) must be present on every test that is region-specific.
- Do not leave `test.only()` in committed code — use `forbidOnly` in config to enforce.

### Forbidden Patterns

- ❌ Do not use `test.skip()` without a comment explaining why and a tracking ticket.
- ❌ Do not use hard-coded waits (`await page.waitForTimeout(...)`) in test files.
- ❌ Do not write assertions directly against raw locators in tests — use page object assertion methods.
- ❌ Do not import from `@playwright/test` in test files — import from the custom fixture.
- ❌ Do not duplicate test data inline — import from shared data files.

---

## 7. Assertion Rules

### General Principles

- Use Playwright's built-in `expect()` API as the primary assertion mechanism.
- Prefer web-first assertions (auto-retrying) over manual checks:
  - ✅ `await expect(locator).toBeVisible()`
  - ❌ `expect(await locator.isVisible()).toBe(true)`
- Every test must contain at least one assertion.
- Assertions must clearly communicate intent — use descriptive failure messages where Playwright allows.

### Playwright Web-First Assertions (Preferred)

- Use `expect(locator).toHaveText()` for text content checks.
- Use `expect(locator).toHaveValue()` for input field value checks.
- Use `expect(locator).toBeVisible()` / `toBeHidden()` for visibility checks.
- Use `expect(locator).toHaveCount()` for element count checks.
- Use `expect(locator).toHaveAttribute()` for attribute checks.
- Use `expect(page).toHaveURL()` for URL assertions.
- Use `expect(page).toHaveTitle()` for title assertions.
- These auto-retry until timeout — do not add manual waits before them.

### Custom Assertion Utilities

- Place reusable assertion functions in `utils/assertions/` directory.
- Custom assertion functions must throw descriptive errors on failure.
- Aggregate related field mismatches into a single error for better debugging (see `assertFieldMismatchErrors` pattern).
- Name assertion functions with `assert` prefix (e.g., `assertDropdownValue`, `assertLabeledInputValue`).

### Soft Assertions

- Use `expect.soft()` when you want the test to continue and collect multiple failures.
- Reserve soft assertions for look-and-feel or UI validation tests — not for critical flow checks.
- Always verify soft assertion results at test end if using soft assertions.

### Assertion Placement

- Primary assertions belong in test files or dedicated page-object `verify`/`assert` methods.
- Page object methods may contain guard assertions (e.g., expect URL after navigation).
- Do not bury critical assertions inside utility functions where failures are hard to trace.

### Timeout Rules

- Use the default `expect` timeout from `playwright.config.ts` (40s in this project).
- Override timeout only when a specific element is known to take longer — document why.
- Never set excessively high assertion timeouts to mask flakiness — fix the root cause.

### Forbidden Patterns

- ❌ Do not use Node.js `assert` module — use Playwright's `expect`.
- ❌ Do not use try/catch to swallow assertion errors — let them fail the test.
- ❌ Do not assert on implementation details (e.g., internal CSS classes for state).
- ❌ Do not use `toBeTruthy()`/`toBeFalsy()` when a more specific matcher exists.
- ❌ Do not compare entire HTML strings — use targeted text or attribute assertions.

---

## 8. Async/Await and Promise Rules

### General Principles

- All Playwright interactions are async — every method that touches the browser must be `async`.
- Always use `async`/`await` syntax — do not use raw `.then()`/`.catch()` chains.
- Every `await` must be inside an `async` function — unhandled promises cause silent failures.

### Awaiting Rules

- Always `await` Playwright actions: `click`, `fill`, `goto`, `waitForSelector`, `expect`, etc.
- Always `await` page object methods that interact with the page.
- Never fire-and-forget an async call — an unawaited action may execute after the test ends.
- If multiple independent async operations can run in parallel, use `Promise.all()` explicitly.
  - Example: `await Promise.all([page.waitForNavigation(), button.click()]);`

### Return Type Rules

- Async methods that return data must declare `Promise<T>` (e.g., `Promise<string>`, `Promise<boolean>`).
- Async methods that return nothing must declare `Promise<void>`.
- Do not use `Promise<any>` — always specify the resolved type.

### Error Handling in Async Code

- Use try/catch only when you intend to handle or transform the error — not to suppress it.
- Do not catch and re-throw without adding context.
- Provide fallback behavior in catch blocks only for expected failure scenarios (e.g., a navigation fallback when a menu click fails).
- See [Error Handling and Logging Rules](#9-error-handling-and-logging-rules) for detailed error handling standards.

### Promise Anti-Patterns to Avoid

- ❌ Do not use `new Promise()` when `async`/`await` suffices (promise constructor anti-pattern).
- ❌ Do not mix `.then()` and `await` in the same function.
- ❌ Do not use `Promise.race()` without a timeout or cancellation strategy.
- ❌ Do not store promises in variables without awaiting them before the function ends.
- ❌ Do not use `void` before async calls as a way to ignore the result.

### Sequential vs Parallel Execution

- Default to sequential execution (`await` one after another) for browser interactions — the browser processes actions sequentially anyway.
- Use `Promise.all()` only for truly independent operations (e.g., multiple API calls, multiple file reads).
- Never use `Promise.all()` for browser UI interactions that depend on page state.

### Async in Fixtures

- Fixture functions must be `async` and properly `await` page object construction.
- Always `await use()` in fixture teardown to ensure cleanup completes.

### Forbidden Patterns

- ❌ Do not use `setTimeout` or `setInterval` for waiting — use Playwright's wait utilities.
- ❌ Do not use `async void` functions except for event handlers — they swallow errors.
- ❌ Do not return a promise from a function declared as returning `void`.
- ❌ Do not nest async callbacks more than 2 levels deep — extract to named functions.

---

## 9. Error Handling and Logging Rules

### General Principles

- Let test failures propagate naturally — do not catch errors just to log them.
- Use try/catch only for recoverable scenarios (e.g., fallback navigation, optional cleanup).
- Every catch block must either: (a) handle the error meaningfully, or (b) re-throw with added context.
- Never use empty catch blocks — at minimum, log the error.

### Error Messages

- Thrown errors must include descriptive messages with context:
  - ✅ `throw new Error(\`[CustomerPage] Failed to find customer with email: ${email}\`)`
  - ❌ `throw new Error('Error occurred')`
- Include the page/component name, the action attempted, and relevant input data.
- Use template literals for dynamic error messages — do not concatenate with `+`.

### Fallback Patterns

- Use try/catch for fallback logic when the primary approach may fail (e.g., menu navigation vs direct URL).
- Structure: try primary approach → catch → attempt fallback → if fallback fails, let error propagate.
- Log which approach succeeded/failed when using fallback patterns.

### Custom Error Aggregation

- For multi-field validations, collect errors into an array and throw a single aggregated error.
  - Rationale: Helps engineers fix multiple issues in one test run.
- Use the `assertFieldMismatchErrors` pattern from `utils/assertions/` as a reference.

### Logging Guidelines

- Use `console.log()` for diagnostic output during development only.
- Use `console.warn()` for non-fatal issues that should be investigated.
- Use `console.error()` for error conditions before re-throwing.
- In CI, rely on Playwright's built-in reporting (traces, screenshots, videos) rather than custom logging.
- Do not log sensitive data (credentials, tokens, PII).

### Trace and Debug Support

- Configure `trace: 'on-first-retry'` in `playwright.config.ts` for CI runs.
- Use `page.screenshot()` in catch blocks when visual context is helpful for debugging.
- Use `test.info().attach()` to attach diagnostic data (API responses, screenshots) to test reports.

### Forbidden Patterns

- ❌ Do not use try/catch around every method call — only where failure is expected and handled.
- ❌ Do not use `catch(e) { }` (empty catch) — this silently swallows errors.
- ❌ Do not log and continue when the error should fail the test.
- ❌ Do not use `process.exit()` in test or page object code.
- ❌ Do not throw string literals — always throw `Error` objects.
  - ✅ `throw new Error('message')`
  - ❌ `throw 'message'`

---

## 10. Imports and Exports Rules

### General Import Rules

- Use named imports over default imports for clarity and refactor safety.
  - ✅ `import { CustomerPage } from './customerPage';`
  - ❌ `import CustomerPage from './customerPage';`
- Import only what you need — do not use wildcard imports (`import * as ...`) unless wrapping a module.
- Use TypeScript path aliases (configured in `tsconfig.json`) for cross-module imports rather than deeply nested relative paths (e.g., `'../../../common/...'`).
  - Example: `import { X } from 'OrderManagerNew/src/pages/customerPage';`
- Group and order imports logically:
  1. External packages (`@playwright/test`, `path`, etc.)
  2. Internal framework modules (`common/`, `helpers/`, `utils/`)
  3. Local module files (pages, constants, types within the same feature)
- Separate groups with a blank line.

### Export Rules

- Use named exports for all classes, functions, types, and interfaces.
- Do not use `export default` — named exports enable better auto-import and refactoring.
- Export only what is intended to be consumed externally — keep internal helpers unexported.
- Export types and interfaces from dedicated `.types.ts` files.

### Type-Only Imports

- Use `import type { ... }` for types and interfaces that are not used at runtime.
  - This enables better tree-shaking and makes the intent clear.
  - Example: `import type { CustomerSearchResults } from '../types/customer.types';`

### Re-Export Rules

- Use barrel re-exports (`index.ts`) sparingly — only for modules with a clear public API surface.
- Do not create `index.ts` files that re-export everything in a directory just for convenience.
- If using barrel files, ensure they do not create circular dependencies.

### Circular Dependency Prevention

- Do not import between page objects in a way that creates a cycle.
- Extract shared types, interfaces, and utilities into a common module imported by both sides.
- If two page objects need each other, compose them at the fixture level rather than importing directly.

### Forbidden Patterns

- ❌ Do not use `require()` — use ES module import syntax.
  - Exception: `require.resolve()` for Playwright config (`globalSetup`, `globalTeardown`) is acceptable.
- ❌ Do not use dynamic imports (`import()`) in test or page object code without justification.
- ❌ Do not import test data from page objects — data flows from data files to tests to page objects via parameters.
- ❌ Do not import from `node_modules` paths directly — import from the package name.

---

## 11. Comments and Documentation Rules

### General Principles

- Code should be self-documenting first — use clear names before adding comments.
- Comments should explain **WHY**, not **WHAT** — the code already shows what it does.
- Keep comments up to date — stale comments are worse than no comments.
- Write in complete, grammatically correct sentences.

### JSDoc / TSDoc Rules

- Use `/** ... */` JSDoc comments on all public class methods in page objects.
- Include a one-line summary of what the method does.
- Document parameters with `@param` tags when the purpose is not obvious from the name.
- Document return values with `@returns` when the return type is non-trivial.
- Do not add JSDoc to private methods unless the logic is complex.
- Example:
  ```ts
  /**
   * Navigates to the Equipped Gyms Search page in the Earned Store section.
   * Validates that the correct URL is loaded.
   * @returns Promise that resolves when page navigation is complete and verified
   */
  ```

### Inline Comments

- Use `//` for inline comments — placed on their own line above the code they describe.
- Use inline comments to explain non-obvious logic, workarounds, or business rules.
- Do not use inline comments for trivially obvious code.
  - ❌ `const url = page.url(); // get the url`
  - ✅ `// Fallback when left-nav state is collapsed or unavailable in current session.`

### Section Comments

- Use comment headers to group selectors by page section in Selector classes.
  - Example: `//equipped gyms search page`
- Use comment headers in large page objects to delineate method groups (navigation, actions, assertions).

### TODO / FIXME / HACK Comments

- Use `// TODO:` for known improvements or pending work — include a ticket ID if available.
- Use `// FIXME:` for known bugs or broken code that needs attention.
- Use `// HACK:` for intentional workarounds — document why and when it can be removed.
- Do not leave orphaned TODOs without ownership or tracking.

### Test Description Comments

- Test titles (in `test()` blocks) serve as the primary documentation — make them descriptive.
- Add a comment above complex test blocks to explain the scenario or edge case being tested.
- Do not add comments that repeat the test title.

### Forbidden Patterns

- ❌ Do not comment out code — delete it. Use version control to retrieve old code.
- ❌ Do not use block comments (`/* ... */`) for disabling code — use `if(false)` or remove it.
- ❌ Do not add change-log-style comments (e.g., `// Added by John on 2024-01-15`) — use `git blame`.
- ❌ Do not write comments that describe TypeScript syntax or language features.
- ❌ Do not use ASCII art, decorative comment blocks, or excessive separators.

---

## 12. Types and Interfaces Rules

### General Principles

- Use TypeScript's type system to its full extent — avoid `any` at all costs.
- Define explicit types for all public function parameters and return values.
- Let TypeScript infer types only for local variables where the type is obvious.
- Enable `strict` mode and `strictNullChecks` in `tsconfig.json`.

### When to Use Interfaces vs Type Aliases

- Use `interface` for object shapes, especially when they may be extended or implemented.
  - Example: `interface CustomerSearchResults { ... }`
- Use `type` for union types, intersections, mapped types, and utility types.
  - Example: `type Region = 'na' | 'eu' | 'au';`
- Be consistent within the project — do not mix `interface` and `type` for similar constructs.

### Naming Rules

- Interfaces and types must use PascalCase (e.g., `BasicInfoTabData`, `TestCaseStatus`).
- Do not prefix interfaces with `I` (e.g., `ICustomer`) — this is a C# convention, not TypeScript.
- Enum names must use PascalCase; enum members must use PascalCase or `UPPER_SNAKE_CASE`.
- Name types after the domain concept they represent — not after their usage location.

### File Organization

- Place types and interfaces in dedicated `.types.ts` files under the `types/` directory.
- Each feature/module should have its own `.types.ts` file (e.g., `customer.types.ts`, `order.types.ts`).
- Use `global.d.ts` only for ambient declarations and module augmentations.
- Do not scatter type definitions across page object or test files.

### Type Safety Rules

- Do not use `any` — use `unknown` if the type is truly unknown, then narrow with type guards.
- Do not use `as` type-casting unless absolutely necessary — prefer type narrowing.
- Use `Record<string, T>` instead of `{ [key: string]: T }` for index signatures.
- Use `readonly` for properties that should not be mutated after creation.
- Use optional (`?`) properties instead of `T | undefined` when the property may be absent.

### Generic Types

- Use generics when a function or class works with multiple types (e.g., `assertFieldMismatchErrors<T>`).
- Constrain generics with `extends` when possible (e.g., `T extends Record<string, any>`).
- Keep generic type parameter names descriptive when there are multiple (e.g., `TInput`, `TOutput` vs `T`, `U`).

### Enum Rules

- Use string enums over numeric enums for readability and debuggability.
- Use `const enum` only when the project does not need runtime enum access.
- Prefer union types over enums when the set of values is small and fixed.
  - Example: `type Mode = 'create' | 'update';` is preferred over `enum Mode { Create, Update }`.

### Forbidden Patterns

- ❌ Do not use `any`.
- ❌ Do not use `Object`, `{}` or `object` as types — use specific interfaces or `Record<>`.
- ❌ Do not export mutable objects as constants — use `as const` for literal object types.
- ❌ Do not duplicate type definitions across files — define once and import.
- ❌ Do not use type assertions (`as`) to bypass type errors — fix the underlying type mismatch.

---

## 13. Test Data and Fixture Rules

### Test Data Principles

- Test data must be decoupled from test logic — store in dedicated `data/` directories or files.
- Export test data as named constants, arrays, or factory functions.
- Do not hard-code test data (IDs, emails, names) directly in test files or page objects.
- Test data must be environment-agnostic — use configuration or parameters for environment-specific values.
- Sensitive test data (passwords, API keys) must come from environment variables or secure config, never from source code.

### Test Data Organization

- Place test data files alongside or near the tests that consume them (e.g., `tests/data/`).
- Name data files descriptively (e.g., `earnedStoreData.ts`, `customerTestData.ts`).
- Group related constants into exported objects or named exports.
  - Example: `export const SEARCH_STATUS = [...];`
  - Example: `export const GYM_TYPES = [...];`
- Use `UPPER_SNAKE_CASE` for constant data arrays and objects.

### Dynamic Test Data

- Use factory functions or helper methods for data that needs to be unique per run.
- Use suffix generators (e.g., `generateUniqueSuffix`) to ensure data isolation between parallel tests.
- Do not rely on pre-existing data in the system unless the test verifies read-only behavior.

### Fixture Rules

- Define all page object fixtures in a single `customFixture.ts` file.
- Use `base.extend<T>()` to type the fixture object.
- Each fixture must instantiate a single page object with the Playwright `page`.
- Use descriptive fixture names matching the camelCase version of the page object class.
- Region and environment fixtures should provide the correct configuration for the current test run.

### Fixture Scoping

- Default to test-scoped fixtures (each test gets a fresh instance).
- Use worker-scoped fixtures only for expensive setup that is safe to share across tests (e.g., auth state).
- Do not share mutable state across tests via fixtures — this causes flakiness.

### Fixture Teardown

- If a fixture allocates resources (API-created test data), implement cleanup in the fixture's teardown.
- Await all cleanup operations.
- Do not rely on global teardown for per-test cleanup.

### Forbidden Patterns

- ❌ Do not define test data inline in `test()` blocks — extract to data files.
- ❌ Do not use `Math.random()` directly — use the framework's `uniqueSuffix` utilities.
- ❌ Do not create fixtures that depend on other fixtures' internal state — fixtures must be independent.
- ❌ Do not instantiate page objects inside test bodies — use fixtures exclusively.
- ❌ Do not put API client setup in test files — encapsulate in fixtures or utility modules.

---

## 14. Wait and Retry Rules

### General Principles

- Never use hard-coded waits (`page.waitForTimeout`, `setTimeout`).
- Always wait for a specific condition: element visibility, network state, URL change, etc.
- Playwright's built-in auto-waiting covers most scenarios — rely on it before adding explicit waits.
- Explicit waits should be the exception, not the norm.

### Playwright Auto-Waiting

- Playwright actions (`click`, `fill`, `check`, etc.) auto-wait for the element to be actionable.
- Playwright assertions (`expect`) auto-retry until timeout.
- Do not add `waitForSelector` before actions that already auto-wait.
- Trust the framework — add explicit waits only when auto-waiting is insufficient.

### Explicit Wait Strategies (In Order of Preference)

1. `expect(locator).toBeVisible()` — auto-retrying, assertion-based.
2. `locator.waitFor()` — waits for element to match a state (visible, hidden, attached, detached).
3. `page.waitForSelector()` — lower-level, useful for dynamic selectors.
4. `page.waitForURL()` — wait for navigation to complete to a specific URL.
5. `page.waitForLoadState('networkidle')` — wait for no network activity. Use sparingly.
6. `page.waitForResponse()` / `page.waitForRequest()` — wait for specific API calls.

### Loading Indicator Pattern

- Before interacting with a table/grid, wait for loading indicators to disappear.
- Centralize loading indicator waits in base page helper methods (e.g., `waitForGridToSettle`).
- Do not duplicate loading indicator logic across page objects.

### Timeouts

- Use the global timeout (60s × 3 = 180s) from `playwright.config.ts` as the default.
- Use `actionTimeout` (30s) for individual actions.
- Use `expect` timeout (40s) for assertions.
- Override timeouts per-action only when justified — document the reason.
- Do not set timeouts to extremely high values to hide flakiness.

### Retry Configuration

- Configure retries in `playwright.config.ts` — do not implement custom retry loops in tests.
- Use `retries: 2` for CI, `retries: 0` for local development.
- If a test is consistently flaky, fix the root cause rather than increasing retries.

### Forbidden Patterns

- ❌ Do not use `page.waitForTimeout()` — this is a hard sleep and indicates a design problem.
- ❌ Do not use `while` loops with sleep for polling — use Playwright's `expect` with timeout.
- ❌ Do not add arbitrary delays "just in case" — identify the actual condition to wait for.
- ❌ Do not ignore timeout errors — they indicate a real problem (element not found, page not loaded).
- ❌ Do not set global timeout to > 5 minutes without team consensus.

---

## 15. API and Network Rules

### General Principles

- Use Playwright's `APIRequestContext` for API calls — do not use external HTTP libraries (`axios`, `fetch`).
- API utilities must reside in `utils/api/` directory.
- API calls in tests should be used for test data setup/teardown, not as a replacement for UI tests.
- Separate API helper methods from page object methods — they serve different purposes.

### API Client Rules

- Centralize API request configuration (base URL, headers, auth) in a reusable client module (e.g., `client.ts`).
- Do not hard-code API URLs — derive from environment configuration.
- Always type API request bodies and response shapes using interfaces from `.types.ts` files.
- Handle authentication tokens via fixtures or global setup — not inline in tests.

### Request / Response Handling

- Always check response status before processing the body.
- Use `response.ok()` or `response.status()` to validate the API call succeeded.
- Parse JSON responses with `await response.json()` and type the result.
- Log request and response details in case of failure for debugging.

### API in Test Data Setup

- Use API calls in `beforeEach` or fixtures to create prerequisite data (e.g., create a customer via API).
- Clean up API-created data in `afterEach` or fixture teardown.
- Name API setup methods clearly (e.g., `createCustomerFromApi`, `deleteOrderViaApi`).

### Network Interception

- Use `page.route()` for mocking or intercepting network requests only in targeted tests.
- Do not globally mock APIs — tests should exercise real integrations unless specifically testing edge cases.
- Use `page.waitForResponse()` to synchronize on specific API calls during UI interactions.

### Forbidden Patterns

- ❌ Do not use `fetch()` or `axios` — use Playwright's built-in request API.
- ❌ Do not hard-code bearer tokens or API keys — source them from environment or config.
- ❌ Do not make API calls with side effects (create, update, delete) without cleanup.
- ❌ Do not ignore API error responses — validate and fail fast.
- ❌ Do not mix API and UI assertions in the same test without clear separation.

---

## 16. Project Structure Rules

### Top-Level Directory Layout

```
code/
├── common/               — Shared framework utilities, config, setup
├── <Module>/             — Feature-specific modules (e.g., OrderManagerNew, Planning)
│   └── src/
│       ├── pages/        — Page Object Model classes
│       ├── tests/        — Test spec files, grouped by feature subdirectories
│       │   └── data/     — Test data constants and factories
│       ├── constants/    — Static values, selectors
│       │   └── selectors/ — Per-module selector classes
│       ├── types/        — TypeScript type/interface definitions
│       ├── utils/        — Utility functions (API, assertions, locator helpers, etc.)
│       │   ├── api/
│       │   ├── assertions/
│       │   ├── auth/
│       │   ├── common/
│       │   ├── date/
│       │   └── locator/
│       └── helpers/      — Fixtures, environment helpers, login setup
│           └── fixtures/
├── docker/               — Dockerfile and entrypoint scripts
└── devops/               — CI/CD pipeline definitions
```

### Module Isolation Rules

- Each application module (`OrderManagerNew`, `Planning`, `Sweeper`, etc.) must have its own `src/` subtree.
- Modules must not directly import from each other's `src/` directories — shared code goes in `common/`.
- If two modules need the same utility, promote it to `common/`.

### Common Module Rules

- `common/` contains framework-wide shared code: config loaders, global setup, Azure DevOps integration, login.
- Do not place module-specific logic in `common/` — only genuinely shared code.
- Configuration loaders must follow the `*ConfigLoader.ts` naming convention.

### Separation of Concerns

| Directory | Responsibility |
|-----------|---------------|
| `pages/` | Browser interaction only. No test data, no assertions beyond guards. |
| `tests/` | Test orchestration. No direct browser interaction — delegate to page objects. |
| `constants/` | Static selector strings and configuration constants. No logic. |
| `types/` | Type definitions only. No runtime code. |
| `utils/` | Pure helper functions. No Playwright page dependency unless explicitly designed for it. |
| `helpers/` | Fixture definitions, environment resolution, login setup. |

### Config Files

- `playwright.config.ts` must live at the `code/` root level.
- `tsconfig.json` must live at the `code/` root level with path aliases configured.
- `appsettings.json` for environment config. `appsettings.example.json` as a committed template.
- `docker-compose.yml` and CI/CD pipelines at the repository root.

### Forbidden Patterns

- ❌ Do not create deeply nested directories beyond 4 levels from `code/`.
- ❌ Do not place page objects in `tests/` or tests in `pages/`.
- ❌ Do not mix concerns: no assertions in constants, no selectors in types, no data in utils.
- ❌ Do not create one-off scripts at the root level — place them in an appropriate utility directory.
- ❌ Do not commit `node_modules`, `test-results`, or `allure-results` to version control.
