---
adr: "0049"
status: Proposed
date: 2026-12-30
tags: [clients, server, browser, autofill]
---

# 0049 - Weighted scoring for autofill field qualification

<AdrTable frontMatter={frontMatter}></AdrTable>

## Context and problem statement

The browser extension works out what a form field is for in two separate places. The
[`InlineMenuFieldQualificationService`](https://github.com/bitwarden/clients/blob/main/apps/browser/src/autofill/services/inline-menu-field-qualification.service.ts)
decides whether the [inline menu](../deep-dives/autofill/autofill-menu.md) appears on a field, and
the
[`AutofillService`](https://github.com/bitwarden/clients/blob/main/apps/browser/src/autofill/services/autofill.service.ts)
decides which field receives which value when it
[generates a fill script](../deep-dives/autofill/generating-fill-scripts.md).

```mermaid
flowchart TB
    details[Collected page details]

    subgraph menu [Inline menu, in the content script]
        menuRules["Is the field part of a:<br/>1. Login form?<br/>2. Card form?<br/>3. Account creation form?<br/>4. Identity form?"]
        firstMatch[The first match wins]
        menuRules --> firstMatch
    end

    subgraph fill [Autofill, in the background]
        fillRules["Depending on the chosen item:<br/>Login: passwords, then a username before each<br/>Card: each attribute against card keywords<br/>Identity: all attributes against identity keywords"]
        fieldPerValue[Matching fields receive the values]
        fillRules --> fieldPerValue
    end

    details --> menuRules
    details --> fillRules
    firstMatch --> offer[Offer that item type, or no menu]
    fieldPerValue --> script[Fill script]
```

> _Perspective: For engineers working on autofill, showing how a field is qualified today. Component
> level. Omits Fill Assist rules, custom fields and SSH keys, which are handled separately._

Both paths match keywords, but they read different attributes, match words differently and scope
forms differently. As a result, they can disagree. For example, the inline menu only treats a field
as part of a card form when it finds exactly one card number and one security code, unless the
field's `autocomplete` value names a card. The fill script has no such condition, and fills the
first field that matches each card keyword.

We believe that these disagreements are behind many of the reports of the inline menu showing up
where it shouldn't, or of the wrong field being filled. They are also why a fix often has to touch
both paths, and each fix adds another exception to an ordered list of rules. When measured against a
random sample of 120 ordinary websites, the inline menu gives the right answer on 68.1% of fields
(95% range: 63.8% to 73.4%). This score is the average of four website popularity bands, each
counted equally.

## Considered options

- **Keep the current heuristics:** continue to fix both paths as reports come in.
- **Share one set of keyword rules:** both paths would agree, but a rule still either matches or
  doesn't. Conflicting evidence would continue to be settled by the order of the rules.
- **Share one classifier that weighs evidence:** each signal adds to a score, and both paths act on
  the resulting probabilities.
- **Train a tree-based or neural model:** this needs more labelled forms than we have, and its
  weights cannot be reviewed or corrected by hand.

## Decision outcome

Chosen option: **Share one classifier that weighs evidence**, because it gives both paths the same
answer, and because it can settle conflicting evidence without another exception.

```mermaid
flowchart TB
    details[Collected page details]

    subgraph classifier [Shared classifier]
        fieldSignals[Field signals: autocomplete, label, name, type]
        formSignals[Form signals: password count, headings, other fields]
        weights[(Weights)]
        role[Probability of each field role, or none]
        category[Probability of each form category]
        fillType[Probability of each item type, or none]
        fieldSignals --> role
        formSignals --> category
        weights --> role & category
        role & category --> fillType
    end

    details --> fieldSignals & formSignals
    fillType --> menu[Inline menu policy]
    role & fillType --> fill[Autofill policy]
    menu --> offer[Offer the most probable item type, or no menu]
    fill --> script[Fill script]
```

> _Perspective: For engineers working on autofill, showing how one classification would serve both
> the inline menu and autofill. Component level. Omits the same separately handled cases as the
> diagram above._

The classifier follows these rules:

- **No signal decides alone.** Websites declare wrong values, so a strong signal such as
  `autocomplete` can be outvoted by a field's label and name together.
- **"None" is an answer.** Every other role has to beat it, which keeps us from offering an item on
  a field only because it resembles something we know.
- **Each consumer applies its own policy.** The inline menu offers the most probable item type.
  Autofill writes a value only to a field whose most probable role fits it. A fill that the user did
  not ask for, such as autofill on page load, also requires a probability of at least 0.7 for the
  item type.
- **Protections are not weighted.** Checks for hidden fields and untrusted iframes continue to apply
  whatever the score is. Fill Assist rules, custom fields and SSH keys do not use the classifier.
- **Weights are constants in the `clients` repository.** A generated table is replaced as a whole,
  and a separate table holds manual overrides along with the reason for each.

The weights are to be fitted to a collection of labelled, real-world forms. This collection and the
tools that score against it are kept in a separate, private project, because they contain captures
of other companies' pages. The `clients` repository does not depend on that project and only
receives the resulting weights.

### Proof of concept results

The proof of concept implements the classifier for both paths in
[`clients`](https://github.com/bitwarden/clients/tree/poc/cg/field-qualification), and registers its
feature flags in [`server`](https://github.com/bitwarden/server/tree/poc/cg/field-scoring-flags). We
scored it and the current heuristics on the same labelled pages. On a random sample of ordinary
websites, the share of fields where the inline menu gives the right answer rose from 67.8% to 94.3%,
an improvement of 39%.

The 67.8% differs from the 68.1% in the problem statement because it is a plain count of the fields
on 77 of those 120 websites, the ones we used during development.

The improvement is the relative change of the percentage:

| Measure                                          | Current            | Proof of concept   | Improvement |
| ------------------------------------------------ | ------------------ | ------------------ | ----------- |
| Right inline menu answers, ordinary websites     | 67.8% (225 of 332) | 94.3% (313 of 332) | **+39.1%**  |
| Right inline menu answers, picked pages          | 69.5% (332 of 478) | 98.7% (472 of 478) | **+42.2%**  |
| Right inline menu answers, user-reported pages   | 68.8% (374 of 544) | 96.5% (525 of 544) | **+40.4%**  |
| Right inline menu answers, known difficult pages | 81.1% (73 of 90)   | 95.6% (86 of 90)   | **+17.8%**  |
| Right inline menu answers, synthetic test pages  | 85.9% (159 of 185) | 97.3% (180 of 185) | **+13.2%**  |
| Right values filled, ordinary websites           | 90.3% (186 of 206) | 96.1% (197 of 205) | **+6.4%**   |
| Right values filled, picked pages                | 90.4% (311 of 344) | 96.5% (329 of 341) | **+6.7%**   |
| Right values filled, user-reported pages         | 89.9% (328 of 365) | 94.2% (343 of 364) | **+4.9%**   |
| Login fields filled without a user action        | 62.0% (155 of 250) | 67.6% (169 of 250) | **+9.0%**   |

A right answer includes offering nothing on a field that should get nothing. A read-only or disabled
field counts as offered nothing, because the extension shows no menu there.

Card, address, identity and account recovery forms are rare in a random sample. The picked pages are
ones we looked for because they have such a form, or a sign-in or sign-up form that opens with a
click. They show how well these forms are handled, not how common they are.

<details>
<summary>Results by item type, and mistakes</summary>

This table only covers fields that should get an offer:

| Right inline menu offers              | Current            | Proof of concept   | Improvement |
| ------------------------------------- | ------------------ | ------------------ | ----------- |
| Login, ordinary websites              | 87.3% (62 of 71)   | 93.0% (66 of 71)   | **+6.5%**   |
| Login, picked pages                   | 81.5% (22 of 27)   | 92.6% (25 of 27)   | **+13.6%**  |
| Login, user-reported pages            | 87.1% (135 of 155) | 92.9% (144 of 155) | **+6.7%**   |
| Account creation, ordinary websites   | 37.5% (9 of 24)    | 95.8% (23 of 24)   | **+155.6%** |
| Account creation, picked pages        | 66.7% (2 of 3)     | 100.0% (3 of 3)    | **+50.0%**  |
| Account creation, user-reported pages | 42.4% (14 of 33)   | 100.0% (33 of 33)  | **+135.7%** |
| Card, ordinary websites               | 100.0% (3 of 3)    | 100.0% (3 of 3)    | **0.0%**    |
| Card, picked pages                    | 79.0% (64 of 81)   | 100.0% (81 of 81)  | **+26.6%**  |
| Card, user-reported pages             | 67.9% (19 of 28)   | 100.0% (28 of 28)  | **+47.4%**  |
| Identity, ordinary websites           | 33.1% (39 of 118)  | 89.8% (106 of 118) | **+171.8%** |
| Identity, picked pages                | 49.8% (120 of 241) | 99.6% (240 of 241) | **+100.0%** |
| Identity, user-reported pages         | 26.4% (43 of 163)  | 95.7% (156 of 163) | **+262.8%** |

This table counts the fields that each mistake affects, so a decrease is an improvement:

| Mistakes                                                | Current | Proof of concept | Change      |
| ------------------------------------------------------- | ------- | ---------------- | ----------- |
| No offer where one belongs, ordinary websites           | 62      | 16               | **-74.2%**  |
| No offer where one belongs, picked pages                | 105     | 1                | **-99.0%**  |
| No offer where one belongs, user-reported pages         | 125     | 15               | **-88.0%**  |
| Wrong item type offered, ordinary websites              | 41      | 2                | **-95.1%**  |
| Wrong item type offered, picked pages                   | 39      | 2                | **-94.9%**  |
| Wrong item type offered, user-reported pages            | 43      | 3                | **-93.0%**  |
| Offer where nothing belongs, ordinary websites          | 4       | 1                | **-75.0%**  |
| Offer where nothing belongs, picked pages               | 2       | 3                | **+50.0%**  |
| Offer where nothing belongs, user-reported pages        | 2       | 1                | **-50.0%**  |
| Offer where nothing belongs, synthetic test pages       | 1       | 0                | **-100.0%** |
| Value filled where nothing belongs, ordinary websites   | 4       | 0                | **-100.0%** |
| Value filled where nothing belongs, picked pages        | 3       | 1                | **-66.7%**  |
| Value filled where nothing belongs, user-reported pages | 6       | 2                | **-66.7%**  |

</details>

On these pages, the proof of concept meets the limits we set for enabling the classifier in both
paths. Ordinary websites and picked pages share one limit for offers where nothing belongs: 7
fields, or the 6 that the current heuristics now reach on the larger set of pages. The proof of
concept makes 4 such offers there and 1 on user-reported pages. Three of the five are on names of
things, such as an airline. The others are on a policy start date and a company search.

These results likely overstate the improvement. We adjusted the rules after reviewing mistakes on
these pages, and most of the latest rules rest on one to three forms each. The last independent
check is of an earlier version, on 109 pages that were labelled after the rules of that time, 61
picked and 48 user-reported. On those, right inline menu answers rose from 70.7% (365 of 516) to
95.2% (491 of 516), but offers where nothing belongs also rose, from 2 to 9. Mistakes on such pages
have since led to new rules, so a new check needs websites that no rule has seen. We have also held
back a set of websites for a final score.

We corrected the labels of seven fields as well, which changes both columns. For the first six, we
compared the results of that earlier version. With the previous labels, offers where nothing belongs
went from 5 to 3 on ordinary websites, from 3 to 8 on picked pages, from 3 to 4 on user-reported
pages and from 1 to 0 on synthetic pages.

### Positive consequences

- The inline menu and autofill share one understanding of a field, so a fix in the classifier
  applies to both.
- The effect of a change can be measured across many websites before it is released.
- Each answer can be traced back to the signals and weights behind it.
- Classification runs locally, reads no field values and adds no third-party dependencies.

### Negative consequences

- A change to a weight affects every website, so a fix for one can cause a regression on another.
- Keyword lists do not go away. The classifier still needs them to recognize what a label or name
  refers to, and only the importance of a match comes from the weights.
- Scoring requires access to the private project, so CI in `clients` cannot detect a drop in
  accuracy. Contributors from the community have to rely on unit tests.
- The sample of ordinary websites is in English only, so a regression in other languages could go
  unnoticed.
- Two implementations have to be maintained until the current heuristics are removed. If only one
  path is switched over, the two can still disagree.

### Plan

1. Score the proof of concept on about 20 newly labelled websites that no rule has seen. If it makes
   more offers where nothing belongs than the current heuristics do, it is not ready to be enabled.
2. Merge the classifier into `clients` behind two feature flags that are off by default,
   `inline-menu-field-scoring` and `autofill-field-scoring`. Register both flags in `server`.
3. Fit the weights to the labelled forms. The proof of concept uses starting values set by hand.
4. Score the result once on the websites that were held back.
5. Enable each flag gradually, once its path meets the limits set for it. A flag that misses them
   stays off.
6. Remove the flags and the current heuristics, and update the
   [autofill deep dives](../deep-dives/autofill/index.md). Self-hosted servers receive the new
   behavior with this step.
