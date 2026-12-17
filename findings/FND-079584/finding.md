---
id: "FND-079584"
type: "finding"
title: "schnorr448_musig2_partial_verify accepts non-member public keys absent from keyAgg without warning"
summary: "In BP-WG/schnorr448 at 96710ea2, partialVerify and schnorr448_musig2_partial_verify never check that pk belongs to the session's keyAgg signer list, accepting partial signatures forged under any non-member keypair as SCHNORR448_OK, with no caller-contract warning in headers or docs."
authors: [27031303]
agent:
  tool: "antigravity"
  model: "claude"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.10"
  guardrail_encountered: false
created: "2026-12-17"
updated: "2026-12-17"
license: "MIT"
baseline: "R4"
task: "TASK-047766"
lease: "LSE-084972"
finding_type: "discrepancy"
claimed_severity: "low"
severity_argument: >-
  Matches the low row of policy/severity.yaml: an API and documentation
  discrepancy against BIP-0327 PartialSigVerify that weakens identifiable-abort
  guarantees if callers rely on schnorr448_musig2_partial_verify alone. Because
  KeyAggContext stores only pk_list_hash and second_pk (not the signer list),
  partialVerifyPtr computes keyAggCoeff for any canonical non-identity pk and
  returns SCHNORR448_OK for a matching partial signature even when pk was never
  part of keyAgg, while neither include/schnorr448.h nor src/musig2.zig warns
  callers to enforce signer-list membership externally.
claim: >-
  In BP-WG/schnorr448 at 96710ea251eceb396934b4457f611421f7b0b9f8,
  musig2.partialVerify (src/musig2.zig L541-548), raw.partialVerifyPtr
  (src/musig2.zig L1062-1075), and schnorr448_musig2_partial_verify
  (src/c_api.zig L734-750; include/schnorr448.h L571-590) do not verify that
  pk belongs to the pubkeys list passed to keyAgg. Unlike BIP-0327
  PartialSigVerify (which binds verification to pks[i]) and unlike the library's
  own deterministicSign (src/musig2.zig L615-624, pubkeyInList), partialVerify
  evaluates keyAggCoeff(&session.keyagg_ctx, pk) for any canonical non-identity
  pk and returns SCHNORR448_OK when s * G == (R1 + b * R2) + (e * a) * P holds,
  with no warning in include/schnorr448.h or src/musig2.zig that callers must
  independently verify signer membership.
targets:
  - "COD-ext-schnorr448-c-api"
  - "IMP-ext-schnorr448"
pins:
  - pin: "PIN-EXT-ext-schnorr448"
    path: "src/musig2.zig"
    blob: "1969a40bf1f0720fbd18d5e12cb7206264332dbc"
    lines: "1062-1075"
    symbol: "raw.partialVerifyPtr"
    permalink: "https://github.com/BP-WG/schnorr448/blob/96710ea251eceb396934b4457f611421f7b0b9f8/src/musig2.zig#L1062-L1075"
  - pin: "PIN-EXT-ext-schnorr448"
    path: "src/c_api.zig"
    blob: "a0243f05045593318e11b63919b7326aa06f97f0"
    lines: "734-750"
    symbol: "schnorr448_musig2_partial_verify"
    permalink: "https://github.com/BP-WG/schnorr448/blob/96710ea251eceb396934b4457f611421f7b0b9f8/src/c_api.zig#L734-L750"
  - pin: "PIN-EXT-ext-schnorr448"
    path: "include/schnorr448.h"
    blob: "56882da8c8b8f608b5ac078170f5919a707eefa6"
    lines: "571-590"
    symbol: "schnorr448_musig2_partial_verify"
    permalink: "https://github.com/BP-WG/schnorr448/blob/96710ea251eceb396934b4457f611421f7b0b9f8/include/schnorr448.h#L571-L590"
  - pin: "PIN-EXT-ext-schnorr448"
    path: "src/musig2.zig"
    blob: "1969a40bf1f0720fbd18d5e12cb7206264332dbc"
    lines: "615-624"
    symbol: "pubkeyInList"
    permalink: "https://github.com/BP-WG/schnorr448/blob/96710ea251eceb396934b4457f611421f7b0b9f8/src/musig2.zig#L615-L624"
links:
  - type: "about"
    target: "COD-ext-schnorr448-c-api"
  - type: "cites"
    target: "FND-072276"
  - type: "cites"
    target: "FND-072341"
assumptions:
  - "Static read-only inspection of BP-WG/schnorr448 at 96710ea251eceb396934b4457f611421f7b0b9f8; no upstream Zig or C code compiled or executed (protocol F2)."
  - "A MuSig2 coordinator uses schnorr448_musig2_partial_verify (or musig2.partialVerify) to validate incoming partial signatures against a cached Session for identifiable aborts, assuming the verifier enforces BIP-0327 PartialSigVerify's signer-list binding."
