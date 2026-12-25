# Two Constants Govern Subsequential Bulk Transport in Critical Site Percolation on Any Periodic Planar Triangulation

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v1` (2026-12-25)  
**Permanent record:** https://mathpreprints.org/HVZZN.NZZJM  
**Preprint (Zenodo, v1):** https://doi.org/10.5281/zenodo.25639837  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25639836

## Abstract

We prove an anisotropic bulk transport theorem for critical (p = 1/2) independent site percolation on arbitrary periodic planar triangulations T = (V, E, F) embedded with straight edges in ℂ, with no rotational or reflection symmetry assumed. Specifically, for the exact orthogonal displacement fields (U_λ, Q_λ, V_λ) on oriented disagreement rims P of T_ε = εT, we show that from every microscopic sequence ε_m ↓ 0 one can extract a subsequence and two global complex transport coefficients a, b ∈ ℂ such that for every x ∈ ℂ and R > 0, in every bulk patch (either in the full plane T_ε or in any finite spherical completion agreeing identically with T_ε on B(x, 6R)) and for every real-valued test function f ∈ C_c^∞(B(x, R), ℝ), the maximum over all rims P not contained in B(x, 4R) of |Q_P(f) - a V_P(f) - b conj(V_P(f))| converges to 0 in probability. To eliminate all rotational and central-symmetry assumptions, we construct deterministic local plugs on the lattice-commensurate grid h_ε Λ (h_ε = floor(h/ε) ε), build anisotropic straight transport along the four cardinal lattice directions ±v₁, ±v₂ via four unrotated stub pairs and race-track opposite-direction cancellation (w_{-i} = -w_{+i}) with tangent normalization (a_h^V = 1, b_h^V = 0), and represent arbitrary connectors by rectilinear square spirals using only eight fixed unrotated corner templates. We then construct a finite normalized menu of plugs via three-gate trials and Radó radial-extension exact fitting, prove density of qualified pins along macroscopic rims by block percolation, transfer the affine endpoint-potential rule to actual rim arcs through a dominated max-flow forcing kernel, and complete bulk transport for real test functions via summation by parts and dyadic mixed-atom replacement.

## Contents

- `paper/anisotropic_bulk_transport_site_percolation.pdf`: the paper (v1, 30 pages).
- `paper/anisotropic_bulk_transport_site_percolation.tex`: its LaTeX source.
- `SHA256SUMS`: checksums of the files.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](timestamps/v1/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-25 21:05:20 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981599** (`2026-12-25 21:15:04 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
