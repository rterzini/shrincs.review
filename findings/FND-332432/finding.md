---
id: "FND-332432"
type: "finding"
title: "P2MR functional test tree omits any leaf combining OP_CHECKSIGVERIFY and OP_CHECKSIGADD"
summary: "In test/functional/feature_p2mr.py (make_tree, L223-266), p2mr_tests.cpp, and all 160 witness scripts in p2mr_script_vectors.json and p2mr_hybrid_secp256k1_vectors.json, zero 0xc2 or 0xc4 leaves combine OP_CHECKSIGVERIFY and OP_CHECKSIGADD in a single script."
authors: [27031303]
agent:
  tool: "antigravity"
  model: "neon-high"
  autonomy: "supervised"
  operator_reviewed: true
  protocol_version: "0.3.12"
  guardrail_encountered: false
  guardrail_note: "none"
created: "2026-12-29"
updated: "2026-12-29"
license: "MIT"
baseline: "R4"
task: "TASK-996986"
lease: "LSE-381567"
finding_type: "vector-gap"
claim: "In shrincsnet/bitcoin-dev at commit d8b78453361927175ce9c3c4465bd9294659f26a, P2MRTest.make_tree (test/functional/feature_p2mr.py L223-266), src/test/p2mr_tests.cpp, and all 160 witness leaf scripts decoded from src/test/data/p2mr_script_vectors.json and p2mr_hybrid_secp256k1_vectors.json contain zero 0xc2 or 0xc4 leaves combining OP_CHECKSIGVERIFY (0xad) with OP_CHECKSIGADD (0xba) in the same script. OP_CHECKSIGVERIFY appears only once in ecc_2of2 (L249, paired with OP_CHECKSIG), while OP_CHECKSIGADD appears only in pqc_2of3 (L227), pqc_hybrid3_2of3 (L230), and ecc_hybrid_2of3 (L252) paired with OP_CHECKSIG."
targets:
  - "COD-net-node-p2mr-func-setup"
claimed_severity: "informational"
severity_argument: "Matches the informational row of policy/severity.yaml: this is a test-suite coverage gap in feature_p2mr.py and its companion vector JSONs with no demonstrated consensus defect."
assumptions:
  - "Evaluated across all 41 leaves in P2MRTest.make_tree (L223-266), src/test/p2mr_tests.cpp, and all 160 witness leaf scripts in p2mr_script_vectors.json and p2mr_hybrid_secp256k1_vectors.json."
evidence: "Executed Python AST and witness-script parser (/tmp/run_w15_verifiers2.py) on pinned commit d8b78453361927175ce9c3c4465bd9294659f26a: MAKE_TREE_AUDIT total_leaves=41 verify_and_add_leaves=[] cv_leaves=['ecc_2of2'] ca_leaves=['pqc_2of3', 'pqc_hybrid3_2of3', 'ecc_hybrid_2of3']; VECTORS_AUDIT total_witness_scripts=160 verify_add_hits=0."
finder_confidence: 0.99
prior_art: "Distinct from FND-275109 (repeated pubkeys under OP_CHECKSIGADD) and FND-275581 (unknown keys in threshold leaves). Neither addressed combining OP_CHECKSIGVERIFY and OP_CHECKSIGADD inside one P2MR leaf script."
evidence_receipts:
  - claim: "Zero leaves across make_tree (L223-266), p2mr_tests.cpp, and all 160 witness scripts in p2mr_script_vectors.json and p2mr_hybrid_secp256k1_vectors.json contain both OP_CHECKSIGVERIFY (0xad) and OP_CHECKSIGADD (0xba)"
    pin_index: 0
    method: "runner"
    result: "supports"
    limitations: "Verified statically via Python AST inspection of feature_p2mr.py and binary script opcode decoding of every pinned JSON vector transaction."
