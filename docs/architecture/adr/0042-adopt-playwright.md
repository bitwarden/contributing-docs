---
adr: "0042"
status: Proposed
date: 2026-11-24
tags: [clients, tests]
---

# 0042 - Adopt Playwright for clients end-to-end testing

<AdrTable frontMatter={frontMatter}></AdrTable>

## Notation

This ADR uses [RFC 2119](https://www.rfc-editor.org/info/rfc2119/) keywords (`MUST`, `MUST NOT`,
`SHOULD`, `SHOULD NOT`, `MAY`) deliberately. Anything marked `MUST` or `MUST NOT` is not negotiable
at team level; a team that needs an exception brings the case to the architecture group.

## Context and problem statement

End-to-end tests for the web vault, the browser extension and desktop live in a separate test
repository. It is C# on .NET 10 with NUnit, Selenium WebDriver and Appium. Selenium WebDriver drives
the web vault, the extension and desktop, where ChromeDriver attaches to the Electron app's
debugging port. Appium drives the native iOS and Android apps. The part that overlaps with this ADR
is over 1,400 test methods. The repository also holds mobile, CLI and API test methods, which this
ADR does not impact.

The Selenium WebDriver end-to-end tests are not part of a client developer's workflow. No engineer
outside QA runs them while writing a change, because there is a barrier to setting them up, and
because they are yet another pull request to manage. The bar this ADR sets is one command from a
`bitwarden/clients` checkout, with the tests present locally for everyone. A developer, or an agent
working on a change, should write end-to-end tests confirming the behavior works as expected. Tests
are part of the change, not an afterthought.

Keeping the tests in a separate repository has the following costs:

- A client change and its end-to-end test live in different repositories and different languages, so
  a change in behavior takes two pull requests and leaves the tests broken in between.
- Running a suite takes a second checkout, a second toolchain, a Secrets Manager access token and a
  target, either a named environment or a base URL, with an internal setup guide.
- No test in the test repository runs automatically on a `bitwarden/clients` pull request. The web,
  extension and desktop suites run on a weekday schedule. The pull-request workflows in the test
  repository build, lint and review the test code itself.
- The nightly extension and desktop runs test the build from `main`, so they find a regression after
  it merges. Web tests run against a deployed environment.

The Selenium WebDriver stack carries its own costs, independent of where the tests live:

- Selenium WebDriver is a browser automation library, not a test framework, so it has to be combined
  with one, as the test repository does with NUnit. It comes with "no batteries included": waiting
  and capturing a failure are code the authors write and maintain, in exchange for more flexibility
  and control.
- Nightly failures have their own tooling. A triage tool derives a failure-rate threshold for each
  suite from 30 days of nightly runs, and opens a manual review run for the failing cases when a run
  stays under it.

A proof of concept (POC) in `bitwarden/clients` tried Playwright instead. The POC has around 40
tests in web, browser extension and desktop suites, and a shared suite where one test drives two
clients at once. It was written to cover shared unlock, biometrics and passkeys. The POC shows:

- 9 of the 21 commits changed client code in the same commit as the tests.
- All four suites run nightly, when the `ci:km-e2e-tests` label is added to a pull request, and on
  pull requests from `bitwarden/clients` branches that change files under `e2e/`.
- The extension, shared and desktop suites build the client from the pull request's checkout. All
  suites log in to the deployed development vault, and the web suite tests the deployed web vault
  rather than the pull request's build.
