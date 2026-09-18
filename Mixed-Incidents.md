# Mixed Production Incidents

Cross-stack fault isolation using impact, evidence, fault domain, hypothesis, safe remediation, and verification.

![Mixed Production Incidents screenshot](images/mixed-incidents.png)

## Architecture

![Mixed Production Incidents architecture](diagrams/Mixed-Incidents.svg)

## What this area teaches

OpsForge treats production operations as a repeatable reasoning process rather than a collection of memorized commands. This area connects conceptual understanding to command construction, evidence interpretation, safe remediation, and post-change verification.

## Operating workflow

1. **Establish impact.** Determine what users or workloads are affected and avoid changing the system before the scope is understood.
2. **Collect evidence.** Use the narrowest useful commands and telemetry to establish facts.
3. **Identify the fault domain.** Separate application, compute, network, identity, data, scheduling, and dependency failures.
4. **State a hypothesis.** Explain what evidence supports the suspected root cause.
5. **Apply the minimum safe change.** Prefer reversible and narrowly scoped remediation.
6. **Verify recovery.** Re-run evidence commands and confirm the original symptom is gone.

## How to use this page

Start in the Academy when the topic is unfamiliar. Move to the Command Manual when syntax is the weak point. Use Mixed Incidents and Chaos Lab when you can execute individual procedures but need practice combining them under uncertainty. Review mastery afterward to identify the next weak skill.

## Related areas

See the **Home**, **Architecture**, **Troubleshooting Method**, **Command Manual**, **Mixed Incidents**, and **Chaos Lab** pages for the wider operational model.
