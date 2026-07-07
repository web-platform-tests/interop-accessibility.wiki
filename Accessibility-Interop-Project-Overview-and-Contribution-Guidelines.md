# Accessibility Interop Overview and Contribution Guidelines

## Web Platform Tests (WPT) Overview

The Web Platform Tests (WPT) project  is a “cross-browser test suite for the Web-platform stack”. Its main goals are described on the [Web Platform Tests](https://web-platform-tests.org/) website:

“Writing tests in a way that allows them to be run in all browsers gives browser projects confidence that they are shipping software which is compatible with other implementations, and that later implementations will be compatible with their implementations. This in turn gives Web authors/developers confidence that they can actually rely on the Web platform to deliver on the promise of working across browsers and devices without needing extra layers of abstraction to paper over the gaps left by specification editors and implementers.”

Additional resources to learn more about WPT:
* [web-platform-tests GitHub repo README](https://github.com/web-platform-tests/wpt)
* [Web Platform Tests homepage](https://web-platform-tests.org/index.html)
* [Introduction to the web-platform-tests (YouTube)](https://www.youtube.com/watch?v=zuK1uyXPZS0)

## Accessibility Interop Group

The [Interop Project](https://github.com/web-platform-tests/interop) is an integral component of WPT:

> “The goal of the Interop Project is to improve the web by making it easier to make websites and web apps that work in every browser or browser engine at the same time.”

The Interop Project investigates specific focus areas ([2024 Interop focus areas dashboard](https://wpt.fyi/interop-2024)) and specifically, the Accessibility Interop group focuses on web platform accessibility testing.

From the [accessibility-interop GitHub repo README](https://github.com/web-platform-tests/interop-accessibility):

> “Contributors from Apple, Mozilla, Igalia, Bocoup, Adobe, Hilton, Microsoft, Google, and many more individual web developers collaborated to kickstart a continuous integration, interoperable, accessibility testing project in all major browsers. To date, this is the only known project that stands to improve the state of accessibility across the entire Web, regardless of which platform, browser, or assistive technology you may be using or testing.”

The group usually meets on the first Tuesday of the month to discuss current accessibility investigation and focus area topics, accessibility tests, yearly investigation progress and open issues. 

To participate in the monthly Zoom meetings, please reach out to [Simon Pieters (@zcorpan)](https://github.com/zcorpan).

Related group: [Accessible Rich Internet Applications (ARIA) Working Group](https://www.w3.org/WAI/ARIA/).

## Accessibility Testing Overview

### Why Are We Doing This?

Prior to WPT, browser vendors primarily wrote engine-specific, internal tests to check accessibility. This sometimes resulted in inconsistent behavior between browsers, whether due to testing of different edge cases or differing interpretations of the specifications. In addition, for web developers that may be frustrated by code that should “just work”, writing engine-specific tests is an opaque, non-trivial task. For example, if an ARIA attribute is supported in all but one browser, what can a developer do to get this fixed at the browser level?

Using the WPT framework, the Interop Accessibility project enables developers to write a single automated test that runs in all major browser engines; once submitted to WPT, browser bugs can then be raised, systematically tracked and ultimately resolved in a transparent manner.

By empowering web developers to make the web more interoperable, we achieve numerous accessibility benefits:
* Helping to build a web that accessible by default
* Surfacing browser implementation gaps and unexpected accessibility behaviors per specifications
* Preventing regression of accessibility bugs
* Freeing up time spent on debugging/addressing accessibility during development

To learn more, see [WebKit blog: Improving Web Accessibility with Web Platform Tests](https://webkit.org/blog/15400/improving-web-accessibility-with-web-platform-tests/).

### Web Automation Stack

At a high level, platform accessibility APIs expose browser-generated accessibility information about user interfaces (UI). This metadata (e.g., role, name, state) is then relayed to users of assistive technologies to understand the purpose and structure of UI: 

![web automation stack](https://github.com/user-attachments/assets/ae5fa7c2-aa3a-49da-aa5b-7fad3cdcaf70)
Source: https://github.com/w3c/aria/blob/main/documentation/tests.md

Browser engines have internal, engine-specific tests however, WPT facilitates cross-browser testing via WebDriver.

### WebDriver & Accessibility Introspection

We’re able to write JavaScript-based tests to test accessibility-focused [web platform features](https://html-now.github.io/) using the WPT infrastructure which includes:
* [testharness.js](https://wpt-docs.readthedocs.io/en/latest/_writing-tests/testharness-api.html) - WPT library/framework for writing tests.
* [testdriver.js](https://web-platform-tests.org/writing-tests/testdriver.html) - WPT library for test automation (e.g., simulating a keypress).
* [WebDriver](https://www.w3.org/TR/webdriver2/) - Specification that codifies platform-independent browser remote control and in particular enables automated testing. WebDriver implementations across browsers:
    * [Safari WebDriver](https://developer.apple.com/documentation/webkit/about_webdriver_for_safari)
    * [Firefox WebDriver](https://firefox-source-docs.mozilla.org/testing/geckodriver/index.html)
    * [Chrome WebDriver](https://developer.chrome.com/docs/chromedriver)

At present, WebDriver supports the following accessors for querying accessibility object properties:
* [Get Computed Label](https://www.w3.org/TR/webdriver2/#get-computed-label) - Returns an element’s [accessible name](https://www.w3.org/TR/accname-1.1/#dfn-accessible-name). 
* [Get Computed Role](https://www.w3.org/TR/webdriver2/#get-computed-role) - Returns an element’s [WAI-ARIA role](https://w3c.github.io/aria/#introroles).

**Note**: See also [web-platform-tests.org](http://web-platform-tests.org/) for additional function documentation on [`get_computed_label()`](https://web-platform-tests.org/writing-tests/testdriver.html#test_driver.get_computed_label) and [`get_computed_role()`](https://web-platform-tests.org/writing-tests/testdriver.html#test_driver.get_computed_role).

As part of the [2024 accessibility interop investigation](https://github.com/web-platform-tests/interop-accessibility/issues/90), additional accessibility accessors are being explored to query more than label/role for an accessible node.

### WPT Accessibility Directories

WPT contains tests for many web features/technologies and there is no single “accessibility” directory. Below are common locations for accessibility-focused tests:

| [WPT directory (/wpt)](https://github.com/web-platform-tests/wpt)                     | Tested Specifications                                                                                                                                                                                                                                     |
| ------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [/accessibility](https://github.com/web-platform-tests/wpt/tree/master/accessibility) | Primarily accessibility crash tests (and not for testing accessibility specs)                                                                                                                                                                             |
| [/accname](https://github.com/web-platform-tests/wpt/tree/master/accname)             | [Accessible Name and Description Computation](https://www.w3.org/TR/accname-1.2/)                                                                                                                                                                         |
| [/core-aam](https://github.com/web-platform-tests/wpt/tree/master/core-aam)           | [Core Accessibility API Mappings](https://www.w3.org/TR/core-aam-1.2/)                                                                                                                                                                                    |
| [/css](https://github.com/web-platform-tests/wpt/tree/master/css)                     | For accessibility testing of [CSS](https://www.w3.org/TR/css-2023/) browser behavior. Currently, we only have CSS tests in [wpt/css/css-display/accessibility](https://github.com/web-platform-tests/wpt/tree/master/css/css-display/accessibility).      |
| [/dpub-aam](https://github.com/web-platform-tests/wpt/tree/master/dpub-aam)           | [Digital Publishing Accessibility API Mappings](https://www.w3.org/TR/dpub-aam-1.0/)                                                                                                                                                                      |
| [/html-aam](https://github.com/web-platform-tests/wpt/tree/master/html-aam)           | [HTML Accessibility API Mappings](https://www.w3.org/TR/html-aam-1.0/)
| [/svg-aam](https://github.com/web-platform-tests/wpt/tree/master/svg-aam)             | [SVG Accessibility API Mappings](https://www.w3.org/TR/svg-aam-1.0/)                                                                                                                                                                                      |
| [/wai-aria](https://github.com/web-platform-tests/wpt/tree/master/wai-aria)           | [ARIA](https://www.w3.org/TR/wai-aria-1.2/), includes ARIA roles/states/properties. Here, you’ll also find useful ARIA utilities when writing tests (see [wpt/wai-aria/scripts](https://github.com/web-platform-tests/wpt/tree/master/wai-aria/scripts)). |

## Writing WPT Accessibility Tests 

### Getting Started

See machine setup steps for [Running WPT Tests for ARIA and Related Specs](https://github.com/w3c/aria/blob/main/documentation/wpt.md).

### Example Test File Structure

Accessibility tests are simply HTML files with some data attributes that provide hooks for WPT test execution and reporting. 

As an example, here’s an excerpt from the button roles test ([wpt/wai-aria/role/button-role.html](https://github.com/web-platform-tests/wpt/blob/master/wai-aria/role/button-roles.html)):

```html
<!doctype html>
<html>
<head>
  <title>Button-related Role Verification Tests</title>
  <script src="/resources/testharness.js"></script>
  <script src="/resources/testharnessreport.js"></script>
  <script src="/resources/testdriver.js"></script>
  <script src="/resources/testdriver-vendor.js"></script>
  <script src="/resources/testdriver-actions.js"></script>
  <script src="/wai-aria/scripts/aria-utils.js"></script>
</head>
<body>

<p>Tests <a href="https://w3c.github.io/aria/#button">button</a> and related roles.</p>

<div role="button" aria-haspopup="false" data-testname="button aria-haspopup false" data-expectedrole="button" class="ex"></div>
…

<script>
AriaUtils.verifyRolesBySelector(".ex");
</script>

</body>
</html>
```

Notable callouts:
* The `<title>` tag serves as the page title. Usually, this is the name of the test, e.g., “Button-related Role Verification Tests”.
* The `<script>` tags in the <head> import external WPT scripts required for test execution.
* The actual test declaration, e.g., in the example above, we have a `<div role=”button”>` that we’re asserting has a “button” role. Specifically, note the `data-expectedrole` attribute used to assert what we’re looking for, and the `data-testname` attribute that serves as a test descriptor.
* The `<script>` block at the bottom of the `<body>` tag references a helpful function. Here, we’re using the ARIA utility `verifyRolesBySelector()` function on all elements matching the `.ex` selector to verify their role. 

### Promise Tests, Assertions & Accessibility WPT Utilities

Returning to our button example above, let’s look at this test:

```html
<div role="button" aria-haspopup="false" data-testname="button aria-haspopup false" data-expectedrole="button" class="ex"></div>
```

It would be cumbersome to write WebDriver accessibility accessor functions for every HTML test file. To simplify testing efforts, what we want to do is write HTML markup, provide a test name (via `data-testname`) and assert some accessibility information about the DOM element (e.g., WebDriver `get_computed_role()` returns "button" for this example test). 

Fortunately, we have ARIA helper functions available in [wpt/wai-aria/scripts/aria-utils.js](https://github.com/web-platform-tests/wpt/blob/master/wai-aria/scripts/aria-utils.js). Our button test uses `verifyRolesBySelector()` from `aria-utils.js`:

```js
 /*
  Tests computed ROLE of all elements matching selector
  against the string value of their data-expectedrole attribute.
 */

  verifyRolesBySelector: function(selector, roleTestNamePrefix) {
    const els = document.querySelectorAll(selector);
    if (!els.length) {
      throw `Selector passed in verifyRolesBySelector("${selector}") should match at least one element.`;
    }
    for (const el of els) {
      let role = el.getAttribute("data-expectedrole");
      let testName = el.getAttribute("data-testname") || role; // data-testname optional if role is unique per test file
      if (typeof roleTestNamePrefix !== "undefined") {
        testName = roleTestNamePrefix + testName;
      }
      promise_test(async t => {
        const expectedRole = el.getAttribute("data-expectedrole");
        const computedRole = await test_driver.get_computed_role(el);
        assert_equals(computedRole, expectedRole, el.outerHTML);
      }, `${testName}`);
    }
  }
```

Notable callouts:
* We don’t need to call the WebDriver accessibility accessors (i.e., `get_computed_role()`, `get_computed_label()`) in this test because it happens within `verifyRolesBySelector()` here: 
```js
const computedRole = await test_driver.get_computed_role(el);
```
* For each of our tests, the ARIA utility functions use a [Promise test](https://web-platform-tests.org/writing-tests/testharness-api.html#promise-tests) which is a method of reliably executing code in an asynchronous manner. The important thing to note here is the assertion:
```js
assert_equals(computedRole, expectedRole, el.outerHTML);
```

**Note**: This section is mostly informative. Besides including `aria-utils.js` in your test file’s `<script>` block, you won’t be interacting much with `aria-utils.js` unless new global functionality is needed to support test authoring.

## Test Authoring & Best Practices

After machine setup (see “Getting Started” above), the general process for writing accessibility tests:
* [Create a new Interop Accessibility issue](https://github.com/web-platform-tests/interop-accessibility/issues/new/choose), or assign yourself an existing issue (e.g., from [ARIA](https://github.com/w3c/aria), [Accessibility Interop](https://github.com/web-platform-tests/interop-accessibility) repos). For existing issues, we suggest starting with issues tagged “good first issue”
* Determine where the accessibility test file should reside (see “WPT Accessibility Directories” section)
* After writing the test, submit a pull request (PR)
* Address feedback from others and iterate on the test
* Once approved, merge PR

Below is example HTML scaffolding that can be used as a template for new test files:

```html
<!doctype html>
<html>
<head>
  <title>MY TEST NAME</title>
  <script src="/resources/testharness.js"></script>
  <script src="/resources/testharnessreport.js"></script>
  <script src="/resources/testdriver.js"></script>
  <script src="/resources/testdriver-vendor.js"></script>
  <script src="/resources/testdriver-actions.js"></script>
  <script src="/wai-aria/scripts/aria-utils.js"></script>
</head>
<body>
  <h1>MY TEST NAME</h1>
  <p>Tests <a href="W3C-Spec-Link">W3C SPEC HERE</a> AND SOME ADDITIONAL CONTEXT HERE.</p>

  <!-- 
     YOUR TESTS GO HERE 
  -->
  <script>
    /* 
    ARIA Utils you may need which is usually one or more of the following:

     AriaUtils.verifyLabelsBySelector(".ex-label");
     AriaUtils.verifyRolesBySelector(".ex-role");
     AriaUtils.verifyGenericRolesBySelector(".ex-generic"); 
     */
  </script>
</body>
</html>
```

Some helpful tips to streamline test authoring and ensure test consistency across accessibility interoperability work:
* Validate HTML such as with the [W3C’s Markup Validation Service](https://validator.w3.org/)
* Always run tests locally (see “Test Execution” section)
* Provide links to relevant parts of a specification or standard being tested
* Provide comments for related/open issues as needed, e.g.,
```html
<!-- Embedded controls tested in ./comp_embedded_control.html -->
```
* Name your HTML file descriptively, e.g., `aria-hidden-tested-via-label.html`
* Alphabetize tests where possible, and/or provide structure via heading tags (e.g., `<h2>`) to better organize tests
* Ensure that test names supplied via `data-testname` are globally unique within the WPT Project. Generally, more descriptive (and verbose) test names are preferred
  * Test names should match CSS selector syntax when possible.
* Ensure `id`s when referencing elements are unique (e.g., `<span id=”s7”>`)
* Links without a destination can use an `href` value of “#”, e.g., `<a href=”#”>`
* Images without a URL source can use a `src` value of `src="data:image/gif;base64,R0lGODlhAQABAIAAAP///wAAACH5BAEAAAAALAAAAAABAAEAAAICRAEAOw=="`
* For PRs
    * PRs should use descriptive names, e.g., “display: contents accessibility tests” 
    * Ensure all PR checks have passed which includes a lint check, e.g.,:
![All pull request checks have passed](https://github.com/user-attachments/assets/af24404f-986b-4df0-96a9-7c5ea4a84da9)

It’s strongly encouraged to take a look at past accessibility tests (see “WPT Accessibility Directories” section) to familiarize yourself with existing tests, testing approaches, test file structure and general inspiration!

## Test Execution & Viewing Results

WPT supports a robust continuous integration (CI) environment maintained by W3 members. This means that tests pushed to the WPT repo are automatically run and published to the live [WPT dashboard](https://wpt.fyi/) so results can be seen in real-time across the latest, publicly released browser engines.

Please see below for a high-level overview of WPT and how tests interact with the WPT infrastructure:
![WPT infrastructure overview](https://github.com/user-attachments/assets/b38860b8-f7ed-40cb-8f17-f8d47cabeac4)

Tests are executed in two ways:
### 1. Running WPT tests locally
Tests are executed in your terminal using the following [wpt command](https://github.com/web-platform-tests/wpt?tab=readme-ov-file#command-line-tools):
```bash
./wpt run --log-mach-level debug --log-mach - --webdriver-arg="--diagnose" <BROWSER> <FILE PATH>
```

For example, the following browser-specific commands run the existing name calculation test (https://github.com/web-platform-tests/wpt/blob/master/accname/name/comp_label.html); note the parameters at the end of the command specifying the browser engine to use for execution and test file path:

**Safari**: 
```bash
./wpt run --log-mach-level debug --log-mach - --webdriver-arg="--diagnose" safari /Desktop/wpt/accname/name/comp_label.html
```

**Chrome**:
```bash
./wpt run --log-mach-level debug --log-mach - --webdriver-arg="--diagnose" chrome /Desktop/wpt/accname/name/comp_label.html
```
**Firefox**:
```bash
./wpt run --log-mach-level debug --log-mach - --webdriver-arg="--diagnose" firefox /Desktop/wpt/accname/name/comp_label.html
```

**Note**: As part of executing WPT tests locally, depending on the browser, you may be prompted within the CLI to download the associated webdriver.

### 2. Filing a Pull Request (PR) to the WPT remote repository
Push a commit to your test branch and view the test results using the PR checks (such as the pull request’s “Checks” tab under “wpt.fyi” checks). Select "Latest Results" to see the pass/fail stats for all engines, or "View Comparison" to see before and after results for a single engine. 
![WPT test PR check page](https://github.com/user-attachments/assets/1be10329-3fb0-44f7-84ca-185d3a046751)

If you see generic failures across the board such as this:
![Chrome. Firefox, and Safari all showing ambiguous 'Error' text](https://github.com/user-attachments/assets/9f9d7aa6-9be6-4492-9775-c48e74a98ed7)

Try enabling the "Show Details" switch for more information... It may be an authoring error in the test file.
![Details switch on, displaying more meaningful author error: "duplicate test name"](https://github.com/user-attachments/assets/fa74afaf-2dc4-461d-8fdf-33a684759553)


## Troubleshooting

The following are common error messages when running tests locally:

* “**Duplicate test names**” - Ensure every `data-testname` attribute has a globally unique description of the test.

* “**Selector passed in `verify…()` should match at least one element**” - This error will occur if you use an invalid or non-existent class name in your test. Verify that the spelling of the class in your test matches the spelling of the selector in your JavaScript.

* “**Action get_computed_label/get_computed_role failed**” - This is usually a result of malformed HTML. Ensure that the HTML markup is valid, well-formed, elements are nested appropriately and start/end tags are used (where required). Performing HTML validation is strongly recommended.

* “**Expected (object) null but got…**” - This error can occur if the test contains malformed data attributes. Ensure that all `aria-utils.js` `data-*` attributes are expected values and spelled correctly, namely: `data-testname`, `data-expectedlabel`, `data-expectedrole`.

## FAQs

### Q: How can I contribute? Where can I find open tests or the current test backlog?
A: Accessibility interop work relies on contributions from individuals and browser vendors. Your support is needed and welcome!

From the Accessibility Interop repo:

> If you're interested in contributing or learning more, start by reviewing the [open issues list](https://github.com/web-platform-tests/interop-accessibility/issues), or reviewing an [open pull request](https://github.com/search?q=repo%3Aweb-platform-tests%2Fwpt+is%3Aopen+label%3Awai-aria%2Caccname%2Chtml-aam%2Cgraphics-aria%2Cgraphics-aam%2Cgraphics-aria%2Cdpub-aam%2Cdpub-aria%2Csvg-aam%2Csvg-aria&type=pullrequests).

### Q: What aspects of accessibility interoperability are currently testable with WPT?
A: WPT uses [WebDriver](https://web-platform-tests.org/writing-tests/testdriver.html#accessibility) for querying accessibility information about DOM elements. At present, this is limited to an element’s label or role (see “WebDriver & Accessibility Introspection” section).

### Q: Besides role and label, when will other WebDriver accessibility accessors be available?
A: This is being explored as a priority for 2024 accessibility interop work. Discussion on this can be found in [AOM #203](https://github.com/WICG/aom/issues/203).

### Q: I’m writing a test for which there are no existing related tests. Where do I put it?
A: Please check with Accessibility Interop members (mainly [James Craig (@cookiecrook)](https://github.com/cookiecrook) to ensure it’s appropriately located.

### Q: Do I need to run tests locally since tests pushed to the WPT repo are executed automatically and results subsequently published to the WPT reporting dashboard ([wpt.fyi](https://wpt.fyi/))?
A: Yes, always run tests locally for several reasons: 
* it reduces CI resource usage
* allows you to see diffs between local and CI execution results
* allows instant test execution without pushing commits

### Q: I’m writing a test and getting a CLI error. How can I troubleshoot it?
A: See “Writing WPT Accessibility Tests - Troubleshooting” section.

### Q: I need to test something that isn’t available via [aria-utils.js](https://github.com/web-platform-tests/wpt/blob/5eb6b3d7a654da66d75e849684c0100e346ad500/wai-aria/scripts/aria-utils.js). What should I do?
A: There may be instances where a test requires additional test-specific logic unavailable in `aria-utils.js` (e.g., a function that walks a DOM tree and verifies a property for an element’s ancestors). As done across other WPT work, this extra functionality can be added directly in the file’s `<script>`. If you think the functionality should be made available as a global utility, please raise an issue or reach out to an Accessibility Interop member. 

### Q: Accessibility interop work seems to focus on assistive technology accessibility. What about testing other aspects of web accessibility, e.g., the visual or keyboard experience? 
A: The group is currently investigating keyboard accessibility testing as part of [interop-accessibility #101](https://github.com/web-platform-tests/interop-accessibility/issues/101). If you have additional ideas to expand testing coverage, [please let us know](https://github.com/web-platform-tests/interop-accessibility/issues/new/choose)!

### Q: Besides `assert_true()` and `assert_false()`, what other assert functions does WPT provide?
A: See web-platform-test.org’s [testharness.js page on “Assert” functions](https://web-platform-tests.org/writing-tests/testharness-api.html#assert-functions).
