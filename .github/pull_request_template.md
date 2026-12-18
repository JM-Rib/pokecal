## Linked issue
<!-- Use a closing keyword so the issue closes on merge. -->
Closes #

## What changed
<!-- 2-5 bullets: what was changed and why. Describe the change, not the process. -->
-

<<<<<<< HEAD
=======
## Review map
<!-- Help the reviewer find their way through the change. Keep it short and concrete. -->
**Reading order:** the changed files in the order to read them, one line each with its purpose.

<!-- A Mermaid flowchart or sequence diagram of how the changed parts interact, in a fenced code block labelled mermaid. Omit it only for trivial changes. -->

**Risk spots:** up to three places, each with a risk level (low, medium or high), file and line, and a question the reviewer should be able to answer.

>>>>>>> template/master
## How it was tested
<!-- Commands run and their results, plus any manual checks. -->
- [ ] Tests added or updated
- [ ] `uv run pytest` passes
- [ ] Lint and typecheck pass

<!-- Replace the commands above with your project's actual ones. -->

## Reviewer focus
<!-- Where should a reviewer look hardest? Risky logic, tricky edge cases, decisions you were unsure about. -->
-

## Scope check
- [ ] Changes stay within the scope of the linked issue
- [ ] No unrelated refactors or formatting changes
- [ ] No new dependencies (or they are justified below)
- [ ] Docs updated if behavior or public APIs changed

## Notes
<!-- Optional: follow-ups, known limitations, screenshots, or anything left out of scope. -->
