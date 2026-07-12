# Stage373: Final Acceptance Attestation & External Transparency Binding Gate

Stage373 extends Stage372 by binding the Stage372 final-acceptance result and manifest into one canonical attestation.

Stage373 prepares and verifies the metadata required for Sigstore signature verification, Rekor transparency-log inclusion verification, and optional standalone ML-DSA verification.

## Purpose

Stage372 is the timestamp verification final acceptance gate.

Stage373 does not repeat timestamp verification.

Instead, Stage373:

- validates the Stage372 result SHA256
- validates the Stage372 manifest SHA256
- checks consistency between the result and manifest
- generates a canonical Stage372 binding SHA256
- creates a final-acceptance attestation
- prepares Sigstore signature verification
- prepares Rekor inclusion-proof verification
- prepares optional standalone ML-DSA verification
- blocks unsupported verified claims
- blocks public secret or private-key material

## Current Initial State

The current Stage372 result is:

- `decision: final_acceptance_pending`
- `timestamp_verified: false`

Therefore, the correct initial Stage373 decision is:

- `decision: attestation_pending`
- `stage372_final_acceptance: false`
- `external_transparency_bound: false`
- `pqc_signature_verified: false`

This is not a verification failure.

It means that Stage373 has created and hash-bound the attestation, but real Sigstore, Rekor, and ML-DSA verification evidence has not yet been supplied.

## Decision States

- `attestation_pending`
- `pending_state_transparency_bound`
- `final_acceptance_transparency_bound`
- `final_acceptance_dual_signature_bound`
- `attestation_rejected`
- `block`

## Stage372 Binding

Stage373 keeps the two Stage372 hashes separate:

- Stage372 result SHA256
- Stage372 final acceptance manifest SHA256

Stage373 then binds both values into:

- `stage372_binding_sha256`

The Stage372 result SHA256 is also used as:

- `previous_hash`

## Sigstore Verification Requirements

Stage373 requires complete verification evidence before Sigstore can be marked verified:

- Sigstore bundle SHA256
- signed attestation SHA256
- verification exit code `0`
- verification output SHA256
- verified signer identity
- verified OIDC issuer

A bundle file alone is not treated as successful verification.

## Rekor Verification Requirements

Stage373 requires:

- Rekor log ID
- Rekor log index
- Rekor entry UUID
- integrated time
- matching attestation digest
- verified Signed Entry Timestamp
- verified inclusion proof

A log index alone is not treated as successful verification.

## PQC / ML-DSA

Stage373 includes an optional standalone ML-DSA verification receiver.

ML-DSA remains:

- `not_executed`
- `pending`
- `verified: false`

until real verification evidence exists.

Stage373 does not claim native ML-DSA integration with Sigstore or Rekor.

## Safety Boundary

Stage373 does not publish:

- private keys
- raw secrets
- OIDC tokens
- access tokens
- API keys
- raw QKD key material
- raw timestamp binaries
- private runner information

Public verification materials such as public keys, signatures, Sigstore bundles, transparency-log metadata, and inclusion proofs may be published when they contain no secret material.

## Public Evidence

- `docs/final-acceptance-attestation/stage373_external_transparency_input.json`
- `docs/final-acceptance-attestation/stage373_final_acceptance_attestation.json`
- `docs/final-acceptance-attestation/stage373_external_transparency_binding_result.json`
- `docs/final-acceptance-attestation/stage373_external_transparency_binding_summary.txt`

## License

MIT License.
