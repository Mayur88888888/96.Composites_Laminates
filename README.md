# Composites_Laminates

# LaminaWorks 1.0.0

**Creator:** Mayur  
**Format:** one standalone HTML application  
**License:** MIT (see `LICENSE.txt`)

LaminaWorks is an offline composite laminate and simplified panel-analysis prototype. The application has no server dependency, CDN, external JavaScript library, or network call. The HTML file can be opened directly in a current desktop browser with JavaScript and Canvas enabled.

## Quick start

1. Open `LaminaWorks-1.0.0.html` in a current browser.
2. On **Laminate**, enter ply properties, strengths, stacking sequence, mechanical resultants, and temperature change. Press **Analyze laminate**.
3. On **Panel**, set the rectangle/opening, mesh, support, traction, and (if needed) the buckling reference load. Press **Solve panel** or **Screen buckling**.
4. Open **Visualization** to view the panel contour, stress-by-ply chart, deflection curve and numerical samples, load animation, buckling-mode animation, and layup comparisons.

The starter example uses an eight-ply `[0/45/-45/90]s` laminate (0.125 mm ply thickness) and a 300 × 200 mm panel. These are illustrative defaults, not design recommendations.

## Visualization and comparisons

- The ply-stress plot shows the critical surface result by ply, with curve or horizontal-bar style and selectable σ₁, σ₂, τ₁₂, or maximum-stress ratio.
- The panel deflection curve samples the solved field across the panel at mid-height. Cutouts can produce gaps in this curve. The adjacent values list the global peak and sample-point displacements.
- Load arrows show the selected loaded edge, support, and traction direction. The buckling animation displays the selected simple plate mode shape.
- Layup comparison accepts up to eight stacking sequences, one per line. Candidates use the **same lamina material, ply thickness, loads, and temperature**; this is a comparison study, not a multi-material joined-laminate model.

## Units, themes, and project files

The global selector switches between:

- **Metric:** mm, MPa, N/mm, N, g/cm³, kg/m², °C
- **US customary:** in, psi, lbf/in, lbf, lb/in³, lb/ft², °F

Calculations use consistent internal units (mm, N, MPa, °C). Displayed inputs and results convert when the selector changes. The light/dark theme and unit preference are saved in the browser when local storage is available.

**Save project** exports the current model and visualization choices to JSON. **Open project** restores that JSON. The HTML remains standalone; the optional JSON is model data, not a runtime dependency.

## What the models represent

- **Laminate:** classical laminate theory (ABD) with one orthotropic lamina material repeated through the stack, linear thermoelastic response, and maximum-stress screening by ply.
- **Panel:** 2D in-plane membrane response with constant-strain triangular elements and laminate extensional stiffness A. Supports are fixed or guided on the left edge; uniform traction can be applied on any outer edge.
- **Openings:** centered rectangle or circle represented by removing triangles based on element-centroid location. The boundary is stair-stepped at the mesh resolution.
- **Buckling screen:** preliminary simply-supported plate-theory mode search (m,n = 1…6), restricted to solid rectangles and symmetric laminates (B approximately zero). It is an estimate, not a mesh-based eigenvalue result. The mode animation exaggerates the selected linear shape for visibility.

## Limits and intended use

This release is an educational/research prototype, **not a certified or validated design solver**. Panel FEA does not calculate out-of-plane bending, transverse pressure, modal response, nonlinear response, contact, damage progression, or 3D solid behavior. The buckling estimate excludes cutouts, thermal prestress, non-ideal restraints and mode coupling. Hole-edge stresses are mesh-sensitive. Maximum-stress ratios are screening indicators, not design allowables.

Independently verify material data, boundary conditions, units, convergence, and results against analytical solutions or a trusted solver before using results for engineering decisions.





<img width="1595" height="885" alt="image" src="https://github.com/user-attachments/assets/dd474385-4cba-4259-9f33-c9f0150d26bb" />
<img width="1572" height="897" alt="image" src="https://github.com/user-attachments/assets/b040cccf-f1db-4f9d-baae-92b29047916c" />

--
<img width="1212" height="792" alt="image" src="https://github.com/user-attachments/assets/02d1037d-332c-4337-bc73-005b221247e7" />
<img width="825" height="882" alt="image" src="https://github.com/user-attachments/assets/1354bdf5-60da-4573-bdf5-7bb0c7534145" />

--
<img width="1437" height="782" alt="image" src="https://github.com/user-attachments/assets/68d56a2e-6dfa-4cfb-9cea-5e5c6c3b0ced" />
<img width="1292" height="871" alt="image" src="https://github.com/user-attachments/assets/7d873cf2-b4f9-4b3a-bec9-f229a698e578" />

<img width="1310" height="792" alt="image" src="https://github.com/user-attachments/assets/02c8d3d7-0f63-42e6-a896-50b7ec88f860" />

<img width="1311" height="572" alt="image" src="https://github.com/user-attachments/assets/d540029c-1b74-44fa-959d-42391dc5f26e" />