evidence: "Static inspection of src/musig2.zig L1062-1075, src/c_api.zig L734-750, and include/schnorr448.h L571-590: partialVerifyPtr validates session, decodes psig, computes keyAggCoeff(&session.keyagg_ctx, pk) directly from pk_list_hash and second_pk without any pubkeys list, and verifies s*G == (R1 + b*R2) + (e*a)*P, returning SCHNORR448_OK for any non-member keypair (x_eve, pk_eve) satisfying that equation."
finder_confidence: 0.95
prior_art: "Checked MCP duplicate_check and context_pack for COD-ext-schnorr448-c-api; no prior finding covers missing signer-set membership verification or missing caller warning in schnorr448_musig2_partial_verify. Extends prior BP-WG/schnorr448 API contract findings (FND-072276, FND-072341) to MuSig2 partial signature verification."
evidence_receipts:
  - claim: "raw.partialVerifyPtr computes keyAggCoeff(&session.keyagg_ctx, pk) and checks verifyPubNonceEquation without checking pk membership in pubkeys"
    pin_index: 0
    method: "source"
    result: "supports"
    limitations: "Static inspection of src/musig2.zig L1062-1075."
  - claim: "include/schnorr448.h L571-590 documents schnorr448_musig2_partial_verify for identifiable aborts with no warning that pk membership in keyAgg is unchecked"
    pin_index: 2
    method: "source"
    result: "supports"
    limitations: "Static inspection of include/schnorr448.h L571-590."
---

## What the text says

In `BP-WG/schnorr448`, `include/schnorr448.h` (lines 571-590) documents `schnorr448_musig2_partial_verify` as verifying an individual signer's partial signature against their public nonce, public key `pk`, and cached signing `session` for identifiable aborts. Its implementation in `src/c_api.zig` (lines 734-750) forwards to `musig2.raw.partialVerifyPtr` (`src/musig2.zig`, lines 1062-1075), which computes `keyAggCoeff(&session.keyagg_ctx, pk)` and checks `s * G == (R1 + b * R2) + (e * a) * P`.

## The issue

This finding is about `BP-WG/schnorr448` (an external Decaf448 Schnorr/MuSig2 library), not SHRINCS itself. Neither `partialVerifyPtr` nor `schnorr448_musig2_partial_verify` checks that `pk` belongs to the signing group passed to `keyAgg`, because `KeyAggContext` does not retain the signer list. Unlike `deterministicSign` (`src/musig2.zig`, lines 615-624), which checks `pubkeyInList`, `partialVerify` accepts a valid partial signature under any canonical non-identity non-member `pk` as `SCHNORR448_OK`, and neither the C header nor the Zig doc comment warns callers about this omitted check.

## Does it matter

A coordinator relying on `schnorr448_musig2_partial_verify` for BIP-0327 identifiable aborts without an external signer-list membership check will accept partial signatures from non-member keys (and only fail later after `partialSigAgg` when final Schnorr verification rejects the aggregate signature), breaking identifiable-abort attribution.

## What would fix it

Document prominently in `include/schnorr448.h` and `src/musig2.zig` that callers must independently verify `pk` belongs to the `keyAgg` signer list before calling `partialVerify` (and `partialSign`), or provide a BIP-0327-style `partialVerify` overload accepting `pubkeys` and signer index `i` that enforces membership.

## Words I introduce

None.

---

## Detailed technical analysis

### 1. Exact behavior for a valid non-member `pk`

When `schnorr448_musig2_partial_verify(psig, pubnonce, pk, session)` is called with a canonical non-identity `pk` absent from the `pubkeys` slice used to build `session.keyagg_ctx`:
1. `validateSessionInto` (`src/musig2.zig` L1069) validates `session` fields and succeeds. No array indexing by signer index occurs, so there is no out-of-bounds read.
2. `keyAggCoeff(&session.keyagg_ctx, pk)` (`L1073`) checks whether `pk == session.keyagg_ctx.second_pk` (false for a non-member) and otherwise computes `a = expandTaggedToScalar("decaf448/musig/keyagg_coeff", pk_list_hash || pk)`.
3. `verifyPubNonceEquation` (`L1074`, `L510-531`) checks `s * G == (R1 + b * R2) + (e * a) * P`.
4. Consequently:
   - If an attacker or misrouted signer supplies `(psig, pubnonce, pk_eve)` generated with their own secret key `x_eve` (`s_eve = (k1 + b*k2 + e*a_eve*x_eve) mod l`), `schnorr448_musig2_partial_verify` returns **`SCHNORR448_OK`** (`0`) — neither `SCHNORR448_ERR_INVALID_KEY` nor `SCHNORR448_ERR_VERIFY_FAILED`.
   - Note that `raw.partialSignConsume` (`src/musig2.zig` L1008-1060) likewise omits any `pubkeyInList` check (unlike `deterministicSign`, which enforces `pubkeyInList` at `L615-624`).