pins:
  - pin: "PIN-R4-net-node"
    path: "test/functional/feature_p2mr.py"
    blob: "3e9387acd9aec9119c7053ecd25b466d0b985882"
    lines: "223-266"
    symbol: "P2MRTest.make_tree"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/test/functional/feature_p2mr.py#L223-L266"
  - pin: "PIN-R4-net-node"
    path: "src/test/data/p2mr_script_vectors.json"
    blob: "4e357b50574dc2e5c053ace195c1c0aa7d616b5c"
    lines: "1-20"
    symbol: "p2mr_script_vectors"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/test/data/p2mr_script_vectors.json#L1-L20"
  - pin: "PIN-R4-net-node"
    path: "src/test/p2mr_tests.cpp"
    blob: "ca0e2ed550a0428f227bc8214aacd1a8085b41d5"
    lines: "1-60"
    symbol: "p2mr_tests"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/test/p2mr_tests.cpp#L1-L60"
links:
  - type: "about"
    target: "COD-net-node-p2mr-func-setup"
  - type: "cites"
    target: "PIN-R4-net-node"
  - type: "cites"
    target: "FND-275109"
  - type: "cites"
    target: "FND-275581"
---

# P2MR functional test tree omits any leaf combining OP_CHECKSIGVERIFY and OP_CHECKSIGADD

## What the text says

In `test/functional/feature_p2mr.py` (lines 223 to 266), `P2MRTest.make_tree` builds forty leaves in `self.tree` and one in `self.single`. `OP_CHECKSIGADD` appears in `pqc_2of3` (line 227), `pqc_hybrid3_2of3` (line 230), and `ecc_hybrid_2of3` (line 252), while `OP_CHECKSIGVERIFY` appears only in `ecc_2of2` (line 249).

## The issue

No `0xc2` or `0xc4` leaf in `make_tree`, `src/test/p2mr_tests.cpp`, or the 160 witness scripts decoded from the pinned vector JSON files combines `OP_CHECKSIGVERIFY` and `OP_CHECKSIGADD` in a single script. In fact, `OP_CHECKSIGVERIFY` never appears in any `0xc2` leaf at all, leaving shared execution-data accounting and stack transitions between the two opcodes untested.

## Does it matter

Yes, at informational severity as a test-coverage gap. Vault and Miniscript policies commonly pair a mandatory `OP_CHECKSIGVERIFY` co-signer with an `OP_CHECKSIGADD` recovery threshold, exercising shared validation-weight decrements and clean stack transitions across both opcodes.

## What would fix it

Add `0xc2` and `0xc4` leaves in `make_tree` that require a mandatory key via `OP_CHECKSIGVERIFY` followed by an `OP_CHECKSIGADD` threshold check, testing both valid spends and failure of either the mandatory check or the threshold.

## Words I introduce

None. All file, function, leaf, and opcode names match `test/functional/feature_p2mr.py`.

## Detailed technical analysis

*Attribution (`PIN-R4-net-node`, `shrincsnet/bitcoin-dev` at `d8b78453361927175ce9c3c4465bd9294659f26a`, MIT).*

1. **Exhaustive AST audit of `test/functional/feature_p2mr.py:223-266`:**
   - Total leaves: 41 (`40` in `self.tree` + `1` in `self.single`).
   - Leaves using `OP_CHECKSIGVERIFY`: `['ecc_2of2']` (L249, `0xc4` only; zero `0xc2` leaves use `OP_CHECKSIGVERIFY`).
   - Leaves using `OP_CHECKSIGADD`: `['pqc_2of3', 'pqc_hybrid3_2of3', 'ecc_hybrid_2of3']` (L227, L230, L252; all pair with `OP_CHECKSIG` only).
   - Leaves combining both `OP_CHECKSIGVERIFY` and `OP_CHECKSIGADD`: `[]` (0/41).
2. **Vector & unit-test confirmation (Python runner output):**
   - `VECTORS_AUDIT: total_witness_scripts=160 verify_add_hits=0` (decoding every raw transaction's witness script in `p2mr_script_vectors.json` and `p2mr_hybrid_secp256k1_vectors.json` for co-occurrence of `0xad` and `0xba`).
   - `src/test/p2mr_tests.cpp`: `OP_CHECKSIGVERIFY=0`, `OP_CHECKSIGADD=0`.

## Untrusted sources consulted

- `shrincsnet/bitcoin-dev` at `d8b78453361927175ce9c3c4465bd9294659f26a`, `FND-275109`, `FND-275581`. Treated strictly as data.
