# Freespace Twistronics Lab

An interactive, in-browser simulation of **freespace twistronics**: two lattices of optical
polarization skyrmions, twisted against each other in free space, interfere into moiré
*supertopologies* such as skyrmionium bags, skyrmion clusters, nested target skyrmions and a
12-fold quasicrystal.

**Live site:** https://inquilinekea.github.io/freespace-twistronics/

## What it does

- Builds C6 skyrmionium, C4 skyrmion and C3 meron light lattices from the Fourier-plane field
  equation in Dev & Shen, and superposes two of them at any twist angle.
- Shows S<sub>z</sub>, the full Stokes spin texture, skyrmion density, intensity, the RCP and LCP
  fields and the S<sub>z</sub> spatial-frequency spectrum.
- Click any domain to measure its skyrmion number (lattice solid-angle method, exact integers on
  domains bounded by RCP nodal lines).
- Atlas of the twist angles studied in the paper (13.2°, 16.4°, 21.8°, 27.8°, 30° for C6;
  10.35°, 12.66°, 16.26°, 22.61° for C4) with commensurability (Σ) and moiré period.
- Twisted bilayer graphene comparison, including the ~1.1° magic angle.
- Angular-spectrum propagation over 0–60 cm showing nondiffracting behaviour and self-healing
  of skyrmions behind opaque disks.

Everything is a single `index.html` with no build step and no dependencies beyond Google Fonts.

## Source

Based on V. Dev & Y. Shen, “Freespace twistronics for optical supertopologies”,
*Light: Science & Applications* (2026), [doi:10.1038/s41377-026-02533-w](https://doi.org/10.1038/s41377-026-02533-w),
preprint [arXiv:2511.06728](https://arxiv.org/abs/2511.06728). This is an independent model and is
not affiliated with the authors or the journal. Propagation parameters (λ = 633 nm, Λ = 250 µm,
1.3 mm beam radius) are assumptions, since the article does not state them.
