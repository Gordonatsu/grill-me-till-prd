# Reviewer briefs

Every reviewer is read-only and returns the same finding format:

```
file:line
what is wrong (one sentence)
evidence actually observed (the code read, or command output)
frequency 1-5 — how often the path is hit in real use
severity 1-5 — how bad it is when it happens
why this is not a false positive (one line)
```

Score = round(frequency × severity / 2.5).

## CodeRabbit (local)

Dispatch the `coderabbit:code-reviewer` subagent with the diff scope and the finding format above. If it errors, rerun the same brief with a `general-purpose` subagent and say so.

## Lens subagents (huge reviews only)

Three fresh `general-purpose` subagents, dispatched in parallel, one lens each, with the finding format. They read the repository; they do not edit.

1. **Security and trust boundaries** — "Review the diff for security and trust-boundary defects: unvalidated input reaching a privileged path, authentication and authorization gaps, injection, secret handling, unsafe deserialization, and anything crossing a trust boundary. Report only defects with evidence."
2. **Data and migrations** — "Review the diff for data defects: destructive or irreversible migrations, schema changes without a rollback, lost writes, unbounded queries, cache invalidation, and backfills that can corrupt existing rows."
3. **Tests and edge cases** — "Review the diff for coverage of the behaviour that changed, and for edge cases the change breaks: empty and null input, concurrency, retries, partial failure, and error paths that are now wrong or unreachable."

When security paths matched, lens 1 is replaced by the security auditor rather than run alongside it. It carries its own domain scope, routing to the `security-expert` skills, and the same finding format, so it needs no brief beyond the diff, the changed paths, and the phase being pre-merge.

## Cloud reviewers

Message text for `send_session_events`:

```
Review branch <branch> against <base> in /workspace/repo.
Run: git diff <base>...HEAD
Read the changed files and enough surrounding code to judge them.
Report findings in the required format, ordered by frequency x severity.
Task context: <one paragraph on what the change is for>
```

## Second opinion

For one contested finding, sent to a cloud seat that did not review the change:

```
A reviewer reported this finding on <branch> in /workspace/repo:

<the finding verbatim, with file:line>

Argue the opposite: show that this is not a real defect, or that it is rarer or less severe than claimed. Read the code at that location and its call sites. Then give your own frequency 1-5 and severity 1-5 with the evidence you observed, and state plainly which side the evidence supports.
```
