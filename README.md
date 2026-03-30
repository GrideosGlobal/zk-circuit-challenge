# ZK Circuit Challenge: Anonymous Attack Signature Correlation

An open engineering challenge from [Grideōs Global Corp.](https://grideos.com)

## The Problem

Given a network of independent security nodes, each detecting attacks locally, how do you share attack intelligence across nodes without revealing:
- Which node detected the attack
- The raw sensor data that triggered detection
- The timestamp of detection
- Any information that could identify the protected system

The solution must enable **cross-node correlation** (two nodes seeing the same attack produce identical signatures) while maintaining **zero-knowledge identity** for each node.

## Current Circuit: AttackSignatureAnonymizer

Our production circuit (circom 2.1.9, circomlib Poseidon) implements:

### Private Inputs
- `jitter_variance_fp` (fixed-point, 1000x scaled)
- `biological_entropy_fp` (fixed-point, 1000x scaled)
- `attack_hash`
- `node_secret`
- `credential_origin_hash`

### Public Outputs
- `is_live` (hard constraint === 1, proves biological liveness)
- `attack_signature` (Poseidon(attack_hash), enables cross-node correlation)
- `nullifier` (Poseidon(node_secret, attack_hash), prevents replay)
- `provenance_signature` (Poseidon(credential_origin_hash), detects credential cascades)

### Properties
- Cross-node correlation: two nodes seeing the same attack produce identical `attack_signature`
- Credential cascade detection: `provenance_signature` identifies upstream breach source without revealing the third party
- Replay prevention: `nullifier` is unique per (node, attack) pair
- Biological liveness: `is_live` hard constraint ensures a living human was present at detection time

## The Challenge

We are evaluating candidates to port this circuit from circom to a zkVM environment (RISC Zero, SP1, or equivalent) and extend it with:

1. **Proof aggregation**: Batch-verify multiple node attestations in a single proof
2. **Temporal windowing**: Prove an attack was detected within a time range without revealing the exact timestamp
3. **Threshold signatures**: Require N-of-M node agreement before an attack signature is broadcast

## What We Are Looking For

- Experience with circom, Poseidon, and/or zkVM environments
- Understanding of proof aggregation and recursive proof composition
- Ability to reason about the security properties of the circuit (what does it actually prove? what can be leaked?)
- Practical engineering: constraint count, proof generation time, verifier gas cost

## How to Participate

1. Review the circuit specification above
2. Submit a brief technical proposal (1-2 pages) describing your approach to one or more of the three challenge areas
3. Include estimated constraint counts and proof generation benchmarks if possible

Contact: kareem@grideos.com
Subject line: "Citadel Architect: [Your Name]"

## About Grideōs

Grideōs Global Corp. builds biological trust infrastructure for the internet and the physical world. The Citadel Network is our distributed threat intelligence layer, using zero-knowledge proofs to share attack signatures across nodes without compromising node identity.

- [Live Dashboard](https://sim.grideos.com/dashboard)
- [Simulation Suite](https://sim.grideos.com/sim)
- [grideos.com](https://grideos.com)

## License

This challenge specification is released under MIT License. Circuit implementations submitted as proposals remain the intellectual property of the submitter until a formal engagement is agreed.
