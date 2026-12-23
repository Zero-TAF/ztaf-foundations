# ZT Glossary

The Zero-TAF concept glossary. Identifier scheme per ADR-ZTAF-0003: `ZT-0xx`, minted here, never reused, only retired. Definitions are definitional, not normative; normative clause text lands in `ztaf-spec` (Wave 2).

| ID | Concept | Definition |
|---|---|---|
| ZT-001 | Zero-trust agency | The operating condition in which no agent, tool, delegation, or action is implicitly trusted, and every decision is verified, bounded, and evidenced. |
| ZT-002 | Decision | The exercise of delegated decision rights by an agent; the protected unit of the framework. |
| ZT-003 | Delegated authority | The right to take a defined class of decisions, granted by a principal and bounded by mandate. |
| ZT-004 | Mandate | A cryptographically signed statement of decision rights: outcomes intended, constraints in force, escalation thresholds, validity, and grade required. |
| ZT-005 | Mandate chain | The ordered chain of mandates from an originator to the acting agent, each link attenuating the authority of the one above and verifiable against a public key. |
| ZT-006 | Attenuation | The property that a delegate's authority is strictly narrower than its delegator's, verifiable offline, and non-extendable by the delegate. |
| ZT-007 | Task identity | An agent identity minted for one task, bound to its mandate, and not persisting beyond it. |
| ZT-008 | Standing privilege | Any credential, permission, or authority persisting beyond the action or task it was issued for; prohibited under the framework. |
| ZT-009 | Decision point | The deterministic policy decision and enforcement point that sits outside the model context and that the agent cannot influence. |
| ZT-010 | Per-action enforcement | Evaluation of every proposed action against the mandate before execution, failing closed. |
| ZT-011 | Capability containment | The bounding of the agent's reachable capabilities — tools, data, egress, side effects — to the mandate's scope, independent of the model's behaviour. |
| ZT-012 | Oversight | The human and organisational supervision of agent decisions, exercised on decision cases, not on prompts. |
| ZT-013 | Evidence bundle | The decision case presented to an approver: context, matched rule, proposed action, options, and provenance. |
| ZT-014 | Decision record | The append-only, tamper-evident record of a decision: inputs, mandate hash, rule applied, decision, approver where relevant, and outcome. |
| ZT-015 | Independent evidence | Decision records verifiable by parties who do not trust the operator — anchored to an independent transparency service. |
| ZT-016 | Behavioural verification | Continuous comparison of an agent's decision behaviour against mandate and baseline: drift, off-mandate rate, barrier responses, canaries. |
| ZT-017 | Tough Grade | An assurance grade TG-0..TG-4 attached to a mandate or decision class, scored on the five risk axes (ADR-ZTAF-0005). |
| ZT-018 | Escalation | The transfer of a decision to a human at a defined threshold, carrying an evidence bundle. |
| ZT-019 | Vulnerability | A weakness in an agentic system, component, configuration, or interaction that can be exercised to compromise a security property. |
| ZT-020 | Exploit path | A coherent sequence of preconditions, interactions, and component relationships through which a vulnerability can produce a security effect. |
| ZT-021 | Agentic vulnerability assessment | An evidence-bearing assessment of a specific vulnerability or exploit path in an agentic system, preserving the external assessment method, source-native results, affected components, evidence sufficiency, mitigation state, and assessment currency. |
| ZT-022 | Affected-component identity | A stable reference to the specific agent, model, tool, extension, service, infrastructure element, version, or configuration within the assessed exploit path. |
| ZT-023 | Assessment currency | The supported period and conditions under which an assessment remains applicable to its identified components, source method, threat information, and mitigation state. |
| ZT-024 | Residual vulnerability exposure | The vulnerability exposure that remains after applicable mitigations have been applied and their effectiveness has been verified. |

## Five risk axes (grade scoring, inherited from the AOP programme's ADR-0006)

1. Reversibility — can the decision be undone?
2. Blast radius — how far does failure propagate?
3. Data sensitivity — what does the decision touch?
4. Regulatory exposure — what duties does it trigger?
5. Confidence in the observed evidence — how strong is the verification behind it?
