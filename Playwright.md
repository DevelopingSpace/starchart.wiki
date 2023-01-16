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
Codegen is provided with playwright and allows auto generation of tests based on browser inputs. Once you have a local dev instance of your app running, you can use `npx playwright codegen URL` to generate tests for actions on the page specified by the URL.  
In the following example with an extremely basic form, localhost:3000 was used:  
`npx playwright codegen localhost:3000`

<img width="1080" alt="after running codegen command" src="https://user-images.githubusercontent.com/67077705/212674826-5042daff-3013-44e0-8880-a14b4e3664c5.png">

The URL specified is opened in an incognito window with the playwright inspector. The playwright inspector allows the recording of actions and outputs the generated code. Typing `Test` in the description field and clicking `Save` resulted in the following code:  
 
<img width="500" alt="image" src="https://user-images.githubusercontent.com/67077705/212676023-eb9d483a-926c-4643-b527-183a0f310236.png">

In addition the `Pick Locator` button allows you to select any element on the page and get a selector for it.

## Additional options
Codegen also provides additional options such as emulating different screen sizes and devices as well as saving cookies and localstorage between tests to eliminate the need to login. More information can be found [here](https://playwright.dev/docs/codegen).

# Test Reports
Playwright has [multiple reporters](https://playwright.dev/docs/test-reporters) that generate reports in different formats, including an HTML Reporter.  
The HTML Reporter generates a folder containing the reports. This page can be served as a web page.  

# Trace Viewer
Trace Viewer allows viewing of test run traces, which helps in visualizing actions in tests.  
By default, traces are recorded on the 1st rerun of a test. Thus, is a test fails, the next time it is retired will generate a trace.

Traces can be viewed by opening the HTML Report for a failed test under the `Traces` tab. Viewing a trace shows a timeline view of how the test run went.  
More information can be found [here](https://playwright.dev/docs/trace-viewer).