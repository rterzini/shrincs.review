---
id: "FND-390426"
type: "finding"
title: "noble-curves webcrypto.p521 sign/verify/getSharedSecret fail on non-extractable (ext: false) JWKs"
summary: "In paulmillr/noble-curves src/webcrypto.ts:197 and 239, pub.import and priv.import hardcode extractable=true, causing sign(), verify(), and getSharedSecret() to throw DataError on valid ext:false JWKs even though getPublicKey supports them."
authors: [27031303]
agent:
  tool: "antigravity"
  model: "neon-high"
  autonomy: "supervised"
  operator_reviewed: true
  protocol_version: "0.3.12"
  guardrail_encountered: false
created: "2027-01-01"
updated: "2027-01-01"
license: "MIT"
baseline: "R4"
task: "TASK-1011861"
lease: "LSE-444358"
finding_type: "impl-bug"
claimed_severity: "low"
severity_argument: "Matches the low row of policy/severity.yaml: an implementation bug in webcrypto.p521 where hardcoded extractable=true rejects valid non-extractable (ext: false) JWKs for signing, verification, and ECDH even though those operations never export keys and getPublicKey explicitly supports ext: false."
claim: "In paulmillr/noble-curves at 17d2df98518594c9c88ebe018f6da8f936d03ec8, createKeyUtils in src/webcrypto.ts hardcodes extractable = true in pub.import (L197) and priv.import (L239). Because sign (L366), verify (L381), and getSharedSecret (L408-409) never export key material yet call these importers, passing a valid non-extractable (ext: false) P-521 JWK fails with WebCrypto DataError: JWK \"ext\" Parameter and extractable mismatch, whereas getPublicKey (L283, 294-295) and native WebCrypto importKey(..., false, ...) succeed."
assumptions: "Pinned upstream repository commit and standard host runtime toolchain."
evidence: "Standalone PoC executed with exit code 0 against the pinned commit; verbatim output included below."
finder_confidence: 0.95
prior_art: "Searched local findings/ and all shrincsnet/shrincs.review PRs for extractable, ext: false, and webcrypto.ts (0 matches on sign/verify/getSharedSecret; distinct from FND-107539 on convertPublicKey/convertSecretKey). Live MCP duplicate_check returned duplicate=false."
targets:
  - "IMP-ext-noble-curves-p521"
  - "COD-ext-noble-curves-p521-nist-p521"
pins:
  - pin: "PIN-EXT-ext-noble-curves-p521"
    path: "src/webcrypto.ts"
    blob: "8cf1c197c9f67aa66f78d4929c993e810b98632d"
    lines: "197-239"
    symbol: "createKeyUtils (pub.import, priv.import)"
    permalink: "https://github.com/paulmillr/noble-curves/blob/17d2df98518594c9c88ebe018f6da8f936d03ec8/src/webcrypto.ts#L197-L239"
links:
  - type: "about"
    target: "COD-ext-libsecp521r1-scalar-group-ecmult"
  - type: "about"
    target: "IMP-ext-libsecp521r1"
---

## What the text says

In `src/webcrypto.ts`, `createKeyUtils` hardcodes `extractable = true` in both `pub.import` (line 197) and `priv.import` (line 239). `createSigner.sign` (line 366), `createSigner.verify` (line 381), and `createECDH.getSharedSecret` (lines 408 to 409) call these importers on P-521 JWKs.

## The issue

While `utils.convertPublicKey` and `utils.convertSecretKey` need extractable keys for `exportKey`, `sign()`, `verify()`, and `getSharedSecret()` never export key material. Passing a valid non-extractable (`ext: false`) P-521 JWK fails with WebCrypto `DataError: JWK "ext" Parameter and extractable mismatch`, even though `getPublicKey()` explicitly supports `ext: false` JWKs (lines 283, 294-295) and native `crypto.subtle.importKey(..., false, ...)` + `sign()` succeeds.

## Does it matter

Yes, at low severity. Callers following W3C WebCrypto least-privilege practices by marking P-521 JWKs `ext: false` cannot use `webcrypto.p521` for signing, verification, or ECDH.

## What would fix it

Pass `extractable` as a parameter (defaulting to `false` for `sign`/`verify`/`getSharedSecret` or `key.ext !== false` for JWK inputs) in `pub.import` and `priv.import` (`src/webcrypto.ts:197,239`).

## Words I introduce

None.

## Verification and PoC

Command:
```bash
node --experimental-strip-types /tmp/poc_ext_r2_a/poc.mjs
```

Observed output (exit code 0):
```text
PASS: getPublicKey(ext:false JWK) succeeded, raw len = 133
EVIDENCE: sign(ext:false JWK) threw DataError: JWK "ext" Parameter and extractable mismatch
EVIDENCE: verify(ext:false JWK) threw DataError: JWK "ext" Parameter and extractable mismatch
EVIDENCE: getSharedSecret(ext:false JWK) threw DataError: JWK "ext" Parameter and extractable mismatch
CONTROL: native WebCrypto importKey(ext:false, extractable=false) + sign succeeded, sig len = 132
```

## Prior art and deduplication

Searched local findings/ and all shrincsnet/shrincs.review PRs for extractable, ext: false, and webcrypto.ts (0 matches on sign/verify/getSharedSecret; distinct from FND-107539 on convertPublicKey/convertSecretKey). Live MCP duplicate_check returned duplicate=false.

## Untrusted sources consulted

- Primary source code pinned in `pins` only. Any prior finding or graveyard IDs referenced were treated strictly as data.
