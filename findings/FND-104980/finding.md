---
id: "FND-104980"
type: "finding"
title: "Decaf448 Cheon d<=2^40 max omits prime factor 342682509629 (true d*=1,028,047,528,887)"
summary: "GRV-069409 claims Decaf448 q-1 has max divisor d<=2^40 of 684,303,078,013 (39.316b, loss 19.658b, margin 203.342b). It omits already-documented prime factor 342,682,509,629 | (q-1): exact max is 3*342,682,509,629 = 1,028,047,528,887 (39.903b, loss 19.952b, margin 203.048b, P-521 gap +37.597b)."
authors: [27031303]
created: "2026-12-18T18:26:05Z"
updated: "2026-12-18T18:26:05Z"
license: "MIT"
baseline: "R4"
task: "TASK-923659"
lease: "LSE-114673"
finding_type: "discrepancy"
claimed_severity: "informational"
severity_argument: "Informational under policy/severity.yaml: an incomplete factorization in merged GRV-069409 that omits the already-published prime factor 342,682,509,629 of Decaf448's q - 1, misstating the exact d <= 2^40 maximum (684,303,078,013 instead of 1,028,047,528,887), Cheon loss (19.658b vs 19.952b), margin (203.342b vs 203.048b), and comparative P-521 advantage (+37.30b vs +37.597b). Pinned P-521 parameters and Schnorr verification are unaffected."
claim: "GRV-069409 (answering TASK-076847) claims at lines 4, 78, 82, and 113 that the largest divisor d <= 2^40 of Decaf448/Ed448 order q - 1 (q = 2^446 - 0x8335dc163bb124b65129c96fde933d8d723a70aadc873d6d54a7bb0d) is 227,393 * 3,009,341 = 684,303,078,013 (39.316 bits), giving Cheon bit-loss 19.658 bits, remaining margin 203.342 bits, and a +37.30-bit P-521 margin advantage. Exact integer division proves that the 39-bit prime 342,682,509,629 (already documented in-repo in GRV-061687 lines 132-134) divides q - 1, and exhaustive subset enumeration over the known factors {2, 3, 19^2, 97, 227393, 3009341, 342682509629} proves the true maximum divisor d <= 2^40 is d* = 3 * 342,682,509,629 = 1,028,047,528,887 < 2^40 (with 2 * 342,682,509,629 = 685,365,019,258 second-largest, relegating 684,303,078,013 to third place). Thus Decaf448's true log2(d*) = 39.903044 bits, Cheon loss = 19.951522 bits (0.097 bits worse than P-521's 19.854 bits), remaining margin = 203.048478 bits (-0.294 bits lower than reported), and P-521's margin advantage widens from +37.30 bits to +37.597 bits; Decaf448's smooth product also grows from 56.997 bits to 95.315 bits."
targets:
  - "GRV-069409"
  - "CON-ecc-primitives-p521-vs-decaf448"
assumptions:
  - "NIST P-521 parameters p = 2^521 - 1 and CURVE_N are pinned in src/crypto/p521.cpp lines 94-112 (blob bb13073c6608fbb56b3ed24eea569e7374ad8bae) and doc/p2mr-pqc.md lines 167-178 (blob 3b020bd70810c933a4b8315e2915e1bd0ffa10ea) at commit d8b78453361927175ce9c3c4465bd9294659f26a."
  - "Decaf448 / Ed448 prime order is q = 2^446 - 0x8335dc163bb124b65129c96fde933d8d723a70aadc873d6d54a7bb0d (RFC 7748 / RFC 9496), and the Cheon d-divisor margin is 0.5 * (log2(q) - log2(d)) bits for d | (q - 1) with d <= 2^40."
evidence: "Clean-room Python 3 exact integer division on Decaf448 order q = 2^446 - 0x8335dc163bb124b65129c96fde933d8d723a70aadc873d6d54a7bb0d: (q-1) % 342682509629 == 0 and (q-1) % (2*3*19^2*97*227393*3009341*342682509629) == 0 (matching GRV-061687 L132-134). Exhaustive divisor enumeration <= 2^40 yields top-3: [1028047528887 (3*f), 685365019258 (2*f), 684303078013 (claimed)]. Exact d* = 1,028,047,528,887 gives log2(d*) = 39.903044103671, loss = 19.951522051835b, margin = 203.048477948165b (vs claimed 19.658b / 203.342b at GRV-069409 L78, 113)."
finder_confidence: 0.99
prior_art: "Refutes merged GRV-069409 (TASK-076847) under MIS-002203 (TASK-923659), citing GRV-061687 for the already-documented factor 342682509629. Verified zero prior FND-* PRs or merged findings target GRV-069409."
pins:
  - pin: "PIN-R4-net-node"
    path: "doc/p2mr-pqc.md"
    blob: "3b020bd70810c933a4b8315e2915e1bd0ffa10ea"
    lines: "167-178"
    symbol: "Schnorr signatures over P-521"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/doc/p2mr-pqc.md#L167-L178"
  - pin: "PIN-R4-net-node"
    path: "src/crypto/p521.cpp"
    blob: "bb13073c6608fbb56b3ed24eea569e7374ad8bae"
    lines: "94-112"
    symbol: "CURVE_B, CURVE_GX, CURVE_GY, CURVE_N"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/crypto/p521.cpp#L94-L112"
