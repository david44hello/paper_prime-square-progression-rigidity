# Every Largest or Near-Largest Set Avoiding p-Term Progressions Modulo p^2 Omits a Full Residue Class

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v3` (2027-01-02)  
**Permanent record:** https://mathpreprints.org/QKLHM.JTDQL  
**Preprint (Zenodo, v3):** https://doi.org/10.5281/zenodo.25884782  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25862496

## Abstract

Halbeisen and Halbeisen (2005) proved that a subset of ℤ/p²ℤ containing no p-term arithmetic progression of nonzero step has size at most (p - 1)² for every prime p. Using the Carry-Shift Field Sum over 𝔽_p² and a formal derivative identity, we classify and count all sets attaining this bound: each omits one full residue class modulo p and one point from each remaining class, giving p^p maximum sets. Every p-term progression-free subset of ℤ/p²ℤ within one point of the maximum omits a residue class modulo p, and for every prime p ≥ 120000 the same holds within two points. For any fiber-free hitting set H ⊆ ℤ/p²ℤ meeting every p-term progression of nonzero step while containing no full class modulo p, we prove carry-intersection stability bounds for every odd prime p. For single-point pinning by a unit set K ⊆ (ℤ/p²ℤ)^× meeting every unit-step p-term progression through 0, we prove |K| ≥ p + 2 for p ≥ 5 (with 1 to p - 1 points per nonzero class) and a multiplicative Parseval bound; allowing full fibers when every nonzero class is occupied, we obtain an explicit finite inequality giving excess exp((1/2 - o(1))√(log p log log p)) via a Surplus Token Graph, and asymptotically |K| ≥ p + c p^(1/7) (log p)^(-8/7) (for an absolute constant c > 0 and large p) via a Prime-Separated Four-Cycle. Strengthening this via Nearest Hit Pairs, we prove for every prime p that a unit set K with |K| < p + √p / 1000 pins zero (allowing empty classes) if and only if it contains a full nonzero class, giving |K| ≥ p + √p / 1000 (p ≥ 3) when all nonzero classes are occupied. Combining stability, pinning, and Wilson's theorem gives |H| ≥ 2p + 1 for all p ≥ 5 (no fiber-free set exists at p = 3), forcing every p-coset slice of size (p - 1)² or (p - 1)² - 1 in a p-term progression-free subset of ℤ/p³ℤ to omit a p²-coset. Polynomial-derivative elimination (p ≥ 11) forces |H| = 2p + 1 to have a fiber of size p - 1 or p - 2, giving |H| ≥ 2p + 2 asymptotically and, by counting repeated rational representations directly, for all p ≥ 120000. With a fiber containing more than p/2 points of H, we prove |H| ≥ 2p + √p / 5000 for all p ≥ 5 and |H| ≥ 2p + 3 for all p ≥ 120000. Without a majority, for p ≥ 120000 we establish a sufficient carry-moment criterion for |H| ≥ 2p + 3 combining Test A with either p > 2^681 + 37 (via binary carries) or Test B (via Opposite Columns), sharpened to Test A with either p > 2^595 + 37 or 596 disjoint full-rank groups (with all odd moments c_j ≠ 0); finite field arithmetic checks both tests at p = 125441 (|H| ≥ 250885), while general 2p + 3 (p ≥ 120000) and growing excess in the all-small regime remain open. Conversely, we construct fiber-free hitting sets of size 12 (p = 5), 3p - 4 (p ≥ 7), and 3p - 3 - ⌊ln p / (40 ln ln p)⌋ (large p). All general theorems are proved purely mathematically; only the single instance p = 125441 uses the finite exact field-arithmetic check specified in full in Subsection 10.5.

## Contents

- `paper/prime_square_progression_rigidity_v3.pdf`: the paper (v3, 35 pages).
- `paper/prime_square_progression_rigidity_v3.tex`: its LaTeX source.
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
- **`v3`** — [`timestamps/v3/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_prime-square-progression-rigidity/blob/main/timestamps/v3/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v3/SHA256SUMS.txt`](https://github.com/david44hello/paper_prime-square-progression-rigidity/blob/main/timestamps/v3/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2027-01-02 00:38:07 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #982691** (`2027-01-02 00:51:20 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
