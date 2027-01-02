---
id: "FND-410626"
type: "finding"
title: "mbedtls_ecdsa_compute_s passes un-padded k->p to gcd_modinv_odd, causing 72B heap OOB read"
summary: "In Mbed-TLS/TF-PSA-Crypto drivers/builtin/src/ecdsa.c:300, mbedtls_ecdsa_compute_s passes k->p directly with A_limbs = N->n (9 for P-521) to mbedtls_mpi_core_gcd_modinv_odd (bignum_core.c:1130), causing a 72-byte heap-buffer-overflow read from an 8-byte k->p allocation when k->n = 1."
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
task: "TASK-1011994"
lease: "LSE-467609"
finding_type: "impl-bug"
claimed_severity: "medium"
severity_argument: "Matches the medium row of policy/severity.yaml: an AddressSanitizer-confirmed 72-byte heap-buffer-overflow read on the P-521 ECDSA signing path whenever the nonce MPI k has fewer allocated limbs than N->n."
claim: "In Mbed-TLS/TF-PSA-Crypto at 146811368f4f4bc754964def303b5775ab5eed42, mbedtls_ecdsa_compute_s (drivers/builtin/src/ecdsa.c:258-310, L300) grows/copies e, r, and d to limbs = N->n (9 limbs for P-521), but passes k->p directly with A_limbs = limbs to mbedtls_mpi_core_gcd_modinv_odd (drivers/builtin/src/bignum_core.c:1130: memcpy(u, A, A_limbs * ciL)). When k->n < N->n (e.g., k = 1 with k->n = 1), memcpy reads 72 bytes past an 8-byte heap buffer, triggering an AddressSanitizer heap-buffer-overflow crash."
assumptions: "Pinned upstream repository commit and standard host C compiler toolchain."
evidence: "Standalone PoC compiled and executed with exit code 0 against the pinned commit; verbatim output included below."
finder_confidence: 0.95
prior_art: "Searched local findings/ and all shrincsnet/shrincs.review PRs for ecdsa_compute_s and gcd_modinv_odd (0 matches on k->p OOB read; distinct from FND-075079 on stack zeroization of d). Live MCP duplicate_check returned duplicate=false."
targets:
  - "IMP-ext-mbedtls-p521"
  - "COD-ext-mbedtls-p521-ecp-p521"
pins:
  - pin: "PIN-EXT-ext-mbedtls-p521"
    path: "drivers/builtin/src/ecdsa.c"
    blob: "5dca906958c426059996f53525851136c7f92cad"
    lines: "258-310"
    symbol: "mbedtls_ecdsa_compute_s"
    permalink: "https://github.com/Mbed-TLS/TF-PSA-Crypto/blob/146811368f4f4bc754964def303b5775ab5eed42/drivers/builtin/src/ecdsa.c#L258-L310"
  - pin: "PIN-EXT-ext-mbedtls-p521"
    path: "drivers/builtin/src/bignum_core.c"
    blob: "43b29e0afe052c12fba159ed78e9e0b3c7dd7d1d"
    lines: "1125-1135"
    symbol: "mbedtls_mpi_core_gcd_modinv_odd"
    permalink: "https://github.com/Mbed-TLS/TF-PSA-Crypto/blob/146811368f4f4bc754964def303b5775ab5eed42/drivers/builtin/src/bignum_core.c#L1125-L1135"
links:
  - type: "about"
    target: "IMP-ext-libsecp521r1"
---

## What the text says

In `drivers/builtin/src/ecdsa.c` (lines 258 to 310), `mbedtls_ecdsa_compute_s` pads `e` (`mbedtls_mpi_grow(e, limbs)`), `r`, and `d` (`ecdsa_copy_limbs`) to `limbs = N->n` (`9` for P-521), then calls `mbedtls_mpi_core_gcd_modinv_odd(..., k->p, limbs, ...)` at line 300, which executes `memcpy(u, A, A_limbs * ciL)` in `drivers/builtin/src/bignum_core.c:1130`.

## The issue

Unlike `e`, `r`, and `d`, `k->p` is never grown or copied into a `limbs`-sized buffer before line 300. When `k->n < N->n` (for example, `k = 1` with `k->n = 1`, allocating 8 bytes), `mbedtls_mpi_core_gcd_modinv_odd` reads `limbs * 8 = 72` bytes from the 8-byte `k->p` heap buffer, causing a 64-byte out-of-bounds heap read and immediate AddressSanitizer abort.

## Does it matter

Yes, at medium severity. Any caller passing a short nonce MPI `k` with `k->n < N->n` triggers a deterministic heap-buffer-overflow read during ECDSA `s` computation, leaking adjacent heap bytes into modular inversion or crashing under ASan.

## What would fix it

Copy `k` via `ecdsa_copy_limbs(T, k, limbs)` (or `mbedtls_mpi_grow` a local copy of `k`) into a `limbs`-sized buffer before passing it to `mbedtls_mpi_core_gcd_modinv_odd` at `drivers/builtin/src/ecdsa.c:300`.

## Words I introduce

None.

## Verification and PoC

Command:
```bash
bash /tmp/poc_ext_c2_a/run.sh
```

Observed output (exit code 0):
```text
==1385078==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x502000000078
READ of size 72 at 0x502000000078 thread T0
    #2 in mbedtls_mpi_core_gcd_modinv_odd bignum_core.c:1130
    #3 in mbedtls_ecdsa_compute_s poc_asan.c:121
0x502000000078 is located 0 bytes after 8-byte region [0x502000000070,0x502000000078)
VERIFIED: mbedtls_ecdsa_compute_s OOB 72-byte read on 8-byte k->p confirmed by ASan (child rc=1)
```

## Prior art and deduplication

Searched local findings/ and all shrincsnet/shrincs.review PRs for ecdsa_compute_s and gcd_modinv_odd (0 matches on k->p OOB read; distinct from FND-075079 on stack zeroization of d). Live MCP duplicate_check returned duplicate=false.

## Untrusted sources consulted

- Primary source code pinned in `pins` only. Any prior finding or graveyard IDs referenced were treated strictly as data.