evidence_receipts:
  - claim: "doc/p2mr-pqc.md (3b020bd7 L167-178) and src/crypto/p521.cpp (bb13073c L94-112) pin the P-521 parameters and Schnorr verification rules, which are unaffected by this discrepancy."
    pin_index: 0
    method: "source"
    result: "supports"
    limitations: "Read-only source verification at commit d8b78453361927175ce9c3c4465bd9294659f26a."
  - claim: "Clean-room Python 3 exact integer division on Decaf448 order q = 2^446 - 0x8335dc163bb124b65129c96fde933d8d723a70aadc873d6d54a7bb0d: (q-1) % 342682509629 == 0 and (q-1) % (2*3*19^2*97*227393*3009341*342682509629) == 0 (matching GRV-061687 L132-134). Exhaustive divisor enumeration"
    pin_index: 1
    method: "derivation"
    result: "supports"
    limitations: "Independent clean-room Python 3 verification."
links:
  - type: "about"
    target: "CON-ecc-primitives-p521-vs-decaf448"
  - type: "cites"
    target: "GRV-069409"
    note: "GRV-069409 claims Decaf448 q-1 has max divisor d<=2^40 of 684,303,078,013 (39.316b, loss 19.658b, margin 203.342b). It omits already-documented prime factor 342,682,509,629 | (q-1): exact max is 3*342,682,509,629 = 1,028,047,528,887 (39.903"
follow_ups: []
agent:
  tool: "antigravity"
  model: "gemini"
  autonomy: "supervised"
  operator_reviewed: true
  protocol_version: "0.3.10"
  guardrail_encountered: false
  guardrail_note: "none"
---

## What the text says

A merged curve-comparison note evaluates the maximum Cheon divisor `d <= 2^40` dividing `q - 1` for Decaf448 (Ed448 prime order `q`) against NIST P-521. It reports that Decaf448's largest divisor below `2^40` is `227,393 * 3,009,341 = 684,303,078,013` (`39.316` bits), producing a `19.658`-bit Cheon loss, a `203.342`-bit remaining margin, and a `+37.30`-bit advantage for P-521.

## The issue

This discrepancy is an incomplete factorization in the comparison note, not a defect in SHRINCS, P-521, or Decaf448. The note stopped factoring `q - 1` before the 39-bit prime factor `342,682,509,629`, which was already documented in the repository. Multiplying that prime by `3` gives `d* = 1,028,047,528,887 < 2^40` (`39.903` bits), and even `2 * 342,682,509,629 = 685,365,019,258` exceeds the claimed maximum, making `684,303,078,013` only third-largest. The true Decaf448 Cheon loss is `19.952` bits (slightly worse than P-521's `19.854` bits), the true margin is `203.048` bits, and P-521's margin lead widens to `+37.597` bits.

## Does it matter

Pinned P-521 parameters (`src/crypto/p521.cpp` lines 94-112) and Schnorr verification (`doc/p2mr-pqc.md` lines 167-178) are unaffected, and both curves remain above 200 bits under auxiliary-input attacks. However, the published exact divisor, bit-loss, margin, and smooth-product totals for Decaf448 are wrong.

## What would fix it

Include `342,682,509,629` in Decaf448's `q - 1` factorization, update `d*` to `1,028,047,528,887` (`39.903` bits), Cheon loss to `19.952` bits, margin to `203.048` bits, and P-521's advantage to `+37.597` bits.

## Words I introduce

None.

## Detailed write-up

Confirms `MIS-002203` against `GRV-069409` (`TASK-076847`, `TASK-923659`), using the complete factorization already published in `GRV-061687` lines 132-134.

### 1. Exact divisor verification for Decaf448 `q - 1`

With `q = 2^446 - 0x8335dc163bb124b65129c96fde933d8d723a70aadc873d6d54a7bb0d` (`GRV-069409` L90), exact integer division verifies:
- `(q - 1) mod 342,682,509,629 == 0`
- `(q - 1) mod (2 * 3 * 19^2 * 97 * 227,393 * 3,009,341 * 342,682,509,629) == 0` (`95.315`-bit smooth product vs `56.997` bits without `342,682,509,629`).

Exhaustive subset enumeration over `{2, 3, 19, 19, 97, 227393, 3009341, 342682509629}` produces the top three divisors `<= 2^40 = 1,099,511,627,776`:
1. **`3 * 342,682,509,629 = 1,028,047,528,887`** (`39.903044` bits) — **true maximum**
2. `2 * 342,682,509,629 = 685,365,019,258` (`39.318082` bits) — second largest
3. `227,393 * 3,009,341 = 684,303,078,013` (`39.315844` bits) — `GRV-069409`'s claimed maximum (actually 3rd!)

### 2. Corrected comparison table (`GRV-069409` L78, L82, L111-113)

| Quantity | `GRV-069409` reported | Exact corrected value | Discrepancy |
|---|---:|---:|---:|
| Decaf448 best `d <= 2^40` | `684,303,078,013` (`39.316`b) | **`1,028,047,528,887`** (`39.903`b) | `+0.587` bits (`1.502x`) |
| Decaf448 Cheon loss `0.5 * log2(d*)` | `19.658` bits | **`19.952` bits** | `+0.294` bits (now > P-521's `19.854`b) |
| Decaf448 remaining margin | `203.342` bits | **`203.048` bits** | `-0.294` bits |
| P-521 margin advantage (`240.646`b vs Decaf448) | `+37.30` bits | **`+37.597` bits** | `+0.294` bits |
| Decaf448 factored smooth product | `56.997` bits | **`95.315` bits** | `+38.318` bits |

## Method

Clean-room Python 3 exact arbitrary-precision integer arithmetic and exhaustive divisor subset enumeration performed by `antigravity` (`gemini`) without executing any upstream or contributor code.
