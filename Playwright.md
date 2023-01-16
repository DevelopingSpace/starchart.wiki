# Overview
[Playwright](https://playwright.dev/) is a framework used for end-to-end testing of web applications. End-to-end testing is meant to simulate how a user would use the application.  
Playwright supports multiple languages including JavaScript, TypeScript and has a bunch of cool features, including:
- Tests can be run in multiple browser engines - chromium (used by Google Chrome, chromium based Microsoft Edge, etc.), firefox, and webkit (Safari and other iOS browsers)  
- Tests can be made resilient to failure due to race conditions. For example, a test can fail if a test condition for an element is run before the element has loaded on the page. This causes flaky tests, tests which pass sometimes and fail sometimes. Playwright automatically waits for a set of conditions before a condition is tested.   
  Check [this page](https://playwright.dev/docs/actionability) for detailed breakdown of the checks performed for different actions such as `click`, `fill`.
- Tests are isolated by default without any setup. Each test runs in its own `BrowserContext`, which is similar to a browser profile. This eliminates the need to think about the order in which the tests will be run. It also makes it easy to debug failing tests as the cause of failure will never be something in another test.
- Multiple useful tools that help in writing and debugging tests. [Codegen](https://playwright.dev/docs/codegen#running-codegen) can be used to automatically generate tests by simply performing actions in a web browser. [Trace Viewer](https://playwright.dev/docs/trace-viewer) allows viewing of test run traces - it is possible to play back through each action of a test.

# Test Syntax
Writing tests boils down to actions and assertions:
```
do something on some element
expect something to happen
```

The following tests that a `About Us` link works correctly:
```js
test('about us link', async ({ page }) => {
  await page.goto('https://test-route/');

  // Click the About Us link
  await page.getByRole('link', { name: 'About Us' }).click();

  // Expect the URL to contain /about 
  await expect(page).toHaveURL(/.*\/about/);
});
```

_Refer to [this](https://playwright.dev/docs/api/class-locator) for a list of actions_  
_Refer to [this](https://playwright.dev/docs/test-assertions) for a list of assertions_


## Test Hooks
It is also possible to use test hooks such as `beforeEach`, `beforeAll`, `afterAll` ([full list here](https://playwright.dev/docs/api/class-test)).  
For example, to navigate test different links on one page, we would want to navigate to that page before all the tests:  

```js
test.beforeEach(async ({ page }) => {
  await page.goto('https://page-url-here/');
});
```

_Note:_ It is also possible to specify a base URL to be used for all tests in the configuration file (`playwright.config.js`) with the `baseURL` option. More details about configuration can be found [here](https://playwright.dev/docs/test-configuration#global-configuration).

# Codegen

# Trace Viewer