---
id: "FND-412776"
type: "finding"
title: "bip-schnorr-secp521r1 reference.py point_mul truncates k mod 2^521 and xsha256 omits length bounds"
summary: "In BitcoinWaystone/bips bip-schnorr-secp521r1/reference.py:58-64 and 153-158, point_mul hardcodes range(521) returning None for 2**521 * G, and xsha256 omits the spec 1 <= length <= 2^37 bounds check."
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
task: "TASK-1006964"
lease: "LSE-469948"
finding_type: "impl-bug"
claimed_severity: "low"
severity_argument: "Matches the low row of policy/severity.yaml: concrete implementation defects and spec discrepancies in the normative BIP Python reference implementation (point_mul silent scalar truncation mod 2^521 and xsha256 missing output-length bounds)."
claim: "In BitcoinWaystone/bips at 4e6529a7e412a38498730c7822c78ea8332fe367, bip-schnorr-secp521r1/reference.py:58-64 implements point_mul(P, k) with a hardcoded 521-bit loop (for i in range(521):), silently computing (k mod 2^521) * P instead of k * P for k >= 2^521 (returning None for point_mul(G, 2**521) even though 2^521 * G is a valid non-infinite point). Additionally, xsha256 (L153-158) omits the spec bound 1 <= l <= 2^37 (bip-schnorr-secp521r1.md:90), silently returning b\"\" for length <= 0."
assumptions: "Pinned BitcoinWaystone/bips commit and standard host Python 3 / Lean 4 toolchain."
evidence: "Standalone PoC executed with exit code 0 against the pinned commit; verbatim output included below."
finder_confidence: 0.95
prior_art: "Searched local findings/ and all shrincsnet/shrincs.review PRs for point_mul, range(521), and xsha256 (0 matches). Live MCP duplicate_check returned duplicate=false."
targets:
  - "SPC-waystone-pr3-python-ref"
  - "SPC-waystone-pr3-encodings-xsha256"
pins:
  - pin: "PIN-EXT-ext-waystone-pr3-secp521r1"
    path: "bip-schnorr-secp521r1/reference.py"
    blob: "f72163cf3874a793a030723451eb064e5e990e71"
    lines: "58-64"
    symbol: "point_mul"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/reference.py#L58-L64"
  - pin: "PIN-EXT-ext-waystone-pr3-secp521r1"
    path: "bip-schnorr-secp521r1/reference.py"
    blob: "f72163cf3874a793a030723451eb064e5e990e71"
    lines: "153-158"
    symbol: "xsha256"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/reference.py#L153-L158"
  - pin: "PIN-EXT-ext-waystone-pr3-secp521r1"
    path: "bip-schnorr-secp521r1.md"
    blob: "b80141c52cb872323be3912cfe3435a066ace341"
    lines: "88-90"
    symbol: "XSHA256"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1.md#L88-L90"
links:
  - type: "cites"
    target: "GRV-234575"
  - type: "cites"
    target: "GRV-220487"
  - type: "cites"
    target: "GRV-232792"
  - type: "cites"
    target: "GRV-229772"
  - type: "cites"
    target: "GRV-230846"
  - type: "about"
    target: "SPC-waystone-pr3-python-ref"
follow_ups:
  - title: "Does reference.py xsha256 also fail to check len(tag) <= 2^32 or tag encoding bounds?"
    question: "In bip-schnorr-secp521r1/reference.py lines 153-158, does xsha256 validate tag length or only msg length?"
    why: "Checks whether xsha256 in reference.py omits tag-length bounds alongside output-length bounds."
    targets: ["SPC-waystone-pr3-python-ref", "SPC-waystone-pr3-encodings-xsha256"]
  - title: "Does reference.py int_to_bytes silently wrap or raise OverflowError when x >= 256^n?"
    question: "In bip-schnorr-secp521r1/reference.py, how does int_to_bytes handle out-of-range integers compared to the mathematical specification in bip-schnorr-secp521r1.md?"
    why: "Identifies whether integer-to-byte serialization in reference.py shares any silent truncation bugs."
    targets: ["SPC-waystone-pr3-python-ref"]
---

## What the text says

In `bip-schnorr-secp521r1/reference.py`, `point_mul(P, k)` (lines 58 to 64) iterates `for i in range(521):` to test bits `(k >> i) & 1`, and `xsha256(tag, msg, length)` (lines 153 to 158) checks `len(msg) >= 2**32` without checking `length`. `bip-schnorr-secp521r1.md` (line 90) specifies output length `l` in `1..2^37`.

## The issue

First, `point_mul(P, k)` silently computes `(k mod 2^521) * P` whenever `k >= 2^521` or `k < 0`; in particular, `point_mul(G, 2**521)` returns `None` (point at infinity) even though `(2^521) * G` is a valid non-infinite affine point. Second, `xsha256(..., length=0)` and `length=-1` silently return `b''` instead of raising `ValueError`.

## Does it matter

Yes, at low severity. A reference implementation must accurately implement the specified mathematical operations and input preconditions rather than silently truncating scalars modulo `2^521` or accepting non-positive XOF output lengths.

## What would fix it

In `reference.py`, validate `k >= 0` and loop up to `k.bit_length()` (or reduce `k % n` when `k` is a scalar) in `point_mul`, and enforce `1 <= length <= 2**37` in `xsha256`.

## Words I introduce

None.

## Verification and PoC

Command:
```bash
python3 /tmp/poc_ws_pr3/poc_py_ref_bounds.py
```

Observed output (exit code 0):
```text
point_mul(G, 2**521) = None (truncated mod 2^521 -> 0*G)
actual (2**521)*G.x  = 0x33ffb964e05d5f6799... (non-infinite)
xsha256(..., length=0)  = b'' (expected ValueError per spec l in 1..2^37)
xsha256(..., length=-1) = b'' (expected ValueError per spec l in 1..2^37)
POC_2_PASS
```

## Prior art and deduplication

Searched local findings/ and all shrincsnet/shrincs.review PRs for point_mul, range(521), and xsha256 (0 matches). Live MCP duplicate_check returned duplicate=false.

## Untrusted sources consulted

- Primary source code pinned in `pins` only. Any prior finding or graveyard IDs referenced were treated strictly as data.
