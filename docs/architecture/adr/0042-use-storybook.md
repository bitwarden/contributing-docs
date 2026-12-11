---
adr: "0042"
status: Proposed
date: 2026-11-20
tags: [clients, angular]
---

# 0042 - Use Storybook for UI development

<AdrTable frontMatter={frontMatter}></AdrTable>

## Context and problem statement

To review a UI change you have to see it. Right now that means checking out the branch, running the
app, signing in and clicking through to the right screen. That takes time for engineers and is out
of reach for designers, product managers and anyone else without a development environment. Coding
agents have the same problem: they write UI but have no way to look at what they wrote.

Storybook solves this. A story renders a piece of UI in a chosen state at a URL anyone can open, and
[Chromatic](../../contributing/pull-requests/chromatic.md) snapshots every story on every pull
request. That also fills a gap in our testing: unit tests assert what the code does and end-to-end
tests assert that a flow reaches the right outcome, but nothing else checks how the interface looks.

We already have Storybook and Chromatic set up in the `clients` repository, but most of our UI has
no stories. We should make stories the norm rather than the exception.

## Decision

Every visible change is visible in a story. If a pull request changes what something looks like,
there is a story where a reviewer can open that state directly, without clicking through other UI to
reach it. The pull request adds or updates whichever story makes that true. Storybook is where we
review and document our interface.

In practice that means a story file next to the component, with one story for each state it can be
in. The test is what a reviewer can see, not which files have a story:

- A sub-part of a compound component is already visible in its parent's stories.
- A routing shell, or a component with no visible UI of its own, has nothing to show.
- A page gets a story when its own layout or composition changes. A change to one of its children
  belongs in that child's story.
- A state that only appears deep in a flow still needs a story, because reaching it by hand is the
  cost we are removing.

### Positive consequences

- Reviewers and designers can look at any part of the interface without running an app.
- An agent can open the story it wrote and verify the result before handing it off.
- Chromatic catches visual regressions everywhere, not just where someone happened to check.

### Negative consequences

- Every UI change now includes a story change.
- Components that inject services need those services mocked to render in Storybook, and the mocks
  need to be kept up to date.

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
