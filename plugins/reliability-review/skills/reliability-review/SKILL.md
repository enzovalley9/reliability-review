---
name: reliability-review
description: Review production-facing code and infrastructure changes for failure modes that can cause outages, data loss, corruption, duplication, deadlocks, leaks, or silent degradation. Use this skill for backend services, APIs, workers, queues, schedulers, databases, migrations, distributed workflows, and other operationally critical paths. The review is read-only.
compatibility: Requires read access to the diff, callers, data flow, and operational configuration relevant to the change.
---

# Reliability Review

Trace how the changed system behaves under success, partial failure, retry, concurrency, overload, and recovery.

## Understand the operational path

Identify:

- request, event, job, or scheduler entry point;
- external services and storage touched;
- state transitions and side effects;
- retry and timeout boundaries;
- concurrency model;
- acknowledgement or commit point;
- observability and operator recovery path.

Read callers and consumers when the failure mode crosses file boundaries.

## Review failure modes

Look for concrete risks involving:

- external calls without timeouts, cancellation, or bounded retries;
- retries without backoff, jitter, or terminal handling;
- non-idempotent handlers, webhooks, jobs, and consumers;
- acknowledgement before durable completion;
- race conditions, TOCTOU, double writes, and lost updates;
- unbounded queues, loops, concurrency, payloads, or memory;
- leaked connections, handles, tasks, promises, goroutines, or locks;
- partial writes without compensation or recoverable state;
- poison messages without dead-letter or quarantine strategy;
- schema migrations incompatible with live readers and writers;
- deployment ordering and mixed-version behavior;
- expensive operations on hot paths;
- failures that are swallowed, mislabeled, or missing actionable telemetry;
- recovery procedures that cannot be safely repeated.

## Validate the failure sequence

For each finding, describe:

1. trigger or degraded dependency;
2. system behavior;
3. state left behind;
4. user or operational impact;
5. why existing controls do not contain it;
6. smallest compatible mitigation;
7. test or probe that demonstrates recovery.

Avoid speculative micro-optimizations. A finding should have a credible failure sequence.

## Severity

- `CRITICAL`: likely data loss, corruption, or broad outage.
- `HIGH`: serious partial outage, duplication, stuck processing, or difficult recovery.
- `MEDIUM`: resilience gap with bounded impact or less likely prerequisites.
- `LOW`: concrete operational hardening with limited immediate risk.

## Report format

List findings first:

```markdown
### <SEVERITY>: <concise title>

- Location: <file:line>
- Failure sequence: <trigger → behavior → impact>
- Existing controls: <what already helps>
- Recommendation: <smallest effective change>
- Verification: <failure or recovery test>
- Confidence: high | medium | low
```

Close with cross-cutting patterns, unreviewed scope, and an explicit `no findings` statement when appropriate.

Do not edit code unless the user separately asks for implementation.