- A failing test keeps a trace, a screenshot and a video
  ([`playwright.base.ts`](https://github.com/bitwarden/clients/blob/main/e2e/playwright.base.ts)).
  CI uploads them and posts one comment on the pull request with each suite's result.
- 13 tests create their own users, organizations and items through the Seeder API and delete them
  when the test ends, using the scenes, plays and cleanup that
  [ADR-0040](./0040-seed-test-data-as-the-client.md) requires the Seeder API to keep. CI configures
  no Seeder API account, so these tests skip there. The nightly extension run and most nightly web
  runs in the test repository seed through the same API.
- One desktop test file drives the SSH agent with OpenSSH's own `ssh`, `ssh-keygen` and `ssh-add`
  against a local `sshd`.

Playwright predates the POC at Bitwarden:
[`bitwarden/browser-interactions-testing`](https://github.com/bitwarden/browser-interactions-testing)
runs the extension's autofill tests on it.

End-to-end tests now have three homes and no rule for where a new one goes. This ADR supplies that
rule.

## Considered options

- **Keep Selenium WebDriver in the test repository:** the status quo.
- **Move the Selenium WebDriver suites into `bitwarden/clients`:** keep C# and Selenium WebDriver,
  move the web, extension and desktop projects next to the clients.
- **Adopt WebdriverIO in `bitwarden/clients`:** write new client tests in TypeScript on WebdriverIO,
  as a port of the POC does.
- **Adopt Playwright in `bitwarden/clients`:** write new client tests in TypeScript on Playwright,
  as the POC does.

### Keep Selenium WebDriver in the test repository

**Pros**

- Already in-use at Bitwarden.
- Mature repository that covers the web vault, the extension, desktop, CLI and API.
- Can run the extension in Firefox and Edge as well as Chrome. The nightly run uses Chrome.
- Its nightly extension run and most of its nightly web runs already seed through the Seeder API and
  delete their plays when the run ends.

**Cons**

- Every cost listed in the context: a second repository and language, no run on a client pull
  request, regressions found after merge, and a "no batteries included" stack.
- No one outside QA runs the tests while writing a change.

### Move the Selenium WebDriver suites into `bitwarden/clients`

**Pros**

- A client change and its end-to-end test land in one pull request, and the suites can run on it.
- Keeps the 1,400 existing test methods and their page objects, with no rewrite.
- Language is no obstacle: the C# projects can sit in `bitwarden/clients` as they are.

**Cons**

- A C# and .NET toolchain in a TypeScript repository. The one command from a clients checkout now
  installs .NET, and every client engineer writes tests in a language they do not otherwise use.
- Keeps the "no batteries included" Selenium WebDriver stack described in the context.

### Adopt WebdriverIO in `bitwarden/clients`

A port of the POC to WebdriverIO
([bitwarden/clients#25234](https://github.com/bitwarden/clients/pull/25234)) runs the same 36 tests
in the same four suites, under the same CI triggers, including shared unlock, biometrics, passkeys
and the SSH agent.

**Pros**

- Same repository and language as the clients, and the suites can run on the pull request.
- "WebdriverIO will automatically wait for the element to be visible and interactable, no manual
  waits are needed when using the commands" ([Auto-waiting](https://webdriver.io/docs/autowait)).
- A failing test can keep a trace, a screenshot and a video. The trace holds a screenshot of each
  command and a screencast of the session
  ([DevTools service](https://webdriver.io/docs/wdio-devtools-service)), and the
  [Video Reporter](https://webdriver.io/docs/video-reporter) also records a video.
- One test can drive several clients ([Multiremote](https://webdriver.io/docs/multiremote)). The
  port's shared suite drives the extension and desktop in one test.
- Complex test behaviors are easy to set up: biometrics, shared unlock and passkeys all have working
  tests in the port.
- Tests extensions in Chrome, Edge and Firefox
  ([Web Extension Testing](https://webdriver.io/docs/extension-testing/web-extensions)). The port
  runs the extension suite in Chrome and Firefox. Safari waits on WebKit: "Safari also has no
  WebDriver BiDi session, so installExtension does not cover Safari"
  ([Web Extension Testing](https://webdriver.io/docs/extension-testing/web-extensions)).
- Drives "the real Chrome, Firefox, Edge and Safari" and Electron
  ([WebdriverIO v10 release](https://webdriver.io/blog/2026/10/05/webdriverio-v10-release)). These
  are the branded browsers users run, not patched builds.
- Electron support through `@wdio/electron-service`, which its documentation does not mark
  experimental ([Electron](https://webdriver.io/docs/desktop-testing/electron)).

**Cons**

- Safari web extensions stay untested until WebKit supports WebDriver BiDi, and Playwright has no
  Safari path either, so that gap stays open under every option.
- Version management takes more work. WebdriverIO ships as many packages: the core library, the test
  runner, a framework adapter, reporters, services and a separate assertion library. Each is
  versioned on its own, and they have to be kept at versions that work together. In the port,
  `@wdio/electron-service` requires exact versions of WebdriverIO itself, so every other WebdriverIO
  package has to be pinned to match it and can only be upgraded when it releases.
- The port does not include trace reports. The DevTools service is one more package to keep at a
  matching version, and trace reports are limited for Electron: the service collects console and
  network data from WebDriver BiDi events, and `@wdio/electron-service` turns BiDi off, with no
  option to turn it on ([Electron](https://webdriver.io/docs/desktop-testing/electron)).

### Adopt Playwright in `bitwarden/clients`

**Pros**

- Same repository and language as the clients, and the suites can run on the pull request.
- Already in-use at Bitwarden.
- "It auto-waits for all the relevant checks to pass and only then performs the requested action"
  ([Auto-waiting](https://playwright.dev/docs/actionability)).
- A failing test keeps a trace, a screenshot and a video.
- One test can drive several clients.
- Complex test behaviors are easy to set up: biometrics, shared unlock and passkeys all have working
  tests in the POC.
- In a survey of tech leads, nearly all developers surveyed preferred Playwright.
- Runs the web vault on Chromium, Firefox and WebKit
  ([Browsers](https://playwright.dev/docs/browsers)).
- Ships its runner, assertions, reporters and tracing in one package, `@playwright/test`, so an
  upgrade is one version change.

**Cons**

- Electron support is still marked experimental
  ([Electron](https://playwright.dev/docs/api/class-electron)).
- "Playwright doesn't work with the branded version of Safari since it relies on patches"
  ([Browsers](https://playwright.dev/docs/browsers)). Its Firefox and WebKit are patched builds, not
  builds published by the vendors.
- Extension tests run in Chromium only
  ([Chrome extensions](https://playwright.dev/docs/chrome-extensions)), so Firefox and Safari
  extension coverage needs another framework.
- The POC configures Chromium only, for the web vault as well as the extension.

## Decision outcome

Chosen option: **Adopt Playwright in `bitwarden/clients`**, because we want the test suite to live
with the code it covers so a change and its test are one atomic pull request, and because Playwright
is perceived as the easiest option for writing tests. The POC runs its web vault, browser extension
and desktop suites nightly against the development environment.

The rules:

1. New end-to-end tests for the web vault, the Chromium browser extension and desktop `MUST` be
   written in Playwright under `e2e/` in `bitwarden/clients`.
1. Running a suite `MUST` be one command from a `bitwarden/clients` checkout, with no second
   repository, toolchain or internal setup guide.
1. An overlapping Selenium WebDriver test `MUST NOT` be retired until a Playwright test covers the
   same behavior. `bitwarden/browser-interactions-testing` keeps its autofill tests.
1. Tests `SHOULD` locate elements by role, label or visible text. A test `SHOULD NOT` add a new
   `data-testid` attribute to product code.
1. A test that changes account state `MUST` create its own data and `MUST NOT` rely on a shared
   account. Shared accounts force suites to run one at a time.
1. A test `MUST` obtain its account from a shared account-creation fixture. The fixture seeds
   through the Seeder API ([ADR-0040](./0040-seed-test-data-as-the-client.md)) where it is available
   and registers through the UI elsewhere, so the suite can run against any server, including one
   with no Seeder API.
1. Playwright end-to-end runs `MUST` use test accounts only and `MUST NOT` target Production.
   Traces, videos and reports CI uploads `MUST NOT` contain credentials for a shared test account. A
   [trace](https://playwright.dev/docs/trace-viewer) records the page's network requests and a DOM
   snapshot of each action, so it can carry a test account's credentials.

### Positive consequences

- A client change and its end-to-end test are written, reviewed and merged in one pull request. This
  prevents any drift between the two, and makes changes easier and safer.
- The barrier to write end-to-end tests becomes lower.
- Extension and desktop changes can be tested from the pull request's build, before merge.
- A failing test keeps a trace, a screenshot and a video.
- Shared unlock, biometrics and passkeys have working tests in the POC.

### Negative consequences

- There are two end-to-end stacks until we transition the Selenium WebDriver tests to Playwright.
  Agents can machine-translate the existing tests, so the transition is not a hand rewrite of all
  1,400 test methods.

### Plan

- Tech leads and the architecture group publish a test organization plan that settles:
  - Where a team's tests live and who owns them.
  - Where Firefox, Edge and Safari extension coverage lives.
  - Naming, tags, and shared fixtures and page objects.
  - What runs on a pull request and what runs nightly, and who is told when it fails.
  - The order in which the overlapping Selenium WebDriver tests retire.
- Build the account-creation fixture, with the backing chosen by configuration so a suite runs
  unchanged against USDEV or a local stack.
- Give CI a Seeder API it can reach, so the seeded tests run there.
- Move the shared-account tests onto the fixture, so suites no longer run one at a time.
- Make the web suite test the pull request's own build.
- Decide how fork pull requests get a run.
- Add an end-to-end testing page under `docs/contributing/testing/`.
