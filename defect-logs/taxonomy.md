# Defect Taxonomy (PSVS Verification)

| Category | Definition | Example (from PSVS) |
| :--- | :--- | :--- |
| **1. Ambiguity** | A statement can be interpreted in two or more distinct ways by different readers. | **S10:** "per year" could mean a calendar year (Jan–Dec) or a rolling 365-day window. |
| **2. Vagueness** | Uses subjective, unquantified adjectives or adverbs lacking measurable thresholds. | **S2:** "a large number of boxes" has no numeric upper bound. |
| **3. Incompleteness** | Omits necessary conditions, edge cases, exceptions, or actor definitions. | **S5:** Does not define who constitutes the "vault authority" or what qualifies as an "emergency." |
| **4. Contradiction** | Two requirements state mutually incompatible rules or constraints. | **S4 vs. S5:** S4 states *only* the owning depositor may withdraw a box, while S5 allows releasing *any* box to *any* party. |
| **5. Non-verifiability** | Cannot be objectively tested or falsified due to lack of acceptance criteria. | **S12:** "a good audit trail" cannot be verified without specifying logged fields and retention rules. |
| **6. Redundancy** | Repeats information already covered or subsumed by another requirement. | **S2 vs. S3:** S2 ("large number") is redundant and superseded by exact numeric limits in S3. |
| **7. Infeasibility** | Technically impossible to satisfy given physical, operational, or logical constraints. | **S7 vs. S8:** Maintaining $\le -18^{\circ}C$ at all times ("never rise above") is physically impossible if warming to $0^{\circ}C$ is allowed. |
| **8. Untraceability** | Lacks a clear link to stakeholder goals, unique identifiers, or source rationale. | **S11:** States a re-inspection rule without defining the inspection standard or linking to quarantine procedures. |