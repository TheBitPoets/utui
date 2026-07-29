# Roadmap

## Phase 1

- panels;
- rows;
- columns;
- titles;
- truncation;
- optional colors.

## Phase 2

- divider and semantic status badges;
- focus;
- selection;
- scrolling;
- modal.

Phase 2 keeps focus, selection, and viewport state owned by the calling application. Before any
new public signature is implemented, a dedicated design issue must record and approve the chosen
state, sizing, clipping, and narrow-terminal contracts. Input decoding and event dispatch remain
Phase 3 work.

### Phase 2 delivery sequence

1. Done in #10 / PR #11: approve the public contracts and compatibility decisions.
2. Done in #12 / PR #13: add `Divider` and `StatusBadge` with ASCII and `no-color` snapshots.
3. Done in #14 / PR #15: add focus presentation and `ListView` with caller-owned state.
4. Done in #16 / PR #17: add `ScrollView` with deterministic clipping and no overflow.
5. Done in #18 / PR #19: add `Modal` with centered composition and narrow fallback.
6. Done in #20 / PR #21: consolidate documentation, examples, images, and verification.

The design gate in step 1 is intentionally reversible: implementation issues and exact signatures
are created only after the contracts have been reviewed. Phase 2 does not add an event loop,
terminal input adapter, application persistence, or direct student TUI integration.

