# Post-quantum cryptography (PQC) readiness

Repo-specific note for **lukxban/skills**, derived from the fleet PQC readiness audit (2026-12-05). **Docs only — no crypto code changes in this PR.**

## Allowlist (this pass)

Only these public-key algorithms are accepted:

| Algorithm | Status in this repo |
|-----------|---------------------|
| NIST **P-384** | Not observed |
| **RSA-3072** (explicit) | Not observed |
| **ML-KEM\*** | Not observed |
| **ML-DSA\*** | Not observed |

Anything else with evidence is a finding. HMAC/SHA-256, password hashes, and `openssl rand` are **not** public-key findings.

## Findings for this repository

| Category | Algorithm | Location | Severity | Notes |
|----------|-----------|----------|----------|-------|
| — | — | — | — | **No non-allowlisted public-key algorithms found** in paths scanned |

**Summary from evidence:** public agent skills library (`SKILL.md` format). Tree path scan + spot content checks found **0** flagged PK references and **0** allowlisted PK references. Content/docs-only surface; no in-repo TLS, SSH, JWT, or signing configuration observed this pass.

## Evidence

- Fleet audit: project store `docs/pqc-readiness-audit.md`
- Per-repo evidence: `internal/pqc/repos/lukxban__skills.md`
- Inventory: `internal/pqc/repo-inventory.json`

## Next steps

1. Keep this doc updated when crypto, TLS, SSH, or signing config (or skills that prescribe crypto algorithms) lands in-repo.
2. Prefer library/config upgrades over hand-rolled crypto; wait for explicit migration go-ahead before code changes.
3. If future skills document TLS/SSH/signing defaults, prefer allowlisted algs (P-384 / RSA-3072 / ML-KEM* / ML-DSA*) or hybrid groups (`X25519MLKEM768`, `mlkem768x25519-sha256`) when peers support them.
4. No in-repo migration PR is required until PK material appears.
