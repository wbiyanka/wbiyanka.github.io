---
layout: post
title: "Test Automation Foundations — What I Wish I Knew Sooner"
date: 2026-07-08
description: "Core principles of test automation that every intermediate QA engineer should internalise: maintainability, reliability, and the testing pyramid."
---

A few years into automation, I realised that knowing a framework's API is the easy part. The hard part is building suites that survive team changes, application rewrites, and the thousand small edits every codebase goes through.

This post covers the foundational lessons that separate flaky, throwaway scripts from automation that teams actually trust and maintain.

---

## The Testing Pyramid Still Matters

You have seen the pyramid: unit at the bottom, service/integration in the middle, E2E at the top. It is not a suggestion — it is a cost model.

| Layer | Speed | Cost to maintain | Confidence per test |
|-------|-------|------------------|---------------------|
| Unit  | ms     | low              | low (isolated)      |
| API   | seconds | medium          | medium              |
| E2E   | minutes | high            | high (full flow)    |

A healthy suite is heavy on the bottom. If you find yourself writing more E2E tests than API or unit tests, your suite will be slow and brittle.

> **Rule of thumb**: one E2E test per critical user journey, one API test per endpoint behaviour, one unit test per logic branch.

---

## Flaky Tests Are a Rot

A flaky test — one that passes and fails without code changes — erodes trust faster than a missing test. Teams learn to ignore red builds, and real failures slip through.

Common root causes and what to do about them:

### Timing / Race Conditions

```java
// Bad — brittle
Thread.sleep(3000);

// Better — explicit wait
wait.until(ExpectedConditions.elementToBeClickable(By.id("submit")));
```

Always prefer explicit waits over sleep. Set reasonable timeouts (10–15 seconds) so failures surface quickly.

### Shared State

Tests that depend on a specific database state and run in parallel will collide. Solutions:

- **Fresh state per test** — seed data in `@Before` / setup, clean up in teardown
- **Immutable fixtures** — use read-only reference data where possible
- **Parallel-safe identifiers** — suffix test data with a unique run ID

### External Dependencies

Third-party APIs, email services, and payment gateways are unreliable in test environments. Stub or mock them in API and unit layers. Only hit real dependencies in a small number of smoke tests.

---

## Page Objects Are a Minimum, Not a Goal

Wrapping locators in page objects is table stakes. The real value comes from designing them so that UI changes cause one change, not a cascade.

```java
// Before — locator spread across tests
driver.findElement(By.cssSelector(".btn-primary")).click();

// After — one source of truth
public class LoginPage {
    private By submitButton = By.cssSelector(".btn-primary");

    public void clickSubmit() {
        driver.findElement(submitButton).click();
    }
}
```

Go further: model the *behaviour*, not the page. A `LoginPage.loginAs(user)` method is more useful than exposing each field and button separately.

---

## Separate What You Test From How You Test

Your test logic should not be coupled to your automation framework. If you swap Selenium for Playwright, your test scenarios should barely change.

```
src/
  tests/
    login.spec.ts          — pure scenario logic
  pages/
    LoginPage.ts           — framework-specific locators + actions
  api/
    AuthClient.ts          — API wrapper (also framework-specific)
```

This separation means you can update the `pages/` layer without rewriting your tests.

---

## Data Setup Is Part of the Test

A test that assumes "the user already exists" will fail on a fresh environment. Make data setup explicit:

- **API calls** in `@Before` to create the necessary state
- **SQL scripts** for complex setups
- **Factories** (e.g. Factory Bot, Test Data Factory) for generating valid objects

A test should be runnable on an empty database with no manual preconditions.

---

## CI Integration Is Non-Negotiable

A test suite that only runs on your laptop is a personal script, not team automation. From day one:

1. Run tests on every pull request
2. Fail the build if tests fail
3. Keep the suite fast enough that developers will run it locally (< 10 minutes is a good target)
4. Publish reports (HTML, JUnit XML) so anyone can see what failed

---

## Measuring What Matters

| Metric | What it tells you |
|--------|-------------------|
| Pass % over time | Are tests getting flakier? |
| Execution time trend | Is the suite slowing down? |
| Tests per engineer per month | Is coverage keeping up with development? |
| Time to feedback (push to CI result) | Are tests fast enough to be part of the workflow? |

Don't track test count for its own sake. A suite of 200 reliable tests is worth more than 2000 flaky ones.

---

## Summary

Good automation foundations are boring. They are about explicit waits, clean separation of concerns, reliable data setup, and fast CI feedback. Master these and your suites will be trusted tools instead of maintenance burdens.

The framework will change. These principles will not.
