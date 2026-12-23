# ztaf-foundations

The definition of the Zero-Trust Agent Framework: the founding paper, the three breaks from enterprise zero trust, the nine components, the ZT glossary, the non-goals, and the misconception ladder. What Zero-TAF is, and what it is not.

**Zero Tough.** *No agent, tool, delegation, or action is implicitly trusted. In agentic systems, the trust boundary is the decision.*

| Field | Value |
|---|---|
| Authority | Normative for the definition of Zero-TAF |
| Tier | T0 (foundations) |
| Wave | W1 |
| Version | 0.1.0 |
| Status | Active |
| Licence | MIT |

## What this repository owns

- `docs/founding-paper.md` — the founding paper: problem, claim, the three breaks, the nine components, claims discipline, realisation.
- `docs/zt-glossary.md` — the `ZT-0xx` concept glossary; the single source of Zero-TAF concept identifiers.
- `docs/vulnerability-assurance-boundary.md` — the boundary between external vulnerability severity assessment, Zero-TAF authority assurance, and operational assurance.
- `docs/non-goals.md` — the explicit boundaries that protect the authority of the term.
- `docs/misconception-ladder.md` — the near-neighbours Zero-TAF is mistaken for, each with its correction.

## What this repository does not own

- Programme governance — [ztaf-governance](https://github.com/Zero-TAF/ztaf-governance).
- Positioning against the landscape — [ztaf-landscape](https://github.com/Zero-TAF/ztaf-landscape).
- Adoption practice — [ztaf-adoption](https://github.com/Zero-TAF/ztaf-adoption).
- Normative clause text — `ztaf-spec` (Wave 2). Until it exists, nothing here is normative beyond definition.

## The parallel principle

The sibling procedure discipline states: *the procedure governs the agent, not the other way around.* This framework states its counterpart: **the mandate governs the decision, and no decision is implicitly trusted.** The two hold together: the procedure specifies what the agent must do; the mandate bounds what the agent may decide; the decision point verifies the second against the first, outside the model context.
