---
name: debug
description: use this when a test fails, a bug appears, or behavior is unexpected — find root cause before any fix. default debugging skill. do not use to skip TDD or to land past an open blocker.
---

# Debug (default)

Rewrite of obra/superpowers `systematic-debugging` @ `b36e0829`. Compress, not a paste. Alternatives in this repo: `debug-pocock` (tight loop first), `debug-anthropic` (short report). Load **one**.

Pairs with `tdd` (failing test for the cause) and `verify-before-done` (prove the fix). No `scripts/`.

## Iron law

**No fix without root cause.** Phase 1 first. Symptom patches are failure.

## When

Test failures, unexpected behavior, build/integration breaks, performance. Especially under time pressure or after a failed “quick fix.”

## Phases (in order)

### 1. Root cause

- Read the full error and stack. Note files, lines, codes.
- Reproduce with a tight, deterministic loop. For ordering bugs, hold a request or response with a channel, barrier, or deferred promise (releasing in teardown) rather than relying on 100x sleeps. Trace seeders/helpers for hidden wall-clock reads in fixed-date tests.
- Check recent changes (diff, deps, config, env).
- Multi-component: log request IDs, event types, sizes, and state transitions at each boundary (never raw credentials or secret-bearing frames), run once, see **where** it breaks, then go there.
- Deep stack: trace the bad value **up** to its source, checking provenance through composed reducers (a merge can copy local state into an authoritative-looking result). Fix the source.
- Treat a screenshot or first repro as an example, not the full scope — if broader ordinary cases also fail, reproduce those too.
- **Async editing & retained-view races:** For lost edits across saves, multi-tab storage races, or stale rows on navigation return, read [references/async-editing-races.md](references/async-editing-races.md).
- **UI wrapper, CSS & mobile-keyboard traps:**
  - *Host wrapper geometry:* When rendering inside an external shell/iframe/dashboard, read the host wrapper's source; a nested replaced element stuck at `150px` (`300px` wide) means a `height: 100%` chain died at an auto-height ancestor — size against the viewport instead.
  - *Style not applying:* Rule out browser cache and unbalanced CSS braces (`count('{') == count('}')`) before debugging theming logic.
  - *Mobile soft keyboard dismissing immediately:* Opening a mobile keyboard shrinks height below width so `(orientation: landscape)` matches on a portrait phone; check `matchMedia("(orientation: landscape)")`, `resize`, and `ResizeObserver` listeners (even on inactive screens) that steal focus or rebuild DOM while an editable control is focused. Reproduce in headless Chromium by shrinking `360x780 -> 360x280` with coarse pointer emulated and asserting `document.activeElement` stays on the input.

### 2. Pattern

Find working similar code. Read the reference completely. List every difference. Name dependencies and assumptions.

### 3. Hypothesis

Rank plausible causes by likelihood and cheapness to falsify; test one variable at a time without inventing a fixed hypothesis quota when a direct measurement isolates the defect. Worked → phase 4. Failed → new hypothesis, do not stack fixes. If you do not know, say so.

### 4. Fix

1. Failing test for this cause (`tdd`).
2. One change. No “while I’m here.”
3. Verify (`verify-before-done`) proportionally: tight regression plus required affected suites; separate immediate recovery (clearing state/cache) from permanent code fix and deployment activation.
4. Failed fix: if fewer than 3 attempts, back to phase 1. **If 3+ failed: stop. Question architecture with the operator.** Do not attempt fix #4 alone.
5. **A diagnosed live break is a repair, not a report:** When an investigation confirms a live defect within your authorized scope, carry the fix through verification rather than stopping at a menu of recommended options.

## Always

- One variable at a time.
- After a confirmed cause, add a guard if the layer can lie (validation at the boundary that failed).
- Remove temporary instrumentation before land.

## Ask first

- Fourth fix attempt or an architectural change after 3 failures.
- Production-only instrumentation.

## Never

- “Quick fix now, investigate later.”
- Several untested changes in one run.
- Skip the failing test.
- Land past an open blocker because debugging “unblocked” you in chat.

## Red flags

- “It’s probably X”
- “Just try changing this”
- Each fix reveals a new symptom elsewhere
- Lists of fixes with no investigation

## Upstream

obra/superpowers `skills/systematic-debugging` @ `b36e0829c6d0140e93cfef2ca599b1b07d4a7797` (MIT). See [SOURCES.md](../../SOURCES.md).
