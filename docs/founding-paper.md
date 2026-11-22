# The Zero-Trust Agent Framework — Founding Paper

**Version 0.1.0 — 2026-11-22. Status: definitional (pre-normative). Normative clause text lands in `ztaf-spec` (Wave 2).**

**Zero Tough.** No agent, tool, delegation, or action is implicitly trusted.

---

## 1. Purpose

Multi-agent rollout has outpaced every control model built for it. Organisations, enterprises, and governments are asked to trust fleets of agents that act — not answer. The existing corpus covers the territory in fragments: governance maturity models grade oversight; threat catalogues enumerate risks; protocols harden channels; attestation standards prove controls ran; products enforce traffic. What none of them provides is a single runtime architecture that binds **the authority a decision carries**, **the evidence it leaves**, and **the assurance grade it deserves** — for the agent that is acting, at the moment it acts.

The Zero-Trust Agent Framework (Zero-TAF) is that architecture and assurance model. Its record of what exists, what was verified, and what remains open is maintained claim-by-claim in [ztaf-landscape](https://github.com/Zero-TAF/ztaf-landscape).

## 2. The claim

> **In agentic systems, the trust boundary is the decision.**

Every agent action is the exercise of delegated decision rights. Access control asks "may this principal touch this resource?" — a question about channels. Agentic trust asks "under what authority was this decision taken, how was it bounded, and can a third party verify both afterwards?" — a question about legitimacy.

## 3. The three breaks from enterprise zero trust

Enterprise zero trust (NIST SP 800-207 and its applied family) protects access to resources per session under dynamic policy. Agentic systems break its frame in three places:

**Break 1 — The protected unit moves from access to decision.**
Agents do not request resources; they exercise delegated authority to take decisions. The unit of protection is the decision: its authority, its bounds, its evidence.

**Break 2 — Agent identity is minted per task and delegated down a chain of signed mandates.**
A stable principal with a stable perimeter is precisely the standing authority agentic systems must not have. Identity exists for the duration and scope of a task, derived by attenuation from a human or organisational originator, each link cryptographically verifiable.

**Break 3 — The decision point sits outside the model context, not merely outside the network.**
A network PEP satisfies enterprise zero trust and none of agentic trust. An enforcement point that reads the context window — or that the model can reason about, prompt, or narrate — is inside the trust boundary, not outside it. The decision point must be architecturally separated from the reasoning that proposes the action. (NIST's 2026 tenets assert this separation as tenet 7; Zero-TAF's contribution is the architecture that realises it.)

## 4. The nine components

| # | Component | Definition (sketch) |
|---|---|---|
| C1 | Agent identity | A verifiable identity for the acting agent, minted per task — not a durable instance principal carrying standing authority. |
| C2 | Delegation chain with signed mandate | Authority originates with a human or organisational principal and reaches the acting agent through a chain of cryptographically signed, attenuating mandates bound to intended outcomes and constraints. |
| C3 | Zero standing privilege | No credential, permission, or authority persists beyond the action or task it was issued for; credentials are issued after authorisation, never before. |
| C4 | Decision point outside the model | A deterministic policy decision point and enforcement point, architecturally separated from the model's reasoning, which the agent cannot influence. |
| C5 | Per-action enforcement | Every action is evaluated against the mandate before execution; enforcement fails closed. |
| C6 | Capability containment | The agent's reachable capabilities — tools, data, egress, side effects — are contained to the mandate's scope, independent of what the model was persuaded to attempt. |
| C7 | Oversight with usable evidence | Escalations and approvals present a decision case — context, matched rule, proposed action, options — not a prompt. Human oversight rules on cases, not on mysteries. |
| C8 | Behavioural verification | Continuous comparison of the agent's decision behaviour against mandate and baseline: drift, off-mandate rate, barrier responses, canaries. |
| C9 | Independent append-only evidence | Decisions are recorded as tamper-evident, append-only records verifiable by parties who do not trust the operator — bound to the mandate hash that authorised them. |

These nine are one architecture, not a checklist: C1–C2 establish legitimacy; C3–C6 bound it at runtime; C7–C9 make it accountable. Removing any one re-opens the boundary the others close.

## 5. What Zero-TAF claims, and what it cites

Zero-TAF **agrees with and cites** the assertion layers: NIST's ten agent-identity design tenets (2026-10-27) — this framework is the runtime binding behind them, and claims nothing the tenets assert; NIST SP 800-207 — the zero-trust discipline this framework extends; OWASP's Agentic Top 10 and MITRE ATLAS — the threat vocabulary; CSA's Agentic Trust Framework — the governance maturity layer that governs agents operating under this runtime; OVERT and Proof-of-Control — the attestation layer this framework's evidence can feed; IETF's OAuth token-exchange family and SCITT — transport and transparency substrates; ISO/IEC 42001 and the EU AI Act — the management and regulatory altitude.

The **residual claims** — what verification found unclaimed anywhere as of 2026-11-22 — are:

1. Mandates as first-class signed artifacts: per-task minted identity, offline-verifiable attenuation, action-level binding.
2. Capability containment as a named construct of the architecture.
3. The binding itself: per-decision authority + evidence + assurance grade operationalised together at runtime.
4. A graded assurance scheme for delegated decisions — the Tough Grades (ADR-ZTAF-0005).

## 6. Realisation

Zero-TAF is portable: any harness, gateway, or runtime may conform to it. Its first realisation is the **Agentic Operating Procedure (AOP)** programme, which profiles Zero-TAF: its authority check runs outside the model context (SEC-1, SEC-2), its credentials are issued after approval and scoped per action class (SEC-3), its enforcement fails closed (SEC-5), its case record is append-only and tamper-evident (SEC-8), and its decision-rights ladder over five risk axes (ADR-0006) seeds the Tough Grades. The relationship is recorded in ADR-ZTAF-0006 and, on the AOP side, by CR-038 in the [AOP governance repository](https://github.com/agentic-operating-procedure/aop-governance). Organisations practice the framework through the adoption methodology in [ztaf-adoption](https://github.com/Zero-TAF/ztaf-adoption).

## 7. Status

Definitional, pre-normative. The founding decisions (ADR-ZTAF-0001..0007) are **Accepted** in [ztaf-governance](https://github.com/Zero-TAF/ztaf-governance), with the AOP profile relationship recorded by CR-038 in the AOP programme. Normative clause text, the mandate format, the decision record, and grade semantics land in `ztaf-spec` and `ztaf-mandate` (Waves 2–3), each gated by a change request. Nothing in this paper should be cited as a conformance requirement.
