# Trace-to-narrative evaluation for agent ecosystems

Research concept assembled from Todd Kelsey's narrative-modeling and agent-governance research, December 2026. Proposal, not validated benchmark results.

## Objective

Transform an execution trace into an evidence-linked narrative explaining what occurred, which agent acted, the task and authority it was assigned, what observable decisions and outcomes resulted, and how those outcomes relate to individual and collective goals. The narrative should be an inspectable derivative of evidence, not a substitute for the trace or a claim to expose private model reasoning.

## Evaluation pipeline

1. Register explicit organizational objectives, assigned agent objectives, policy versions, and success conditions.
2. Capture structured events with agent/task identity, timestamps, tool actions and results, authorizations, errors, and evidence references.
3. Construct a chronological narrative and mark observational evidence separately from interpretation, uncertainty and missing information.
4. Compare outcomes against both organizational and individual goals; account for dependencies and legitimate refusal or escalation.
5. Generate an agent performance review identifying successes, goal conflicts, deviations, evidence gaps and recommendations for changes.
6. Test recommendations in controlled evaluations before changing permissions, prompts, tools or deployment configurations.

Example dimensions include task completion, correctness, contribution to collective success, policy conformance, justified escalation, resource cost, latency, reproducibility, calibrated uncertainty, unintended effects, and trace completeness. Define denominators and scoring rubrics before evaluation. Avoid optimizing a single aggregate metric where it could conceal serious safety failures.

## Governance analogues

| Human ecosystem | Functional AI equivalent |
|---|---|
| Job description and performance review | Agent charter, delegated scope, evidence-linked periodic evaluation |
| Management | Orchestration and bounded delegation |
| Law and regulation | Applicable real-world requirements translated into enforceable policy; virtual environment rules are subordinate to them |
| Compliance function | Policy checks, authorization gates and exception reporting |
| Internal and external audit | Independently administered evidence collection, sampling, verification and review |
| Appeals and oversight | Human or independently authorized review of disputed classifications; accountable decision owner |
| Records office | Retention policy, signed manifests and periodic non-rewritable archival snapshots |

Organizational and runtime operators should not have unilateral control over the audit evidence used to evaluate them. Separation of credentials, administrative domains and review authority is central. Periodically archive trace evidence, policy versions, model and tool identifiers, evaluation rubric versions, approvals and derived narratives to independently controlled write-once/read-many media or an equivalent independently verified immutable retention system. Hashes alone detect certain changes but do not prevent rewriting or prove authenticity; trusted time, signatures, retention enforcement and custody procedures are additional requirements. Sensitive records need purpose-specific access, retention, and lawful minimization before archival.

## Research design

Compare structured-only dashboards with evidence-linked narrative reviews on the same traces. Measure evaluator agreement, factual faithfulness, evidence coverage, time to identify deviations, false flags, ability to distinguish goal conflicts from failure, and usefulness of recommendations. Include adversarial traces, missing data and misleading narratives. Treat narrative fluency separately from accuracy, and preserve human review for consequential changes.

The approach extends the research concept [AI-Assisted Narrative Scenario Modeling with Concurrent Linear Algebra and Calculus](narrative-scenario-modeling.md). See also the [public essay on read-only robotics laws](../articles/making-the-three-laws-of-robotics-read-only.md) and [AI Agent Nation States](../articles/ai-agent-nation-states.md).
