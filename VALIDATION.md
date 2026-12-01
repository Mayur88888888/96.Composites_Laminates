# LaminaWorks 1.0.0 — release validation record

Validation performed 2026-12-01 in a headless Chromium browser against the standalone HTML file. The application was loaded locally without external assets. This is a focused smoke/benchmark record, not a certification or comprehensive verification report.

| Check | Inputs / expected behavior | Observed result | Status |
|---|---|---|---|
| Startup laminate | Default `[0/45/-45/90]s`, 0.125 mm plies; symmetric layup has B ≈ 0 | App initializes and displays 8 plies; symmetry self-check passes | Pass |
| Default laminate constants | E₁=135 GPa, E₂=10 GPa, G₁₂=5 GPa, ν₁₂=0.30 | Eₓ=Eᵧ≈52.401 GPa; Gₓᵧ≈19.992 GPa; areal mass=1.58 kg/m² | Pass |
| Solid panel baseline | 300 × 200 mm; 10 × 8 cells; left edge fixed; right tₓ=100 N/mm | 99 nodes, 160 triangles; max displacement 0.5729 mm; displayed force residual 0% | Pass |
| Rectangular cutout | Centered 60 × 60 mm opening, otherwise baseline panel | 98 active nodes, 152 triangles; max displacement 0.6468 mm; displayed force residual 0% | Pass |
| Thermal free expansion | Isotropic E=70 GPa, ν=0.30, thickness=2 mm, α₁=α₂=10⁻⁵/°C, ΔT=100°C; guided support | 0.3606 mm maximum displacement; zero reported ply stress; displayed force residual 0%. Converted display: 0.0142 in at 180°F | Pass |
| Buckling formula check | Isotropic 200 × 200 mm plate, thickness=2 mm, E=70 GPa, ν=0.30; reference Nₓ=1000 N/mm | Mode (1,1); estimated Nₓ,cr=50.6134 N/mm (λcr≈0.0506), matching the simply-supported isotropic square-plate expression 4π²D/a² | Pass |
| Visualization UI | Stress chart styles/quantities; compare three layups; visualization tab; animation controls; theme and unit toggles | All visualization canvases render at nonzero size; comparison produces three rows; buckling/load animations start and stop; mm↔inch and °C↔°F conversions preserve the tested physical case | Pass |

## Validation boundaries

- The panel residual shown in the UI is a global force-balance diagnostic rounded for display; it does not establish mesh convergence.
- The cutout mesh is deliberately coarse and centroid-filtered. The validation case checks execution and equilibrium, not accurate stress concentration around the opening.
- The buckling check covers one simply-supported isotropic reference case. Its screen remains limited to symmetric laminates and solid rectangular panels and omits mode coupling and thermal prestress.
- No independent commercial-solver comparison, mesh-convergence campaign, browser compatibility matrix, or formal software QA audit is included in this release record.
