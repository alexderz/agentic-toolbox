# Extract reusable project knowledge for another agent

Use when a user wants another project or agent harness to benefit from prior work without inheriting the original product.

## 1. Inventory before choosing the home

Read the source project's current context and relevant code, not only its handover claims. Locate existing general-purpose skills/toolkits and inspect their scope, repository visibility and current state. Prefer extending the existing general home. Keep a dirty shared checkout intact; use a branch or worktree for this extraction.

Sort candidates into three buckets:

- Transferable: API grounding, build/asset pipeline, runtime behavior, reproducible tests, debugging techniques, operational mechanisms.
- Product-owned: domain/game rules, design decisions, user-facing content, progression/rewards, production deployment contracts.
- Installation-owned: hosts, runtime accounts, service names, network addresses, credential locations and installed-version snapshots.

Place the first bucket in the reusable toolkit. Leave the other two with their owners and supply explicit links only when helpful. Do not duplicate a mature product to create a new starter.

## 2. Distill evidence into instructions

For every transferable lesson identify the actual observed behavior and the versions or conditions that matter. Write an imperative procedure plus the failure mechanism. Separate a measured limit from a universal requirement and an unresolved scenario failure from an established cause.

Use authoritative API declarations and official docs for current capabilities. Treat historical catalogs as snapshots, not a permanent prohibition on features added later. Preserve provenance; inspect licensing before copying an external skill, dataset or script wholesale. Linking an optional catalog can be better than maintaining a second stale copy.

Do not carry old provider preferences, token-budget workarounds, self-imposed approval gates or product-specific choices into a general technical rule.

## 3. Make a self-contained consumer path

Supply:

- A short README and start-here document with prerequisites, exact build/test commands and scope.
- A class-level SKILL.md with the ordered workflow, standing constraints and pitfalls.
- A small topic-based reference set, not one file per past session.
- Existing reusable scripts/templates after inspection, with product assumptions made explicit.
- A paste-ready external-agent handoff that points at those files, leaves the new product's design to its owner and names the next runnable step.
- A source/evidence index distinguishing historical observations, tested commands and outstanding client/runtime gaps.

Use relative links and explicit input parameters. Keep machine-specific adapters optional. Do not copy root MCP configuration, credentials, logs, generated dependencies or another game's live world into a new project. New products need their own identifiers and namespaces; update references together rather than merely renaming the visible title.

State the copy boundary and test boundary together. Run toolkit-specific regression tests in the toolkit; either export and adapt their fixtures with the new product or instruct the consumer to supply product tests. Do not require an omitted test directory or leave fixtures pointing at a starter folder the next step renames. Verify a clean extraction using exactly the listed files, without the original checkout's generated output or installed dependencies.

## 4. Inspect the runnable helpers

Read script bodies before describing them as reusable. Look for home-directory defaults, blanket deletions, hard-coded accounts, shared container names, network exposure, borrowed dependency symlinks and unchecked return codes.

Prefer a fresh disposable test copy over mutating a supplied installation. Keep original worlds, configuration secrets and permissions out of that copy. Send the runtime's clean-stop command, bound shutdown explicitly and target cleanup only at the resources this run created. These are test-isolation properties, not permission to change production services.

A smoke test must require separate evidence of process startup and execution of the actual script under test. Reject a generic startup line or bare PASS as a configurable script expectation: otherwise one startup line can satisfy both assertions. Add a negative test with startup-only output and the overridden expectation, as well as a positive test for a namespaced literal script marker. Replace leftover starter markers when extracting a new product. Capture the real exit status through pipelines. Keep raw runtime logs local when they can contain personal identifiers.

Validate command examples against the helper's own preflight contract. If an image must have an explicit tag or digest and be present locally, show an accepted value and the engine's pull command before the smoke command; a plausible-looking untagged placeholder is not a runnable example.

## 5. Verify at the right levels

Run the consumer commands from the documented entry point. Check every local link after moving historical files. Validate metadata and platform claims against actual executable dependencies. Exercise both the normal path and source-data-preservation/refusal paths of changed scripts, then obtain independent code review.

Report each level separately: compiler/build, tooling regression tests, real engine load, runtime read-back, movement/interaction scenarios and client experience. Do not call a script reliable solely because mocks pass. Verify the intended engine version from the test process's own log; a current production server does not make archived test stock current. When a real run rejects a generated setting, correct the test configuration and add its regression instead of suppressing the error detector. Rerun the real engine after the correction. When the real runtime is still pending, record pending status and the exact remaining check rather than manufacture evidence or label it complete.

Publish only within the authorized visibility and verify the exact remote artifact before claiming availability. Return the external consumer's URL/path, entry file and concise verified-versus-unfinished status. Keep product implementation progress separate from completion of the reusable handoff.
