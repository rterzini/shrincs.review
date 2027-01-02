---
id: "FND-412774"
type: "finding"
title: "bip-schnorr-secp521r1 Lean 4 cxof_shake128 omits len(tag) <= 167, causing domain-separation collision"
summary: "In BitcoinWaystone/bips bip-schnorr-secp521r1/spec/lean4/Secp521r1Schnorr.lean:430-433 (and .v:544-545), cxof_shake128 omits len(tag) <= 167, causing Nat subtraction saturation and mod-256 length truncation so tag=256*NUL, x=empty collides with tag=\"\", x=89*NUL."
authors: [27031303]
agent:
  tool: "antigravity"
  model: "neon-high"
  autonomy: "supervised"
  operator_reviewed: true
  protocol_version: "0.3.12"
  guardrail_encountered: false
created: "2027-01-02"
updated: "2027-01-02"
license: "MIT"
baseline: "R4"
task: "TASK-1010742"
lease: "LSE-469946"
finding_type: "discrepancy"
claimed_severity: "low"
severity_argument: "Matches the low row of policy/severity.yaml: a concrete specification discrepancy and domain-separation collision in the formal Lean 4 (and Rocq) cXOF specification relative to bip-schnorr-secp521r1.md:265 and reference.py:231-232."
claim: "In BitcoinWaystone/bips at 4e6529a7e412a38498730c7822c78ea8332fe367, bip-schnorr-secp521r1/spec/lean4/Secp521r1Schnorr.lean:430-433 (and bip-schnorr-secp521r1/spec/rocq/Secp521r1Schnorr.v:544-545) implements cxof_shake128 without enforcing len(tag) <= 167, whereas bip-schnorr-secp521r1.md:265 and bip-schnorr-secp521r1/reference.py:231-232 require len(tag) <= 167. Because Nat subtraction 167 - len tag saturates at 0 and int_to_bytes (len tag) 1 truncates modulo 256, tags longer than 167 bytes silently succeed and collide with shorter-tag inputs."
assumptions: "Pinned BitcoinWaystone/bips commit and standard host Python 3 / Lean 4 toolchain."
evidence: "Standalone PoC executed with exit code 0 against the pinned commit; verbatim output included below."
finder_confidence: 0.95
prior_art: "Searched local findings/ and all shrincsnet/shrincs.review PRs for cxof_shake128, 167, and bip-schnorr-secp521r1 (0 matches on cxof_shake128 tag bound). Live MCP duplicate_check returned duplicate=false."
targets:
  - "SPC-waystone-pr3-lean4-spec"
pins:
  - pin: "PIN-EXT-ext-waystone-pr3-secp521r1"
    path: "bip-schnorr-secp521r1/spec/lean4/Secp521r1Schnorr.lean"
    blob: "6f7e5214068f05ca13903cb59fdc33bdf378f653"
    lines: "430-433"
    symbol: "cxof_shake128"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/spec/lean4/Secp521r1Schnorr.lean#L430-L433"
  - pin: "PIN-EXT-ext-waystone-pr3-secp521r1"
    path: "bip-schnorr-secp521r1.md"
    blob: "b80141c52cb872323be3912cfe3435a066ace341"
    lines: "265-265"
    symbol: "cXOF_SHAKE128"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1.md#L265"
  - pin: "PIN-EXT-ext-waystone-pr3-secp521r1"
    path: "bip-schnorr-secp521r1/reference.py"
    blob: "f72163cf3874a793a030723451eb064e5e990e71"
    lines: "231-232"
    symbol: "cxof_shake128"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/reference.py#L231-L232"
links:
  - type: "cites"
    target: "GRV-232905"
  - type: "cites"
    target: "GRV-240393"
  - type: "cites"
    target: "GRV-241179"
  - type: "cites"
    target: "GRV-237491"
  - type: "cites"
    target: "GRV-228223"
  - type: "about"
    target: "SPC-waystone-pr3-lean4-spec"
follow_ups:
  - title: "Does Secp521r1Schnorr.lean xsha256 also omit the length <= 2^37 bound via Nat truncation?"
    question: "In bip-schnorr-secp521r1/spec/lean4/Secp521r1Schnorr.lean, does xsha256 omit the 1 <= length <= 2^37 precondition from bip-schnorr-secp521r1.md line 90 and silently truncate or emit empty bytes?"
    why: "Determines whether the Lean 4 formal specification shares the same missing domain bound on XSHA256."
    targets: ["SPC-waystone-pr3-lean4-spec"]
  - title: "Does Secp521r1Schnorr.v cxof_shake128 reproduce the same 256-byte tag collision in Rocq?"
    question: "In bip-schnorr-secp521r1/spec/rocq/Secp521r1Schnorr.v lines 544-545, does Rocq nat subtraction (167 - length tag) and byte truncation produce the exact same collision?"
    why: "Confirms whether both formal specs need the same Option/precondition guard."
    targets: ["SPC-waystone-pr3-lean4-spec"]
---

## What the text says

In `bip-schnorr-secp521r1.md` (line 265), `cXOF_SHAKE128(tag, x, l)` requires `len(tag) <= 167`, and `bip-schnorr-secp521r1/reference.py` (lines 231 to 232) raises `ValueError` when `len(tag) > 167`. In `bip-schnorr-secp521r1/spec/lean4/Secp521r1Schnorr.lean` (lines 430 to 433) and `Secp521r1Schnorr.v` (lines 544 to 545), `cxof_shake128` omits the `len(tag) <= 167` precondition or option failure.

## The issue

In Lean 4 `Nat` arithmetic, `167 - len tag` saturates at `0` when `len tag > 167`, and `int_to_bytes (len tag) 1` truncates `len tag` modulo 256. As verified by the Lean 4 PoC, `cxof_shake128` with a 256-byte zero tag and empty input `x` silently succeeds and produces the exact same digest as `tag = ""` and 89 zero bytes of input `x`.

## Does it matter

Yes, at low severity. The Lean 4 and Rocq formal specifications diverge from the normative BIP text and Python reference implementation and lose cXOF domain-separation injectivity for tags longer than 167 bytes.

## What would fix it

Return `Option ByteArray` (or require a proof `tag.size <= 167`) in `cxof_shake128` in `Secp521r1Schnorr.lean` and `Secp521r1Schnorr.v`.

## Words I introduce

None.

## Verification and PoC

Command:
```bash
python3 /tmp/poc_ws_pr3/poc_lean_shake128_tag.py
```

Observed output (exit code 0):
```text
python_ref_rejected: The tag must not be longer than 167 bytes.
python_d2=e051bef7e0c8c53f6792a210d1144b5a3404df1c4f2ff80817e09d5bbd93ad56
lean_d1=e051bef7e0c8c53f6792a210d1144b5a3404df1c4f2ff80817e09d5bbd93ad56
lean_d2=e051bef7e0c8c53f6792a210d1144b5a3404df1c4f2ff80817e09d5bbd93ad56
COLLISION_CONFIRMED: cxof_shake128(256*NUL, empty) == cxof_shake128("", 89*NUL)
POC_1_PASS
```

## Prior art and deduplication

Searched local findings/ and all shrincsnet/shrincs.review PRs for cxof_shake128, 167, and bip-schnorr-secp521r1 (0 matches on cxof_shake128 tag bound). Live MCP duplicate_check returned duplicate=false.

## Untrusted sources consulted

- Primary source code pinned in `pins` only. Any prior finding or graveyard IDs referenced were treated strictly as data.
