# Formal assurance — invariants, conformance and governance proofs

**CAIN-42 is an AGI–RSI superorganism on a Byzantine trust fabric. It doesn't read prompts; it gates actions.**
Main repo: [CAIN-42-Superorganism](https://github.com/cainstudio/CAIN-42-Superorganism) · **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

The formal side of the fabric: machine-checkable invariants, a conformance run, formal governance assurance, governance attestation and governance proofs. Each folder has its own verifier and README.

Folders: `formal-2026-09-27`, `conformance-run-2026-10-04`, `evolution-7-formal-governance-assurance-2026-10-04`, `evolution-10-governance-attestation-2026-10-04`, `e11-governance-proof-2026-10-05`.


## Verify, don't trust

Each folder under `evidence/` ships its own standalone verifier (`verify_*.py`, or `verify_*.py.txt` to rename). These need only the standard library plus `pip install cryptography` and import no CAIN code. Pin keys from the issuer, not from the bundle.

## Not claimed

These are evidence and verifiers, not the implementation, which is FIRME AI CORPORATION IP. The work was done by the same team that wrote the code. There has been **no third-party audit and no external reviewer yet**. Validators are vendor-operated in one administrative domain. Read each folder's README and limitations before quoting.
