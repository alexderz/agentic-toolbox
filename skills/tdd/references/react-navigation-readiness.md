# React navigation and asynchronous readiness

Use this recipe for transcript switches, delayed pane loads and feedback that must correspond to an explicit user selection.

## 1. Reproduce through the action and its real consumers

1. Read the production action, focused-pane derivation, RPC create/resume binding, event-owner ledger and transcript renderer before assembling the harness; quiet RPC hydration and event-driven hydration can establish ownership through different producers.
2. Mount the smallest real router/store/pane/runtime integration that reaches the symptom. Stub external I/O completion, not the readiness decision under test.
3. Translate a supplied probe into a colocated behavioral regression. Preserve its causal state transitions; remove diagnostics and review-specific narration.
4. Run RED and inspect the failed assertion. Re-run the same test names against an isolated exact-base checkout when reviewing a corrective delta; preserve the working tree and compare name sets, not headline counts alone.

Model the real unbind/select/bind order because shared selection mirrors can otherwise retag the outgoing runtime or suppress a restored transcript. Navigate and wait for the committed destination/resume entry before completing a synthetic load; binding during the old draft route can trigger a second reset that is only a fixture artifact.

## 2. Separate intent, ownership, lifetime and readiness

- Arm intent only at an explicit user action and capture the outgoing bound surface before focus changes; selected IDs may already name an incoming transcript.
- Compare connection, owning profile and durable session identity together; the first matching row in a unified list cannot prove the current runtime's owner.
- Trace ownership back to the producer that bound the displayed runtime before choosing a fallback; an empty event-owner ledger does not prove ambient ownership. Retain the resolved RPC owner with the runtime binding when quiet creates/resumes otherwise lose that evidence.
- Capture the outgoing binding before the explicit action mutates destination hints; a pending resume hint describes where the user wants to go, not who owns the still-visible source.
- Preserve unknown ownership as unknown. For an unchanged committed runtime/durable binding, retire the no-op confirmation without inventing an ambient identity; retain proven source scope through a genuine owner handover so its later destination commit can still confirm.
- Resolve lineage/root aliases through the successful focus/open result; list normalization must neither arm intent nor substitute a composer draft key for transcript identity.
- Retire intent on a superseding draft, unrelated scope change or actual destination removal; returning to a saved bucket must not resurrect an old action.
- Observe logical pane/store lifetime rather than unconditional effect cleanup; StrictMode replays cleanup, while first-mounted destinations may not have a transcript effect yet.
- Distinguish an intended owner's activation from an unrelated profile switch; positive activation tests prevent cancellation rules from disabling legitimate handovers.
- Classify modal overlays separately from primary workspace pages; a page can replace the primary while a different tile is genuinely foreground.

## 3. Assert the committed output, not load completion

Observe the actual runtime message snapshot and rendered transcript when asserting confirmation. A network promise resolving or a selected ID changing does not prove that the outgoing rows have retired.

For normalized or branched transcripts, compare the intended normalized active head rather than requiring every raw database row to render. Test an empty destination explicitly: an empty array's `every` check succeeds even when stale runtime rows remain. When selectors expose tracked proxies, subscribe to their snapshot but compare raw runtime objects for reference identity; a stable runtime handle alone will not invalidate a memo.

Consume a confirmation once even if its preference, global mute or hardware support suppresses delivery; enabling feedback later must not replay it.

## 4. Cover the negative paths and positive controls

Exercise these as separate meaningful behaviors:

- Genuine boot restore versus the first explicit route selection.
- First-mounted and warm panes, including StrictMode replay.
- Rapid successive selections with an earlier load completing last.
- Same-session reselection and duplicate durable IDs across owners.
- Quiet non-ambient primary reselection with an empty event-owner ledger; an event-tagged duplicate-ID test does not cover this fallback.
- RPC-bound source ownership surviving a changed same-ID destination hint; exercise actual create/resume producers as well as the rendered handover, because pre-seeding a test-only owner field cannot prove production publishes it.
- Legitimate owner activation versus unrelated profile changes.
- Draft replacement, tile/layout removal and bucket restoration before completion.
- Hidden panes, modal overlays and a visible tile over a workspace page.
- Empty transcripts, colliding row IDs and normalized branch heads.
- Metadata-only refreshes and reconnects remaining quiet.
- Independent preference persistence and global mute without replay.

## 5. Exercise actual browser components

1. Use fresh browser contexts, synthetic content and controlled local I/O; block unrelated network origins.
2. Drive existing open/focus/router actions and render real transcript/composer/pane components.
3. Assert that the intended content is visible at feedback time and that unchanged route contracts remain unchanged.
4. For a warm surface, assert DOM node identity, an edited draft and an actual scrolled position before and after returning.
5. Compare an unexpected browser failure against the exact base before expanding the fix into unrelated pagination or retention behavior.
6. Stop disposable servers and remove temporary repository fixtures before committing; retain evidence outside the source tree.

Instrumenting vibration/provider dispatch proves a request, not physical-device feedback. Report the hardware gap separately, and do not describe a component fixture as a full authenticated-app end-to-end test.
