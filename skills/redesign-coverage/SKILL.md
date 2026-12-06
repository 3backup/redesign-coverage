---
name: redesign-coverage
description: Check whether an existing product's required behavior survives a redesign. Use when comparing requirements, code, screens, or prototypes across two versions to identify lost fields, states, permissions, or user journeys.
---

# Review a redesign for requirements coverage

Review the supplied baseline, candidate and acceptance requirements. Work in read-only mode. If an artifact is missing, complete the checks the evidence supports and identify what would resolve the remaining questions.

1. Establish the baseline. Keep supplied requirement IDs. When there is no formal requirements list, derive the inventory from the baseline behaviors you can demonstrate, assign short IDs and cite each as observed behavior. Keep the actor, starting state and expected outcome together. Record who approved each documented change and where the decision appears, when that evidence is supplied.
2. Trace each requirement in both versions. Follow renamed controls and alternative paths, including actions moved to a detail screen or a later step. For a required field, check whether a person can enter the value and whether the subsequent step retains it. For a journey, trace through its final outcome under the stated role. A visible control alone establishes its presence.
3. Use the strongest evidence available. Run actions in an authorized local prototype when possible. For source inspection, follow handlers and their reachable states. For static designs, identify frames and connections. Describe exactly what each method establishes. If testing would submit a real booking or change external data, use the supplied demo or record the unresolved check.
4. Assign one verdict per requirement. **Preserved** means the expected outcome is reachable under the stated conditions. **Missing** means there is affirmative evidence of a removed capability or broken route. **Approved change** requires an explicit decision covering the difference. **Unverified** identifies a gap in access or evidence. Use **Pre-existing gap** when both versions demonstrably fail the same stated requirement. Keep those gaps separate in the summary.
5. Return the coverage table and concrete follow-up decisions using the [report template](assets/report-template.md). Cite supplied artifacts with a relative path, selector, frame name, or reproducible sequence. Explain absences by naming the candidate route or form you checked. Record whether each result comes from interaction, source inspection or a static design.

Keep the review focused on behavioral differences that affect the requested scope. Include unresolved checks when they could change a verdict.
