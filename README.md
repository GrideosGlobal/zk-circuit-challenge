# Ironwall ZK Architecture Challenge

An open challenge from [Grideos Global Corp.](https://grideos.com) — review our Zero-Knowledge verification architecture and tell us what you'd break.

## Context

Ironwall is a verification platform for the agent internet. AI agents and human users authenticate through a two-gate system:

- **Gate 1 (Off-Edge):** Telemetry ingestion and proof generation via SP1 zkVM (RISC-V) on hardened compute. STARK-to-SNARK recursive compression outputs a constant-size Groth16 proof (~128 bytes, BN254 curve).
- **Gate 2 (Edge):** A `#![no_std]` Rust → WASM module running in Cloudflare Workers verifies the Groth16 proof via BN254 elliptic curve pairings. Measured verification time: **8.6ms**. Hard ceiling: 50ms CPU / ~128MB RAM.

Hardware root of trust is established via WebAuthn/FIDO2 (CTAP2). The device's Secure Enclave or TPM 2.0 signs an ephemeral challenge with a non-exportable key. The biometric unlock (FaceID, Windows Hello, TouchID) stays entirely local to the device.

On successful verification, the edge mints a tightly scoped JWT. On failure, the connection is immediately terminated (Cryptographic Guillotine — instant 401 + TCP kill).

## The Architecture

```
Human/Agent → WebAuthn Attestation ─┐
                                     ├─→ SP1 zkVM (Off-Edge) → Groth16 Proof (128 bytes)
Agent Telemetry ────────────────────┘           │
                                                ▼
                                    Cloudflare Worker (Gate 2)
                                    BN254 Pairing Check (8.6ms)
                                                │
                                        ┌───────┴───────┐
                                        │               │
                                    VALID           INVALID
                                  Scoped JWT      Instant 401
```

### Proof System

- **Prover:** Succinct SP1 (RISC-V zkVM). RISC Zero as fallback. Standard Rust programs compiled to RISC-V — no bespoke Circom circuits.
- **Recursion:** STARK-to-SNARK compression via Groth16 wrapper.
- **Verifier:** BN254 optimal Ate pairing. `ark-bn254` / `ark-groth16` compiled to `wasm32-unknown-unknown`.
- **Public inputs:** `[nonce, timestamp, attestation_hash]`

### Anti-Replay

- Proofs carry a strict 500ms expiration window via timestamp in public inputs.
- Edge maintains nonce deduplication (production: Cloudflare Durable Objects with in-memory Bloom filter for O(1) geographic resolution).

### Hardware Root of Trust

- W3C WebAuthn / FIDO2 (CTAP2 protocol)
- Bound to non-exportable Apple Secure Enclave / TPM 2.0 keys
- Biometric check is local-only — no analog telemetry crosses the wire
- Threat boundary: we attest that the hardware security module signed the challenge. We do not claim to defeat kernel-level compromise (Ring-0/APT). EDR protects the kernel; we protect the wire.

## The Challenge

We're publishing this architecture for scrutiny. Open an issue with your analysis of any of the following:

### 1. Groth16 Verification on Constrained Edge Compute
The BN254 pairing runs inside a V8 isolate with 50ms CPU and ~128MB RAM. What are the realistic attack vectors against a Groth16 verifier in this environment? Can you force a CPU timeout through malformed proofs? What happens if `ark-serialize` deserialization is the bottleneck?

### 2. SP1 zkVM Trust Assumptions
SP1 compiles standard Rust to RISC-V and generates STARKs, then wraps them in Groth16. What are the trust assumptions of STARK-to-SNARK recursion? Where does the trusted setup ceremony matter? What breaks if SP1's compiler has a soundness bug?

### 3. WebAuthn Attestation Boundaries
We use WebAuthn for hardware-bound cryptographic attestation. The biometric stays local. The TPM signs the challenge. Where does this model break? What's the realistic cost of spoofing a WebAuthn assertion at scale (not one rooted device — 10,000)?

### 4. Anti-Replay at Global Scale
A Bloom filter in a Cloudflare Durable Object handles nonce deduplication per geographic region. What are the false positive implications? Can an attacker exploit Anycast routing to replay a proof at a different edge node before Durable Object synchronization?

### 5. RISC-V to WASM Compilation Chain
The verifier is Rust → `wasm32-unknown-unknown` → V8 isolate. Where in this compilation chain can subtle bugs introduce verification bypass? What does the `#![no_std]` constraint miss?

### 6. Public Input Design
Public inputs are `[nonce, timestamp, attestation_hash]`. Should `attestation_hash` be public? What are the privacy implications? What additional public inputs would strengthen or weaken the proof?

## Rules

- Source code is private. Architecture description is public.
- We will not share proprietary implementation details in public issues. If your analysis warrants deeper discussion, we'll move to a private channel.
- By opening an issue, you're not entering into any employment or contractor agreement. This is a voluntary technical discussion.

## About

This challenge is maintained by [Grideos Global Corp.](https://grideos.com) as part of the Ironwall verification platform.

We're hiring a **Citadel Architect** — a distributed systems engineer with ZK proof experience who will own the Citadel Network verification layer.

- 2-5% equity vesting over 4 years, 1-year cliff
- Remote-first
- Contact: kareem@grideos.com
