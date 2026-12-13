# Defect Log — PSVS Informal Requirements (S1–S12)

| Defect ID | Req ID | Category | Description | Evidence | Severity | Suggested Fix | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **DEF-01** | S2, S3 | Redundancy | S2 states a vague capacity ("large number") redundant given S3's exact limits. | "hold a large number of boxes" vs. "at most 50,000... 20,000" | Low | Remove S2 and retain S3 as the sole capacity requirement. | Open |
| **DEF-02** | S4, S5 | Contradiction | S4 strictly restricts withdrawal to owning depositor, conflicting with S5 emergency release. | "only that depositor may withdraw it" vs. "release any box to any requesting party" | Critical | Add an explicit exception clause in S4: "except under a declared emergency (S5)." | Open |
| **DEF-03** | S7, S8 | Contradiction | S7 prohibits temp rising above $-18^{\circ}C$ ("never"), contradicting S8 allowing $0^{\circ}C$ during maintenance. | "shall never rise above $-18^{\circ}C$" vs. "may be warmed to $0^{\circ}C$" | Critical | Qualify S7: "outside of scheduled maintenance mode, chamber temp shall not exceed $-18^{\circ}C$." | Open |
| **DEF-04** | S6, S7 | Vagueness | S6 requires a "safe temperature" without defining a numeric range. | "stored at a safe temperature" | Medium | Replace S6 with a concrete range ($-20^{\circ}C$ to $-18^{\circ}C$ during normal operation). | Open |
| **DEF-05** | S1 | Incompleteness | Does not specify how depositor registration is verified or how rejected boxes are handled. | "only from registered depositors" | High | Specify validation against active depositor registry prior to box intake. | Open |
| **DEF-06** | S3 | Incompleteness | Specifies capacities only for Chambers 1–4; undefined if Chamber 5+ is added. | "Chambers 1-3... Chamber 4..." | Medium | Define a general chamber capacity mapping initialized per chamber. | Open |
| **DEF-07** | S4 | Incompleteness | Does not address ownership transfer if a registered institution merges or closes. | "belongs to exactly one depositor" | Medium | Define administrative ownership transfer rules or state ownership is immutable. | Open |
| **DEF-08** | S5 | Ambiguity | "Emergency" and "vault authority" are undefined, creating a security bypass risk. | "In an emergency, the vault authority may..." | High | Define formal emergency declaration criteria and specific authorized role(s). | Open |
| **DEF-09** | S8 | Incompleteness | Does not state whether seed boxes must be evacuated before warming a chamber to $0^{\circ}C$. | "During maintenance, a chamber may be warmed to $0^{\circ}C$" | Critical | Specify whether boxes must be moved or if $0^{\circ}C$ is permitted with boxes inside. | Open |
| **DEF-10** | S9 | Vagueness | "Low viability" and "promptly" lack quantitative thresholds. | "low viability shall be flagged promptly" | High | Define low viability (germination rate $< 85\%$) and flagging SLA (within 24 hours). | Open |
| **DEF-11** | S10 | Ambiguity | "Per year" is ambiguous between calendar year and rolling 12-month window. | "withdraw at most 20%... per year" | High | Specify "per calendar year (Jan 1 – Dec 31)" or "within any rolling 365-day period." | Open |
| **DEF-12** | S10 | Ambiguity | Unclear whether 20% is calculated on initial or current count, and how $< 5$ boxes round. | "at most 20% of its boxes of a species" | High | Define baseline count at start of year and floor rounding. | Open |
| **DEF-13** | S10, S5 | Infeasibility | Unclear if emergency releases under S5 count against the 20% annual quota in S10, potentially violating quota rules. | S10 quota rule vs. S5 emergency release | Medium | Explicitly state emergency releases are exempt from the 20% annual quota. | Open |
| **DEF-14** | S11 | Incompleteness | Does not specify who performs re-inspection, pass/fail criteria, or failed box handling. | "only after re-inspection" | High | Require documented quality certification before transitioning from withdrawn to stored. | Open |
| **DEF-15** | S12 | Non-verifiability | "Good audit trail" is subjective; omits required log attributes and retention period. | "keep a good audit trail of all actions" | High | Require immutable, timestamped logs recording actor, action, target, and outcome. | Open |
| **DEF-16** | S1–S12 | Untraceability | No requirement defines internal inter-chamber box transfer behavior (`MoveBox`). | Missing requirement across S1–S12 | Medium | Add an explicit requirement governing internal box moves and capacity checks. | Open |

---

## Summary Counts (Category × Severity)

| Category | Critical | High | Medium | Low | Total |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Ambiguity | 0 | 3 | 0 | 0 | **3** |
| Vagueness | 0 | 1 | 1 | 0 | **2** |
| Incompleteness | 1 | 2 | 2 | 0 | **5** |
| Contradiction | 2 | 0 | 0 | 0 | **2** |
| Non-verifiability | 0 | 1 | 0 | 0 | **1** |
| Redundancy | 0 | 0 | 0 | 1 | **1** |
| Infeasibility | 0 | 0 | 1 | 0 | **1** |
| Untraceability | 0 | 0 | 1 | 0 | **1** |
| **Total** | **3** | **7** | **5** | **1** | **16** |