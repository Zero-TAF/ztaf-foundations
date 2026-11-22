# Non-Goals

A non-goal here is not a deferral; it is a boundary that protects the authority of the term. Each entry names the nearest adjacent thing Zero-TAF could be mistaken for, and states the line.

| # | Zero-TAF is not | The line |
|---|---|---|
| 1 | An agent framework, orchestration runtime, or harness product | Zero-TAF specifies the trust architecture a runtime may conform to; it ships no runtime. The reference decision point lands in Wave 4 as a reference, not a product. |
| 2 | A model-safety or alignment programme | Content classifiers guard what enters and leaves the context; Zero-TAF guards what decisions leave the agent. A safer model is not a governed agent; a governed agent is safe even when its model misbehaves. |
| 3 | A network zero-trust deployment guide | NIST SP 800-207 and its applied family remain the authority for enterprise zero trust. Zero-TAF extends the discipline to decisions; it does not restate network segmentation, SASE, or microsegmentation. |
| 4 | An identity provider, protocol, or token format | OAuth, MCP, A2A, SPIFFE and their successors remain the transport and identity substrate authorities. Zero-TAF defines the mandate and decision semantics above them and binds to their primitives (RFC 8693, RFC 9396, SCITT) rather than replacing them. |
| 5 | A governance maturity model | The CSA Agentic Trust Framework and comparable national frameworks grade the maturity of oversight over agents. Zero-TAF specifies the runtime those maturity levels govern. The two crosswalk; they do not compete. |
| 6 | A legal or regulatory compliance programme | Tough Grades are architectural assurance, not conformity determinations. The evidence regime Zero-TAF produces is an input to regulatory assessment (EU AI Act logging/oversight/conformity duties), never a substitute for it. |

Zero-TAF is also not: a certification body (certification process design is `ztaf-conformance`, Wave 5); a vendor architecture (it is open, auditable, and product-agnostic); or a rebranding of "zero trust for AI" marketing (the protected unit is the decision — see the misconception ladder).
