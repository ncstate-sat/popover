# Plans

Working plan for open issues and pull requests on `@ncstate/sat-popover`. Last updated 2026-12-17.

Issues carry a type label (`bug`, `feature`, `chore`, `dependencies`) and, where one fits, an area label (`animations`, `positioning`, `anchoring`). The phases below follow those area labels.

## Execution order

1. [Housekeeping](#1-housekeeping) — small, no code risk
2. [Remove `@angular/animations` → 17.0.0](#2-remove-angularanimations--1700) — PR #363
3. [Angular 22 support](#3-angular-22-support) — after #363
4. [Positioning](#4-positioning)
5. [Anchoring and instantiation](#5-anchoring-and-instantiation)
6. [Small features](#6-small-features)

Phases 4–6 are independent of each other and can be picked up in any order once phase 3 lands.

---

## 1. Housekeeping

- [ ] Close the seven Dependabot PRs. Master's lockfile already has the same version or newer for every package they bump:
      #348 (`@angular/core` 20.3.17), #347 (`minimatch`), #346 (`tar` + `@angular/cli` 20.x), #345 (`qs` + `body-parser`), #343 (`lodash`, no longer in the tree), #339 (`@angular/compiler` 20.3.16), #333 (`js-yaml`).
- [ ] Fix stale parts of `CONTRIBUTING.md`:
  - changeset examples use `'@ncstate/popover'`; the package is `'@ncstate/sat-popover'`
  - the "Deprecated" and "Troubleshooting" tables still mention `release-drafter.yml`, which was removed
  - "How to Add a Changeset" option 3 is unformatted
- [ ] Note the expiry date of the `NPM_TOKEN` secret (a granular token) and renew it before then, or the Release workflow fails at the publish step.

## 2. Remove `@angular/animations` → 17.0.0

PR #363 (thalfeld). It replaces the animations DSL with CSS driven by `animate.enter` / `animate.leave`, adds the `SAT_POPOVER_ANIMATIONS` token, honours `prefers-reduced-motion`, and gives `DEFAULT_TRANSITION` a default. Major changeset.

Status: changes requested again (2026-12-17), waiting on the author. The first review (2026-11-14) was addressed in `04bc0ea` (2026-11-17). The re-review of that commit found a regression in the demo: `afterClose` does not fire if `horizontalAlign` changed while the popover was open. Tests, lint and the library build pass locally, but the animated path cannot run in jsdom, so the suite does not catch it.

Done by the author (2026-11-17, re-reviewed 2026-12-17):

- [x] Rebased on master, including over #353 and #365 (dropped the `_state` line from #365; its regression test still passes).
- [x] `popover-zone.spec.ts` uses `SAT_POPOVER_ANIMATIONS` instead of `provideNoopAnimations`.
- [x] Kept the zone/zoneless note in the README setup block; added a line about reduced motion.
- [x] Removed the bare `catch` in `_scheduleCompletion` and added a test for it.
- [x] Left the `ngZone.run(() => {})` nudge as is, which is fine.

Remaining before merge:

- [ ] Blocking: complete the close when the overlay has already been disposed. Changing `horizontalAlign` while open disposes the overlay as it detaches, so no animation event fires and `afterClose` is late or lost. `verticalAlign`, `forceAlignment`, `lockAlignment` and `scrollStrategy` share the code path but were not tested separately. The review includes a fix that worked in the demo.
- [ ] Ignore `animationend` events that bubble up from projected content in `_onLeave`; they end the exit animation early. Covered by the same suggested fix.
- [ ] Approve the CI runs. GitHub holds each push from this fork as "action required" until someone with write access approves it.
- [ ] Re-check both cases in the demo once the author pushes.
- [ ] Release as 17.0.0.

Issues this should close or affect:

| Issue | Expected outcome                                                                                                       |
| ----- | ---------------------------------------------------------------------------------------------------------------------- |
| #336  | Fixed: no dependency on `@angular/platform-browser/animations`                                                         |
| #194  | Fixed: the demo confirmed the enter animation plays on every open                                                      |
| #114  | Partly: transitions and scales are CSS custom properties; a custom animation type still means overriding the keyframes |
| #78   | Not fixed: the popover still disappears without an exit animation, same as on master. Stays open; see below            |

Already shipped separately in 16.3.2 (#365): the spurious `afterClose` on reopen.

#78 needs its own change after this PR: `_destroyPopoverOnceClosed` disposes the overlay as soon as it detaches, which removes the container before it can animate. Deferring the disposal until the close has finished should fix it.

## 3. Angular 22 support

#362. Starts once #363 has merged, since the animations DSL was the main obstacle.

- [ ] Bump `@angular/*` and `@angular/cdk` to 22, plus the matching `angular-eslint`, `@analogjs/vitest-angular` and the other build tooling.
- [ ] Update the library's peer dependency range.
- [ ] Run the full test suite under both zone and zoneless change detection.
- [ ] Decide on versioning: the Angular 22 bump is another breaking change after 17.0.0. Either release it as 18.0.0, or hold 17.0.0 and ship both together.

## 4. Positioning

The CDK `FlexibleConnectedPositionStrategy` is created with hardcoded settings (`withFlexibleDimensions(false)`, `withPush(false)`, `withViewportMargin(0)`). Most of these issues ask to expose or change that, so they should be designed as one API rather than one input per issue.

| Issue | Type    | Ask                                                |
| ----- | ------- | -------------------------------------------------- |
| #265  | feature | Configure the position strategy                    |
| #172  | feature | Expose `FlexibleConnectedPositionStrategy.apply()` |
| #135  | feature | Expose the overlay's `offsetX` / `offsetY`         |
| #166  | feature | Smoothly realign when the popover's size changes   |
| #260  | bug     | Popover doesn't fit in the viewport                |
| #218  | bug     | Can't scroll a popover taller than the page        |

- [ ] Design one configuration surface (an injection token for defaults plus an input) covering flexible dimensions, push, viewport margin and offsets.
- [ ] #260 and #218 are probably solved by allowing `withFlexibleDimensions(true)` / `withPush(true)` with a max height; confirm with a demo case.
- [ ] #166: assess whether a `ResizeObserver` that calls `realign()` is enough.

## 5. Anchoring and instantiation

| Issue | Type    | Ask                                                        |
| ----- | ------- | ---------------------------------------------------------- |
| #167  | bug     | Popover not honouring the anchor position (2019; reverify) |
| #110  | feature | Lazily instantiate popover content                         |
| #84   | feature | Anchorless popover (e.g. at a point or the viewport)       |
| #23   | feature | Alternative ways to build a popover                        |

- [ ] Reproduce #167 on 16.3.x; close it if it no longer occurs.
- [ ] #110: support an `ng-template` for the content (`matMenuContent` style).
- [ ] #84 and #23 overlap; scope them together as a service-based API (open a popover from a `TemplateRef`/component with an origin that can be an element, a point, or none).

## 6. Small features

| Issue | Ask                                                          | Notes                                                 |
| ----- | ------------------------------------------------------------ | ----------------------------------------------------- |
| #264  | Option to not trap focus                                     | Check what `autoFocus` / `restoreFocus` already cover |
| #263  | Separate class names for start/end vs before/after alignment |                                                       |
| #248  | Add/remove `backdropClass` dynamically                       |                                                       |
| #173  | Use with SVG anchors                                         |                                                       |
| #195  | Caret aligned to the anchor                                  | `help requested`                                      |
| #196  | Report the popover's actual position                         | `help requested`; overlaps with phase 4               |
| #136  | Encapsulate the CDK overlay styles                           | `needs clarification`                                 |

---

## Completed

| Date       | Item                                                                                                                                                                          |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-11-15 | 16.3.2: #365, no spurious `afterClose` when a popover is reopened                                                                                                             |
| 2026-11-14 | Triaged and labelled the open issues. Closed 14 stale ones: 7 completed (#230, #134, #14, #316, #303, #229, #151) and 7 not planned (#327, #320, #215, #258, #228, #315, #12) |
| 2026-11-14 | Release workflow: a pushed `vX.Y.Z` tag publishes to npm with `NPM_TOKEN` and creates the GitHub release. Backfilled 16.1.1, 16.2.0 and 16.3.0 on npm                         |
| 2026-11-14 | 16.3.1: #353, `SatPopoverModule` no longer provides zone change detection (fixes #364)                                                                                        |
