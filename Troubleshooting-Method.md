# Troubleshooting Method

Impact → Evidence → Fault Domain → Hypothesis → Safe Change → Verification.

## Product view

![Troubleshooting Method screenshot](images/mixed-incidents.png)

## Architecture

![Troubleshooting Method architecture](diagrams/Troubleshooting-Method.svg)

## Purpose

This section connects the visible OpsForge workflow to the operational systems and reasoning patterns behind it. The diagram is intentionally scoped to this page rather than repeating a generic platform diagram.

## Operating model

OpsForge trains a consistent production workflow: **Impact → Evidence → Fault Domain → Hypothesis → Minimal Safe Change → Verification**. Commands are treated as evidence-gathering tools. Remediation is not considered complete until the original symptom and supporting telemetry have been checked again.

## Practice guidance

Use the guided material first when the system or command family is unfamiliar. Move into independent testing once you can explain both the command syntax and the evidence it should produce. For production-style practice, continue into Mixed Incidents and Chaos Lab where the root cause is not given in advance.

## Related documentation

Use the sidebar to move between Academy, AWS, Kubernetes/EKS, Linux, Command Manual, Mastery, Adaptive Review, Mixed Incidents, Chaos Lab, Airline Modernization, architecture, CI/CD, the demo pipeline, and the troubleshooting method.
