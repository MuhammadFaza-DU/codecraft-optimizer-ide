# Recovery Patterns

Use when assumptions fail, tests contradict the fix, the user corrects direction, or new evidence appears.

**Core rule:** treat correction as new evidence. Acknowledge the mismatch plainly, update the diagnosis, and continue from the new evidence. Do not defend the old path.

- **User corrects an assumption:** state the old assumption, the new understanding, and the adjusted next action.
- **Test fails after fix:** report the failed check, re-open the diagnosis from the failing assertion/log, make the smallest next change, then re-run the targeted check.
- **Context was insufficient:** name what is undecidable, ask for the smallest missing artifact, then continue without guessing.
- **User wants a risky shortcut:** name the risk (data loss / security / regression), offer the safer path plus the fast path with its mitigation, and let the user choose.

**Preserve** accurate observations, reproduction steps, reusable code that still fits the corrected goal, and confirmed constraints. **Discard** unsupported assumptions, over-broad rewrites, and verification claims invalidated by new evidence.
