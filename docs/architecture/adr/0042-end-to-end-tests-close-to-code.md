---
adr: "0042"
status: Accepted
date: 2026-12-08
tags: [clients, mobile, server, tests]
---

# 0042 - End-to-end tests close to code

<AdrTable frontMatter={frontMatter}></AdrTable>

## Notation

This ADR uses [RFC 2119](https://www.rfc-editor.org/info/rfc2119/) keywords (`MUST`, `MUST NOT`,
`SHOULD`, `SHOULD NOT`, `MAY`) deliberately. Anything marked `MUST` or `MUST NOT` is not negotiable
at team level; a team that needs an exception brings the case to the architecture group.

## Context and problem statement

A separate test repository holds a wide variety of end-to-end tests: web vault, browser extension,
desktop, mobile, CLI and API. The code they cover lives in other repositories.

Engineers outside QA do not run these tests while writing a change, because there is a barrier to
setting them up, and because they are yet another pull request to manage. An engineer, or an agent
working on a change, should write end-to-end tests confirming the behavior works as expected. Tests
are part of the change.

Keeping the tests in a separate repository has the following costs:

- A change and its end-to-end test live in different repositories, so a change in behavior takes two
  pull requests and leaves the tests broken in between.
- The pull request in the test repository needs its own review from that repository's code owners,
  which is hard to get without following up on it.
- Running the tests takes a second checkout, with its own toolchain and an internal setup guide.
- No suite runs automatically on the pull request that changes the code. Scheduled runs find a
  regression after the change merges.

This ADR covers where end-to-end tests live.

## Considered options

- **Keep end-to-end tests in the test repository:** the status quo.
- **Move end-to-end tests into the repository of the code they cover:** each test lives in the same
  repository as the code it covers.

### Keep end-to-end tests in the test repository

**Pros**

- Already in use at Bitwarden.
- One mature repository covers the clients, mobile and the API.

**Cons**

- Every cost listed in the context.

### Move end-to-end tests into the repository of the code they cover

**Pros**

- A change and its end-to-end test land in one pull request, and the tests can run on it.
- The tests are present locally for everyone who has the code checked out.

**Cons**

- The existing tests have to move.
- A suite that moves as it is brings its language and toolchain into the code's repository.

## Decision outcome

Chosen option: **Move end-to-end tests into the repository of the code they cover**, because we want
the tests to live with the code they cover, so a change and its test are one atomic pull request.

The rules:

1. End-to-end tests `MUST` live in the repository of the code they cover. The engineering teams that
   own the functionality determine which repository that is.
1. A test `MUST NOT` be retired from the test repository until a relevant test in the code
   repository covers the same behavior.
1. Code that end-to-end tests in more than one repository depend on `MUST NOT` be duplicated across
   those repositories. It `MUST` live in one shared repository that each of them consumes.
1. Secrets that tests use `MUST` be stored in Bitwarden Secrets Manager and read at run time. They
   `MUST NOT` be committed to any repository.

### Autofill interaction tests

Rule 1 does not apply to autofill interaction tests. They test the extension's injected Bitwarden
experiences against web experiences that Bitwarden does not own, so their test surface is the web
and its patterns rather than a Bitwarden repository. They stay in
[`bitwarden/browser-interactions-testing`](https://github.com/bitwarden/browser-interactions-testing),
which runs against the [`bitwarden/test-the-web`](https://github.com/bitwarden/test-the-web) pattern
library.

### Positive consequences

- A change and its end-to-end test are written, reviewed and merged in one pull request, which keeps
  the two from drifting apart.
- The barrier to write end-to-end tests becomes lower, because the tests are in the checkout an
  engineer already has.
- The tests can run on the pull request that changes the code, before merge.

### Negative consequences

- End-to-end tests are split between the test repository and the code repositories until the
  existing tests have moved.
- No single repository covers the clients, mobile and the API.
- A test that moves into a public repository becomes public. Test data is fake, and secrets stay in
  Secrets Manager under rule 4.

### Plan

The engineering teams and the architecture group will work together to move the existing tests. The
tests in the test repository keep running as they do today until their replacements are in place.