The approved contract is versioned in
[`docs/architecture/phase-2-contracts.rst`](architecture/phase-2-contracts.rst) and tracked by
[issue #10](https://github.com/TheBitPoets/utui/issues/10); it was approved in
[PR #11](https://github.com/TheBitPoets/utui/pull/11). Divider and status-badge
implementation is tracked by [issue #12](https://github.com/TheBitPoets/utui/issues/12).
Caller-owned focus and `ListView` implementation is tracked by
[issue #14](https://github.com/TheBitPoets/utui/issues/14).
Style-preserving canvas composition and `ScrollView` implementation are tracked by
[issue #16](https://github.com/TheBitPoets/utui/issues/16).
Centered modal composition and narrow-terminal fallback are tracked by
[issue #18](https://github.com/TheBitPoets/utui/issues/18).
Release documentation and cross-platform verification are tracked by
[issue #20](https://github.com/TheBitPoets/utui/issues/20).
Formal milestone closeout and `v0.2.0` publication are tracked by
[issue #22](https://github.com/TheBitPoets/utui/issues/22).

## Product path to v1.0

Version `1.0` is the stable form of the deliberately small library, not a full-screen framework.
It includes pure responsive rendering, caller-owned interactive state, optional dependency-free
terminal input adapters, and verified integration boundaries. It still does not own an event
loop, application commands, persistence, printing, screen clearing, or redraw timing.

Each active milestone has an internal delivery target and a GitHub due date seven days later. The
gap is review and release margin, not implementation scope. If evidence moves a date, update both
the live milestone and this document with the reason. Only the next milestone is decomposed into
detailed implementation issues; later parent issues retain outcome-level plans until their
dependencies are complete.

### Phase 3 - Terminal adapters v0.3

**Internal target:** 2026-08-14. **GitHub due date:** 2026-08-21.

Deliver separate standard-library Windows and POSIX input adapters that normalize supported keys
to `KeyEvent`. Approve blocking, partial-input, EOF/error, modifier, and terminal-restoration
contracts before choosing public signatures. Tests use injected I/O; manual checks cover supported
Windows and Linux terminals. The application continues to own commands, state, event dispatch,
screen output, and redraws.

Exit gates:

- arrows, Enter, Escape, Tab, and printable characters have deterministic normalized behavior;
- modifiers are best-effort and every workflow has alternatives without modifiers;
- terminal state restoration is covered for normal exit and documented error paths;
- Python 3.11-3.13 CI, manual Windows/Linux checks, Sphinx, examples, and two clean review rounds
  pass;
- version `0.3.0`, tag, and release are published after the verified closeout merge.

#### Phase 3 delivery sequence

1. Completed in [#30](https://github.com/TheBitPoets/utui/issues/30) and PR #31: approve
   the public facade, timeout, decoding, failure, and restoration contracts without implementation.
2. Completed in [#33](https://github.com/TheBitPoets/utui/issues/33) and PR #34: add the
   shared facade, timeout policy, pure backend seams, and public docs.
3. Completed in [#35](https://github.com/TheBitPoets/utui/issues/35) and PR #36: add the
   POSIX backend with PTY integration and exact-restoration tests.
4. Completed in [#37](https://github.com/TheBitPoets/utui/issues/37) and PR #38: add the
   Windows console-record backend with injected virtual-key, modifier, repeat, and Unicode tests.
5. Completed in [#39](https://github.com/TheBitPoets/utui/issues/39) and PR #40:
   consolidate the cross-platform example, manual protocol, guides, images, and release evidence.

The design gate in step 1 preserved reversibility until approval. Later platform child issues and
exact internal file placement are created only when their slices begin. The approved contract is versioned in
[`docs/architecture/phase-3-input-contracts.rst`](architecture/phase-3-input-contracts.rst) and
tracked by [issue #30](https://github.com/TheBitPoets/utui/issues/30). The parent plan is
[issue #24](https://github.com/TheBitPoets/utui/issues/24); product-roadmap alignment was
completed in [issue #28](https://github.com/TheBitPoets/utui/issues/28) and PR #29.
Formal milestone closeout and `v0.3.0` publication are tracked by
[issue #41](https://github.com/TheBitPoets/utui/issues/41).

### Phase 4 - Integration-ready v0.4

**Internal target:** 2026-09-18. **GitHub due date:** 2026-09-25.

**Status:** Completed on 2026-07-28 with the verified `v0.4.0` release. Phase 3 completed early,
so Phase 4 started on 2026-07-22 before the original 2026-08-24 plan and finished ahead of the
original target.

Publish an application-neutral adapter contract, fixture dictionaries, expected frames, and
guidance compatible with `scripts/student_lab_layout.py` and `.student-lab-layout.json`.
Coverage includes assignment detail, workspace, activity, allowed help, help requests, report,
tests, grading, runner, and quick guide across wide/narrow, ANSI/`no-color`, resize, focus,
scrolling, and modal states.

The real adapter and application persistence remain in `2cornot2c` and require their own
repository plan. This repository never imports or copies its domain logic. Exit requires linked
consumer evidence, legacy ASCII fallback preservation, complete documentation, cross-platform
verification, two clean review rounds, and the `v0.4.0` release.

Tracked by [parent issue #25](https://github.com/TheBitPoets/utui/issues/25).
Before consumer integration starts, the repository, distribution, and import package complete the
hard pre-v1 `utui` rename tracked by
[parent issue #51](https://github.com/TheBitPoets/utui/issues/51). The normative rename
contract is [`docs/architecture/utui-rename-contract.rst`](architecture/utui-rename-contract.rst).

#### Phase 4 delivery sequence

1. Done in [#43](https://github.com/TheBitPoets/utui/issues/43) /
   [PR #44](https://github.com/TheBitPoets/utui/pull/44): approve the one-way ownership
   boundary, non-public reference-adapter strategy, persisted-layout mapping, compatibility
   promise, fallback, and evidence matrix.
2. Done in [#45](https://github.com/TheBitPoets/utui/issues/45) /
   [PR #46](https://github.com/TheBitPoets/utui/pull/46): add synthetic neutral fixtures,
   a reference adapter outside `src`, core wide/narrow/vertical snapshots, basic focus/collapse
   translation, ANSI geometry, and `no-color` example smoke coverage.
3. Done in [#47](https://github.com/TheBitPoets/utui/issues/47) /
   [PR #48](https://github.com/TheBitPoets/utui/pull/48): verify the complete tiny,
   persisted-layout, focus/collapse, resize, scrolling, modal, ANSI-input, modifier-free, Windows,
   and Linux evidence matrix without moving state or commands into the library.
4. Done in [#49](https://github.com/TheBitPoets/utui/issues/49) /
   [PR #50](https://github.com/TheBitPoets/utui/pull/50): complete Sphinx integration
   guides, reproducible images, and the versioned evidence matrix.
5. Done in [#51](https://github.com/TheBitPoets/utui/issues/51),
   [#52](https://github.com/TheBitPoets/utui/issues/52), and
   [PR #57](https://github.com/TheBitPoets/utui/pull/57): approve and complete the hard rename,
   including the atomic maintained-tree migration, repository identity, clean-install evidence,
   and immutable legacy comparison baseline.
6. Done in consumer PRs
   [#489](https://github.com/TheBitPoets/2cornot2c/pull/489),
   [#493](https://github.com/TheBitPoets/2cornot2c/pull/493), and
   [#495](https://github.com/TheBitPoets/2cornot2c/pull/495), with documentation closeout in
   [#567](https://github.com/TheBitPoets/2cornot2c/pull/567): integrate the adapter and CLI,
   preserve the legacy fallback and persisted layout state, and record no-skip Windows/Linux
   Python 3.11-3.13 evidence.
7. Done in [#59](https://github.com/TheBitPoets/utui/issues/59) /
   [PR #60](https://github.com/TheBitPoets/utui/pull/60): verify and publish
   [`v0.4.0`](https://github.com/TheBitPoets/utui/releases/tag/v0.4.0), then close the release
   child, parent, and milestone in the documented order.

The normative contract is
[`docs/architecture/phase-4-adapter-contracts.rst`](architecture/phase-4-adapter-contracts.rst).
Its approval is recorded by merging PR #44 for issue #43. No implementation slice may add a
public adapter/model or modify `2cornot2c` without a new design decision and explicit repository
authorization.

### Phase 5 - Release candidate v0.9

**Internal target:** 2026-10-16. **GitHub due date:** 2026-10-23.

**Status:** Consumer-driven API design started early on 2026-07-28; the target and due date remain
unchanged.

Freeze the candidate public API, audit compatibility, harden behavior discovered through real
integration, validate clean source and wheel installations, and complete API, architecture,
user/developer, troubleshooting, example, image, support, versioning, and release-runbook
documentation.

The installer integration revealed one concrete pre-freeze gap: wrapped text cannot use
``ScrollView`` without knowing the final layout width in advance. A generic, pure ``TextView`` is
therefore admitted as demonstrated consumer work, not as a speculative product area. Its contract
must be approved in [#61](https://github.com/TheBitPoets/utui/issues/61) before implementation.
No other new widget enters the milestone without equivalent consumer evidence and a separate
design gate.

Exit requires no known P0/P1 finding, an explicit waiver for any deferred P2, zero runtime
dependencies, complete automated/manual platform evidence, two clean review rounds, and a
published `v0.9.0` release that starts the bounded feedback window.

Tracked by [parent issue #26](https://github.com/TheBitPoets/utui/issues/26).

#### Phase 5 delivery sequence

1. Done in [#61](https://github.com/TheBitPoets/utui/issues/61) /
   [PR #62](https://github.com/TheBitPoets/utui/pull/62): approve the additive ``TextView`` API,
   caller-owned state, width-dependent measurement, ASCII indicator, clipping, compatibility,
   and verification contracts.
2. After design approval, implement ``TextView`` in a separate issue and draft PR with
   deterministic snapshots, Sphinx reference, guides, and a consumer-owned example.
3. Audit and freeze the complete candidate public API, including the approved widget.
4. Complete distribution, cross-platform, documentation, and release-runbook verification.
5. Publish ``v0.9.0`` and start the bounded feedback window.

### Phase 6 - Stable product v1.0

**Internal target:** 2026-11-06. **GitHub due date:** 2026-11-13.

Resolve release-candidate findings without expanding scope, freeze the v1 compatibility contract,
complete end-to-end Windows/Linux acceptance with consumer evidence, and publish migration,
support, changelog, tag, and GitHub release artifacts. PyPI publication is an explicit maintainer
decision gate and is not implied by this schedule.

Exit requires all supported Python/platform gates, ASCII/ANSI, narrow-terminal, resize, input,
focus, scrolling, modal, documentation, and release checks to pass. The parent issue and milestone
close only after the verified `v1.0.0` release.

Tracked by [parent issue #27](https://github.com/TheBitPoets/utui/issues/27).

## Product extensions after v1.0

The following sequence records the product direction approved on 2026-07-22. It deliberately does
not expand the scope or move the dates of the v1.0 path. Dates are planning forecasts and must be
revalidated after the v1.0 feedback window before live milestones and parent issues are created.

These extensions keep the v1 contracts: rendering remains pure, state and redraw timing remain
caller-owned, terminal adapters remain separate, and runtime dependencies remain zero. The core
will not expose a blocking `readline()` or take ownership of an event loop. Line editing is instead
modeled as pure `KeyEvent` reduction plus ASCII widgets rendered by the existing pipeline.

Every phase starts with a design issue before public names or signatures are approved. Defaults
must remain backward compatible, and all visual behavior requires deterministic wide, narrow,
tiny, ANSI, and `no-color` snapshots.

### Phase 7 - Presentation primitives v1.1

**Internal target:** 2026-12-04. **Candidate GitHub due date:** 2026-12-11.

Add the smallest generally useful presentation primitives inspired by terminal renderers without
copying their output lifecycle:

- titled and aligned dividers through an additive `Divider` contract;
- a `Padding` wrapper that clips safely when insets exceed the available rectangle;
- an `Align` wrapper with explicit horizontal and vertical behavior;
- a pure ASCII `ProgressBar` whose completed and total values are supplied by the caller;
- additive `Panel` subtitle, content-padding, or title-alignment options only when the design gate
  demonstrates a concrete use case and preserves existing defaults.

Exit requires approved sizing and narrow-terminal contracts, stable visible widths, zero implicit
timers or refresh, public docstrings and Sphinx reference, executable examples, and Windows/Linux
evidence. `Table`, `Tree`, styled-text spans, markup, Markdown, syntax highlighting, and managed
live output remain outside this phase.

### Phase 8 - Minimal line editing v1.2

**Internal target:** 2027-01-15. **Candidate GitHub due date:** 2027-01-22.

Provide readline-like editing primitives without implementing a blocking prompt session:

- additive normalized keys for Backspace, Delete, Home, and End;
- immutable caller-owned line state and a pure `KeyEvent -> state + action` reducer;
- a `TextInput` widget with prompt, placeholder, default value, and an ASCII-visible cursor;
- stable horizontal viewport behavior that keeps the cursor visible without overflowing;
- optional `*` masking for password presentation;
- synchronous validation on submit with an ASCII error message and optional cursor position.

Submit and cancel are actions returned to the application. The application owns accepted values,
domain validation, commands, persistence, focus, and loop policy. Multiline editing, OS clipboard,
Vi/Emacs modes, mouse input, asynchronous validation, and syntax highlighting are explicitly
deferred.

### Phase 9 - Assisted input v1.3

**Internal target:** 2027-02-12. **Candidate GitHub due date:** 2027-02-19.

Add deterministic assistance around the v1.2 line editor:

- caller-owned in-memory history navigation with draft restoration;
- synchronous prefix completion from caller-provided candidates;
- a single-column ASCII completion menu rendered below the input inside its assigned rectangle;
- explicit active-item, accept, next, previous, and close behavior;
- collision rules for narrow and short terminals, including vertical clipping;
- modifier-free commands for every required workflow.

When the completion menu is open, it owns Up/Down navigation before history. File-backed history
and slow completion providers remain application responsibilities. Free-floating overlays, fuzzy
ranking, nested completion, asynchronous completion, history search, and auto-suggest remain
deferred until usage evidence justifies their contracts.

### Phase 10 - ASCII data views v1.4

**Internal target:** 2027-03-12. **Candidate GitHub due date:** 2027-03-19.

Add two read-mostly data views with deliberately bounded contracts:

- an ASCII `Table` MVP with optional header, left/center/right alignment, fixed or proportional
  columns, minimum and maximum widths, wrap or stable `...` truncation, optional row separators,
  and vertical clipping;
- a static ASCII `Tree` whose labels and expanded state are supplied by the caller, with stable
  guide characters, depth clipping, and narrow-terminal behavior;
- a design decision, but no automatic commitment, for a responsive `Flow` layout after intrinsic
  measurement needs are demonstrated by repeated items such as badges.

Nested tables, arbitrary markup, automatic data inspection, filesystem access, HTML/SVG export,
and application-specific models are out of scope. The student application may map its own test,
grading, report, runner, and workspace dictionaries to these widgets through its adapter.

## Deferred optional work

- mouse support;
- drag and drop;
- tmux-specific behavior;
- animation scheduling or timing.
- multiline editing and soft-wrap cursor navigation;
- fuzzy or nested completion and history auto-suggest;
- incremental history search;
- complete Vi or Emacs editing modes;
- operating-system clipboard integration;
- asynchronous completion or validation;
- Markdown, syntax highlighting, pretty-printing, traceback, or logging renderers;
- managed `Live`/`Console` output, markup parsing, or automatic refresh.

These items have no date and do not block the stable core or planned product extensions. They
require a demonstrated consumer need and a new design gate. Applications can already render
successive caller-provided ASCII frames; timing, scheduling, and cancellation remain
application-owned.

## Milestone register

Create a GitHub milestone and parent issue before starting a non-trivial phase. Keep this table in
sync with the parent issue's checklist and implementation traceability.

| Milestone | Status | Internal target | GitHub due | Dependencies | Parent issue | Outcome / deferred work |
| --- | --- | --- | --- | --- | --- | --- |
| Project foundations v0.1 | Complete | 2026-07-20 | 2026-07-27 | Core scaffold | [#2](https://github.com/TheBitPoets/utui/issues/2) | Governance, docstrings, Sphinx, CI; merged in PRs #5 and #6 |
| Phase 1 - Core rendering | Complete | 2026-07-20 | Pre-tracking | None | Pre-tracking | Initial ASCII rendering scaffold |
| Interactive widgets v0.2 | Complete | 2026-07-21 | 2026-08-17 | Stable core API | [#7](https://github.com/TheBitPoets/utui/issues/7) | Released as [`v0.2.0`](https://github.com/TheBitPoets/utui/releases/tag/v0.2.0); terminal input and integration work deferred |
| Terminal adapters v0.3 | Complete | 2026-07-22 | 2026-08-21 | v0.2 | [#24](https://github.com/TheBitPoets/utui/issues/24) | Released as [`v0.3.0`](https://github.com/TheBitPoets/utui/releases/tag/v0.3.0); Phase 4 integration work deferred |
| Integration-ready v0.4 | Complete | 2026-07-28 | 2026-09-25 | v0.3 and consumer availability | [#25](https://github.com/TheBitPoets/utui/issues/25) | Released as [`v0.4.0`](https://github.com/TheBitPoets/utui/releases/tag/v0.4.0); installer feedback informs the v0.9 design gate |
| Release candidate v0.9 | Implementation planned | 2026-10-16 | 2026-10-23 | v0.4 and integration evidence | [#26](https://github.com/TheBitPoets/utui/issues/26) | `TextView` contract approved in [#61](https://github.com/TheBitPoets/utui/issues/61) / PR #62; implementation precedes candidate API freeze, packaging, hardening, and complete docs |
| Stable product v1.0 | Planned | 2026-11-06 | 2026-11-13 | v0.9 feedback window | [#27](https://github.com/TheBitPoets/utui/issues/27) | Stable API and verified `v1.0.0` release; PyPI is a separate decision gate |
| Presentation primitives v1.1 | Candidate | 2026-12-04 | 2026-12-11 | v1.0 feedback and design gate | To create after v1.0 | Divider title, `Padding`, `Align`, pure `ProgressBar`; no managed output |
| Minimal line editing v1.2 | Candidate | 2027-01-15 | 2027-01-22 | v1.1 and input design gate | To create after v1.1 | Pure line reducer, `TextInput`, ASCII cursor, viewport, masking, validation |
| Assisted input v1.3 | Candidate | 2027-02-12 | 2027-02-19 | v1.2 line state | To create after v1.2 | In-memory history, prefix completion, single-column ASCII menu |
| ASCII data views v1.4 | Candidate | 2027-03-12 | 2027-03-19 | v1.3 and measurement design | To create after v1.3 | Bounded `Table` and static `Tree`; `Flow` remains a decision only |
| Optional interaction | Deferred | None | None | Demonstrated need after planned extensions | To create only if approved | Mouse, drag/drop, tmux, advanced editing/completion, managed animation |

