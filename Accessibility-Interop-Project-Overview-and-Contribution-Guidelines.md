# Accessibility Interop Overview and Contribution Guidelines

## Web Platform Tests (WPT) Overview

The Web Platform Tests (WPT) project  is a “cross-browser test suite for the Web-platform stack”. Its main goals are described on the [Web Platform Tests](https://web-platform-tests.org/) website:

“Writing tests in a way that allows them to be run in all browsers gives browser projects confidence that they are shipping software which is compatible with other implementations, and that later implementations will be compatible with their implementations. This in turn gives Web authors/developers confidence that they can actually rely on the Web platform to deliver on the promise of working across browsers and devices without needing extra layers of abstraction to paper over the gaps left by specification editors and implementors.”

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

Related groups:
* [Accessible Rich Internet Applications (ARIA) Working Group](https://www.w3.org/WAI/ARIA/)

## Accessibility Testing Overview

### Why Are We Doing This?

Prior to WPT, browser vendors primarily wrote engine-specific, internal tests to check accessibility. This sometimes resulted in inconsistent behavior between browsers, whether due to testing of different edge cases or differing interpretations of the specifications. In addition, for web developers that may be frustrated by code that should “just work”, writing engine-specific tests is an opaque, non-trivial task. For example, if an ARIA attribute is supported in all but one browser, what can a developer do to get this fixed at the browser level?

Using the WPT framework, the Interop Accessibility project enables developers to write a single automated test that runs in all major browser engines; once submitted to WPT, browser bugs can then be raised, systematically tracked and ultimately resolved in a transparent manner.

By empowering web developers to make the web more interoperable, we achieve numerous accessibility benefits:
* Helping to build a web that accessible by default
* Surfacing browser implementation gaps and unexpected accessibility behaviors per specifications
* Preventing regression of accessibility bugs
* Freeing up time spent on debugging/addressing accessibility during development

### Web Automation Stack

At a high level, platform accessibility APIs expose browser-generated accessibility information about user interfaces (UI). This metadata (e.g., role, name, state) is then relayed to users of assistive technologies to understand the purpose and structure of UI: 



