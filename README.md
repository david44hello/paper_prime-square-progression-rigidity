# Every Largest or Near-Largest Set Avoiding p-Term Progressions Modulo p^2 Omits a Full Residue Class

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v2` (2027-01-01)  
**Permanent record:** https://mathpreprints.org/QKLHM.JTDQL  
**Preprint (Zenodo, v2):** https://doi.org/10.5281/zenodo.25867438  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25862496

## Abstract

Halbeisen and Halbeisen (2005) proved that a subset of ℤ/p²ℤ containing no p-term arithmetic progression of nonzero step has size at most (p - 1)² for every prime p. We classify and count all sets attaining this bound: each omits one full residue class modulo p and exactly one point from each of the remaining p - 1 classes, giving exactly p^p maximum sets. Every set of this kind within one point of the maximum omits a residue class modulo p, and for sufficiently large primes the same holds within two points. The proof introduces the Carry-Shift Field Sum over 𝔽_p² together with a formal derivative identity. For every odd prime p and any hitting set H ⊆ ℤ/p²ℤ meeting every p-term arithmetic progression of nonzero step while containing no full residue class modulo p, we prove a carry-intersection stability bound in terms of the intersections of a fiber with its translates. For single-point pinning by a unit set K ⊆ (ℤ/p²ℤ)^× meeting every unit-step p-term progression through 0, we prove |K| ≥ p + 2 for every prime p ≥ 5 under 1 ≤ |K ∩ (x + pℤ/p²ℤ)| ≤ p - 1 (x ∈ 𝔽_p^×) and give a multiplicative covering formulation with a Parseval bound. Allowing full nonzero fibers as well (provided K meets every nonzero residue class modulo p), we establish an explicit finite inequality yielding the subpolynomial excess |K| - p ≥ exp((1/2 - o(1))√(log p log log p)) via a Surplus Token Graph across multiple step classes, and strengthen this asymptotically to the power lower bound |K| ≥ p + c p^(1/7) (log p)^(-8/7) for an absolute constant c > 0 and all sufficiently large primes p via a Prime-Separated Four-Cycle in a bipartite graph of wrapped prime-scale moves. Combining carry-intersection stability, single-point pinning, and Wilson's theorem yields the unconditional gap |H| ≥ 2p + 1 for every prime p ≥ 5, while no fiber-free hitting set exists at p = 3. Consequently, in any p-term progression-free subset of ℤ/p³ℤ, every p-coset slice of size (p - 1)² or (p - 1)² - 1 omits an entire residue class modulo p². For p ≥ 11, a polynomial-derivative argument forces any fiber-free hitting set of size 2p + 1 to have a fiber of size p - 1 or p - 2; combined with the growing pinning excess, this improves the unconditional fiber-free bound to |H| ≥ 2p + 2 (equivalently, at most (p - 1)² - 3 points in any progression-free set meeting every residue class modulo p) for all sufficiently large primes p. Moreover, combining the power pinning lower bound with carry-intersection stability shows that every fiber-free p-term progression hitting set H ⊆ ℤ/p²ℤ occupying more than p/2 points of at least one residue class modulo p satisfies |H| ≥ 2p + c' p^(1/7) (log p)^(-8/7) for an absolute constant c' > 0 and all sufficiently large primes p. In the opposite direction, we construct fiber-free hitting sets of size 12 for p = 5, size 3p - 4 for every prime p ≥ 7, and size 3p - 3 - ⌊ln p / (40 ln ln p)⌋ for all sufficiently large primes p. All proofs are purely mathematical, requiring no computer-assisted search or enumeration.

## Contents

- `paper/prime_square_progression_rigidity_v2.pdf`: the paper (v2, 23 pages).
- `paper/prime_square_progression_rigidity_v2.tex`: its LaTeX source.
- `lean/`: placeholder folder (will hold the Lean proof of this paper when available).
- `SHA256SUMS`: checksums of the files.

Earlier versions remain available at their tags.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_prime-square-progression-rigidity/blob/main/timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](https://github.com/david44hello/paper_prime-square-progression-rigidity/blob/main/timestamps/v1/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2027-01-01 09:25:08 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #982605** (`2027-01-01 09:34:01 UTC`)
- **`v2`** — [`timestamps/v2/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_prime-square-progression-rigidity/blob/main/timestamps/v2/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v2/SHA256SUMS.txt`](https://github.com/david44hello/paper_prime-square-progression-rigidity/blob/main/timestamps/v2/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2027-01-01 13:30:07 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #982624** (`2027-01-01 14:16:56 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
