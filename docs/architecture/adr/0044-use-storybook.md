---
adr: "0044"
status: Proposed
date: 2026-11-20
tags: [clients, angular, tests]
---

# 0044 - Use Storybook for UI development

<AdrTable frontMatter={frontMatter}></AdrTable>

## Notation

This ADR uses [RFC 2119](https://www.rfc-editor.org/info/rfc2119/) keywords (`MUST`, `MUST NOT`,
`SHOULD`, `SHOULD NOT`, `MAY`) deliberately. Anything marked `MUST` or `MUST NOT` is not negotiable
at team level; a team that needs an exception brings the case to the architecture group.

## Context and problem statement

To review a UI change you have to see it. Right now that means checking out the branch, running the
app, signing in and clicking through to the right screen. That takes time for engineers and is out
of reach for designers, product managers and anyone else without a development environment. Coding
agents have the same problem: they write UI but have no way to look at what they wrote.

Storybook solves this. A story renders a piece of UI in a chosen state at a URL anyone can open, and
[Chromatic](../../contributing/pull-requests/chromatic.md) snapshots every story on every pull
request. That also fills a gap in our testing: unit tests assert what the code does and end-to-end
tests ([ADR-0043](./0043-adopt-playwright.md)) assert that a flow reaches the right outcome, but
nothing else checks how the interface looks.

We already have Storybook and Chromatic set up in the `clients` repository, but most of our UI has
no stories. At time of writing the repository has 1,001 component files and 262 story files, 88 of
them in the component library. We should make stories the norm rather than the exception.

## Decision

Storybook is where we review and document our interface.

The rule:

1. A pull request that changes what a component looks like `MUST` add or update a story that shows
   that state directly, without clicking through other UI to reach it.

### Positive consequences

- Reviewers and designers can look at any part of the interface without running an app.
- An agent can open the story it wrote and verify the result before handing it off.
- Chromatic catches visual regressions everywhere, not just where someone happened to check.

### Negative consequences

- Every UI change now includes a story change.
- Components that inject services need those services mocked to render in Storybook, and the mocks
  need to be kept up to date.
- Chromatic bills per snapshot, so more stories means a higher bill on every pull request.

### Plan

- Add a rule and a skill to the `clients` repository so coding agents write stories by default and
  know how to write them well
  ([bitwarden/clients#24926](https://github.com/bitwarden/clients/pull/24926)).
- Expect stories in pull request review for any UI that is added or changed.
- Add stories to existing components when they are substantially changed.

## Further reading

- [Thin components](../../contributing/code-style/web/angular.md#thin-components) - a thin component
  is easy to put in a story
- [components.bitwarden.com](https://components.bitwarden.com)
- [Storybook docs](https://storybook.js.org/docs)
