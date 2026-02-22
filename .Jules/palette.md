## 2026-02-19 - [CLI Onboarding Friction]
**Learning:** CLI setup wizards often ask for information the OS already provides (like username), creating unnecessary friction.
**Action:** Always check `std::env::var("USER")` or `USERNAME` before prompting for identity details.

## 2026-02-19 - [Global Developer Inclusivity]
**Learning:** Global inclusivity matters in defaults. A timezone list that skips major developer hubs (India, China, Australia) forces manual entry for millions of users and feels exclusive.
**Action:** When offering regional options, ensure coverage of major tech centers, not just US/EU.
