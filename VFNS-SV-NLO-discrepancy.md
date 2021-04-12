# VFNS-SV discrepancy exploration

## Benchmarks

- no problem @ LO
  - `a84946172cc9de779c890a437bc4b3b4b8026cbc3b71b1c435fe82ce053ed9e0`
- problems @ NLO
  - ~5% in all the quark (according to the flavor can be ~2% in a larger or
    smaller regime and up to ~8% somewhere else, always <10%)
  - ~30% in the gluon distribution, ranging from 10% to 60% (no problem was
    present @ LO, where it was ~0.05% as the others)
  - `60d31eca6f3530e925d7a865fd88476cdb9a5cf8b8d17283bfe5fef6ff0807f5`
  - numbers are referred to the diff with LO (so pure NLO correction)

## Code

- `XIR` enters in few places, through `theory_card`:
  - it's propagated through `runner` and `from_dict` methods
    - `ThresholdsAtlas.from_dict` is passed `theory_card` but does not retain `XIR`
  - `StrongCoupling.from_dict` incorporate `XIR` in the thresholds definition,
    but does not store it directly
  - `OperatorGrid.from_dict` is the only one to store it directly in
    `fact_to_ren` and it is used in the following ways:
    - call `a_s` at `mu_R`
    - pass to `scipy.integrate.quad()` argument `args`, and so to `quad_ker`

At the end of the day only to functions should be the entry point for scale
variations:

- `strong_coupling.a_s()`, through thresholds and `mu_R` dependency
- `quad_ker()`, only through `L = np.log(fact_to_ren)`
  - propagates only to `gamma_singlet_fact` and `gamma_ns_fact`
  - and their implementation perfectly agrees with the Pegasus paper

## Conclusion

All the following comparison has been performed @ NLO:

- FFNS
- FFNS + Scale Variations
- VFNS
- VFNS + Scale Variations

Looks like the effect of scale variations is just to enhance discrepancies that
were already present in the non-scale-varied analogous setup, through an unknown
mechanism that correlates with the presence of thresholds.

The comparison has been performed against APFEL because:

- it is the software used to evolve NNPDF PDF-sets
- so there is no benefit in doing with LHAPDF since it's only introducing more
  noise because of a further interpolation
- the NLO LHA benchmark paper is only reliable at the level of % (since even in
  the cases in which APFEL and EKO agree on ‰ or sub-‰ level, and they are
  completely independent codes, the paper has still a % discrepancy)
