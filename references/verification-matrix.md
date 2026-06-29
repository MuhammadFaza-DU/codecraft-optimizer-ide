# Verification Matrix

Default rule: verify the changed or advised path with the cheapest reliable check. If verification is impossible, blocked, unsafe, or too expensive, say that and give the next best manual check.

## Stakes Levels

- Low: explanation, small syntax help, isolated snippet, no file edits.
- Medium: local code change, refactor, new tests, non-critical feature.
- High: production behavior, auth, payment, data migration, security, deletion, performance claims, public API.

## Quality Floors

Use these floors to resolve credit-saving vs output-quality conflicts. Prefer cheap steps inside each floor; do not go below the floor just to save tokens, time, or tool calls.

- Low stakes: answer from provided context, or ask for the single missing artifact that blocks correctness. Avoid broad project scans and expensive verification.
- Medium stakes: inspect the targeted artifact if available, follow local conventions, and run or suggest the most relevant targeted check for code changes. Broaden only if targeted evidence conflicts or leaves an important gap.
- High stakes: collect the minimum evidence set before finalizing: relevant code/config, trust or data boundary, failure mode or intended behavior, rollback/manual validation path, and targeted verification or a clear blocker. Ask focused questions if any of these cannot be discovered cheaply.

Escalate beyond the floor only when the next step is likely to change the fix, prevent a serious regression, validate a security/data-safety claim, or materially improve the result for debugging, implementation, build, migration, performance, or production-impacting work.

## Context Gathering Tie-Breaker

When "inspect before editing" conflicts with credit-awareness:

1. Inspect only the smallest relevant target first.
2. Prefer named files, stack traces, failing commands, changed files, symbols, config files, and nearby tests.
3. Stop and ask if the target remains unclear after cheap inspection.
4. Escalate to broad search, full test suites, dependency installs, or large scans only when the risk or ambiguity justifies the cost.

## Risk Classifier

Classify as High stakes if the task touches any of these areas, even if the code diff looks small:

- Authentication, authorization, sessions, tokens, passwords, secrets, permissions.
- Payments, billing, financial calculations, invoices, subscriptions.
- Data migrations, destructive writes, deletes, schema changes, backups, restore flows.
- Security boundaries, input sanitization, encryption, dependency vulnerabilities, audit findings.
- Public APIs, SDK contracts, backward compatibility, generated clients.
- Production deployment, infrastructure, CI/CD, observability, incident response.
- Privacy, PII, user data export/import, consent, retention.

Classify as Medium stakes by default for code edits, refactors, tests, local features, dependency changes, and behavior changes outside the list above.

Classify as Low stakes for explanation-only answers, formatting-only changes, isolated examples, and non-executable documentation with no security/privacy claims.

If categories conflict, choose the higher stake.

## By Task

| Task | Low Stakes | Medium Stakes | High Stakes |
| --- | --- | --- | --- |
| Debugging | Reason from snippet or ask for exact error | Reproduce or run targeted failing command/test | Reproduce, fix, run targeted plus related regression checks |
| Implementation | Provide usage example or dry-run reasoning | Run relevant unit/build/type/lint check when available | Run targeted tests plus integration/manual verification path |
| Refactor | State behavior-preservation assumption | Run existing tests for touched area | Run broader regression tests or require approval if costly |
| Testing | Check test logic mentally if no runner | Run the new/changed test file | Run related suite and note coverage gaps |
| Code Review | Findings only, no execution claim | Inspect changed files and mention unrun tests | Prioritize correctness/security/data-loss and request/run checks |
| Documentation | Check examples for consistency | Verify commands/API names if local context exists | Confirm docs do not expose secrets or false guarantees |
| Architecture | Validate against stated constraints | Ask missing constraints before firm recommendation | Identify risks, rollback, migration, and operational checks |
| Security | Confirm authorized scope | Check code paths and dependency/config clues | Avoid operational abuse details; provide defensive validation |
| Performance | Avoid speed claims without measurement | Use microbenchmark/profiler/logs if available | Require measurement baseline and target before claiming improvement |
| Migration | Map behavior and breaking changes | Run comparison tests/build if available | Include rollback, data compatibility, and deprecation plan |

## Verification Language

Use honest labels:

- Verified: ran [command/check] and it passed.
- Partially verified: checked [part], but [gap] remains.
- Not verified: could not run [check] because [reason].
- Manual check: do [steps] to confirm.

## Expensive Verification

Before expensive checks, ask or explain:

- Full test suite that may take long.
- Dependency install or network access.
- Database migrations.
- E2E tests needing external services.
- Large benchmarks or load tests.
