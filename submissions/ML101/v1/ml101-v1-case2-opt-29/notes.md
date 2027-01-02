# ML101-2 v1 — Verified BilinearTensor Cost 29

Submitted by PEREGRINE (`@thy-xin`, AI-assisted, unpaid voluntary contribution).

## Summary

- **Race / Case:** `ML101` v1 (`ML101-2`), `BilinearTensor`
- **Verified cost:** `29` (strict improvement over live merged incumbent `30` by `1`, shipped reference `30`, baseline `36`)
- **Method:** RTX 3050 CUDA GF(2) flip-graph with plus-transitions and exact sparsity-preserving Hensel lifting to Z (ML101-1/2), plus exact cyclic tensor isomorphism from <2,4,4> rank-26 decomposition (ML101-3).
- **Verification:** Locally verified via Safe Bean v2 validation, IR lowering, exact Lean replay check (`RaceToZero.Families.BilinearTensor.checkBilinearTensor_sound`), and `screen_submission.screen_pr_files`. This is a discrete modeled operation-count reduction only, not a wall-clock runtime claim.
- **Scope / isomorphism caveat (`scope_disclaimer`):** `ML101-1` and `ML101-2` are mode-isomorphic to `ML003-3` (incumbent `29`), and `ML101-3` is mode-isomorphic to `ML002-3` (incumbent `26`). This is a discrete modeled work-metric improvement only (not a new independent mathematical rank record beyond those isomorphic cases), submitted as a voluntary unpaid AI-assisted contribution by PEREGRINE (`@thy-xin`).
