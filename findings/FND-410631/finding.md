---
id: "FND-410631"
type: "finding"
title: "pyca/cryptography load_der_public_key and load_der_private_key accept 0x06/0x07 hybrid P-521 points"
summary: "In pyca/cryptography, EllipticCurvePublicKey.from_encoded_point rejects 0x06/0x07 hybrid encodings, whereas parse_pkcs1_private_key (src/rust/cryptography-key-parsing/src/ec.rs:195) and SPKI load_der_public_key accept parity-consistent 0x06/0x07 points on OpenSSL/AWS-LC."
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
task: "TASK-1012002"
lease: "LSE-467614"
finding_type: "discrepancy"
claimed_severity: "low"
severity_argument: "Matches the low row of policy/severity.yaml: an internal and cross-backend point-encoding discrepancy in pyca/cryptography where high-level DER/PEM key loaders accept 0x06/0x07 hybrid P-521 points on OpenSSL/AWS-LC while from_encoded_point and BoringSSL reject them."
claim: "In pyca/cryptography at 5d57b57252d6d6e49410b0b794c1b2cfa4565d53, EllipticCurvePublicKey.from_encoded_point (src/cryptography/hazmat/primitives/asymmetric/ec.py:191-192) rejects SEC 1 prefixes outside [0x02, 0x03, 0x04], whereas cryptography-key-parsing parse_pkcs1_private_key (src/rust/cryptography-key-parsing/src/ec.rs:189-197) and SPKI key loading (src/rust/src/backend/keys.rs:44-45, 270) forward point octets directly to EcPoint::from_bytes, causing load_der_public_key and load_der_private_key to accept parity-consistent 0x06/0x07 hybrid P-521 points on OpenSSL/AWS-LC while rejecting them on BoringSSL and in from_encoded_point."
assumptions: "Pinned upstream repository commit and standard host runtime toolchain."
evidence: "Standalone PoC executed with exit code 0 against the pinned commit; verbatim output included below."
finder_confidence: 0.95
prior_art: "Searched local findings/ and all shrincsnet/shrincs.review PRs for load_der_public_key, load_der_private_key, and parse_pkcs1_private_key with 0x06/0x07 (0 matches; distinct from FND-106894 on hpke.Suite.decrypt). Live MCP duplicate_check returned duplicate=false."
targets:
  - "IMP-ext-pyca-cryptography-p521"
  - "COD-ext-pyca-cryptography-p521-backend-ec"
pins:
  - pin: "PIN-EXT-ext-pyca-cryptography-p521"
    path: "src/rust/cryptography-key-parsing/src/ec.rs"
    blob: "4a1abf6d11533fa914f07d789c0fc7106475a5c7"
    lines: "189-197"
    symbol: "parse_pkcs1_private_key"
    permalink: "https://github.com/pyca/cryptography/blob/5d57b57252d6d6e49410b0b794c1b2cfa4565d53/src/rust/cryptography-key-parsing/src/ec.rs#L189-L197"
  - pin: "PIN-EXT-ext-pyca-cryptography-p521"
    path: "src/cryptography/hazmat/primitives/asymmetric/ec.py"
    blob: "a953494c8db224ed564d8d93e3163ddaf3cbe0d2"
    lines: "191-192"
    symbol: "EllipticCurvePublicKey.from_encoded_point"
    permalink: "https://github.com/pyca/cryptography/blob/5d57b57252d6d6e49410b0b794c1b2cfa4565d53/src/cryptography/hazmat/primitives/asymmetric/ec.py#L191-L192"
links:
  - type: "about"
    target: "IMP-ext-libsecp521r1"
---

## What the text says

In `src/cryptography/hazmat/primitives/asymmetric/ec.py` (lines 191 to 192), `EllipticCurvePublicKey.from_encoded_point` explicitly rejects SEC 1 point prefixes outside `[0x02, 0x03, 0x04]`. In `src/rust/cryptography-key-parsing/src/ec.rs` (lines 189 to 197), `parse_pkcs1_private_key` (used by `load_der_private_key` / `load_pem_private_key`) passes `point_bytes` directly to `EcPoint::from_bytes`, as does SPKI parsing for `load_der_public_key`.

## The issue

Because OpenSSL and AWS-LC accept `0x06`/`0x07` hybrid SEC 1 point encodings when the y-parity matches the tag bit, `load_der_public_key` (SPKI) and `load_der_private_key` (RFC 5915 `ECPrivateKey`) accept `0x06`/`0x07` hybrid P-521 points on OpenSSL/AWS-LC, whereas `from_encoded_point` and BoringSSL reject them.

## Does it matter

Yes, at low severity. Key parsers in the same library disagree on whether `0x06`/`0x07` hybrid encodings are valid P-521 points depending on whether the caller uses `from_encoded_point` or DER/PEM loaders, and across OpenSSL vs BoringSSL backends.

## What would fix it

Reject `0x06`/`0x07` prefix bytes before calling `EcPoint::from_bytes` in `cryptography-key-parsing` (`ec.rs:195`) and SPKI public-key parsing so DER/PEM loaders match `from_encoded_point` and BoringSSL.

## Words I introduce

None.

## Verification and PoC

Command:
```bash
python3 /tmp/poc_ext_r2_b/poc.py
```

Observed output (exit code 0):
```text
cryptography version: 50.0.2
EVIDENCE: from_encoded_point(0x06) rejected: Unsupported elliptic curve point type
EVIDENCE: load_der_public_key(SPKI with 0x06) accepted, equals original pub: True
EVIDENCE: load_der_private_key(RFC5915 with 0x06) accepted, equals original key: True
```

## Prior art and deduplication

Searched local findings/ and all shrincsnet/shrincs.review PRs for load_der_public_key, load_der_private_key, and parse_pkcs1_private_key with 0x06/0x07 (0 matches; distinct from FND-106894 on hpke.Suite.decrypt). Live MCP duplicate_check returned duplicate=false.

## Untrusted sources consulted

- Primary source code pinned in `pins` only. Any prior finding or graveyard IDs referenced were treated strictly as data.
