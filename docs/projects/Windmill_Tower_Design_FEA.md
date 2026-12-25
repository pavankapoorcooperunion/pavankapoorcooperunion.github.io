---
ogtitle: "Windmill Tower Design — Pavan Kapoor"
description: "Structural FEA"
image: "https://pavankapoor.com/projects/covers/Windmill_Tower_Design_FEA.jpg"
---

<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light dark">

<script>
  document.title = "Pavan Kapoor — Windmill Tower Design (FEA)";
</script>



<style>
/* Compact centered layout */
body { max-width: 720px; margin: 24px auto 72px; padding: 0 16px; font: 16px/1.65 -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; color:#0f172a; }
h1,h2{border-bottom:2px solid #e5e7eb;padding-bottom:.3em}
img { display:block; margin:10px auto; max-width:100% !important; height:auto !important; border-radius:4px; }

/* Table-based gallery that doesn't rely on CSS grid support */
table.gallery { width:100%; border-collapse:collapse; margin:12px 0; }
table.gallery td { padding:6px; border:none; text-align:center; vertical-align:top; }
table.gallery img { width:100% !important; height:auto !important; border-radius:6px; }


/* --- dark mode overrides --- */
@media (prefers-color-scheme: dark) {
  html, body { background:#242424 ; color:#e5e7eb; }
  h1,h2,h3,h4,h5,h6 { color:#f8fafc; }
  a { color:#60a5fa; }
  a:visited { color:#93c5fd; }
  a:hover, a:focus { color:#bfdbfe; }

  figcaption, small, .muted { color:#94a3b8; }
  h1, h2 {
    border-bottom: 2px solid #7a7a7a !important;  /* try #4a4a4a, #585858, or #6b6b6b */
    padding-bottom: .35em !important;
  }
  hr {
    background: #4a4a4a !important;
    height: 2px; border: 0;
  }

  /* code */
  pre { background:#0f172a; border:1px solid #1f2937; }
  :not(pre)>code { color:#e5e7eb; background:#0f172a; border:1px solid #1f2937; }

  /* tables / gallery text */
  table td, table th { color:#e5e7eb; }

  /* blockquote */
  blockquote { color:#e5e7eb; background:#111827; border-left-color:#60a5fa66; }
}

.video-container {
    display: flex;
    flex-direction: column;
    align-items: center;    /* Center horizontally */
    justify-content: center;
    margin: 0 auto;
    max-width: 100%;        /* Keep within page width */
  }

.video-container video {
    width: 100%;            /* Make responsive */
    max-width: 800px;       /* Limit size on large screens */
    height: auto;           /* Maintain aspect ratio */
    border-radius: 8px;     /* Optional: rounded corners */
  }



figcaption { text-align: center; }

/* data tables (not image grids): centered, padded, light rules */
table:not(.gallery):not(:has(img)) { border-collapse: collapse; margin: 16px auto; }
table:not(.gallery):not(:has(img)) th,
table:not(.gallery):not(:has(img)) td { padding: 6px 16px; border-bottom: 1px solid #e5e7eb; }
table:not(.gallery):not(:has(img)) th { border-bottom: 2px solid #cbd5e1; }
@media (prefers-color-scheme: dark) {
  table:not(.gallery):not(:has(img)) td { border-bottom-color: #3a3a40; }
  table:not(.gallery):not(:has(img)) th { border-bottom-color: #5a5a62; }
}
/* phone-width tweaks */
@media (max-width: 600px) {
  table:not(.gallery):not(:has(img)) th,
  table:not(.gallery):not(:has(img)) td { padding: 5px 6px; font-size: 0.9em; }
  figure img[style*="width"] { width: 85% !important; }
}

.back-link { margin: 0 0 22px; }
.back-link a { font-size: 0.9rem; text-decoration: none; }
.back-link a:hover { text-decoration: underline; }
</style>
<p class="back-link"><a href="/">&larr; Back to Projects</a></p>


# Windmill Tower Design (FEA)
### 525 ft Tower and Base Plate for a 9.25 MW Onshore Wind Turbine

<table class="gallery">
  <tr>
    <td><img src="../Windmill/turbine_model.webp" alt="Final wind turbine tower model"/></td>
    <td><img src="../Windmill/tower_drawing.webp" alt="Tower drawing with section cuts"/></td>
  </tr>
</table>

Designed a 525 ft tapered steel tower and bolted base plate for a 9.25 MW onshore wind turbine. The goal was to use as little steel as possible while meeting stress, deflection, buckling, fatigue and natural-frequency requirements at a site that swings from −10 °F to 115 °F.
The tower was sized with MATLAB hand calculations and a design-space sweep, then verified in ANSYS Workbench (shell FEA, eigenvalue buckling, modal analysis) and ANSYS APDL.

*ME 408: Computer Aided Engineering, The Cooper Union, Fall 2025. Three-person team project. My part: the hand calculations and design sweep, meshing and running the tower simulations, and part of the report. Teammates handled the base plate.*

### Design Requirements
- Carry a 245,000 lbf nacelle and three 15,000 lbf blades (425 ft rotor) at the top of the tower
- Wind speed: 70 mph operating, 135 mph extreme
- Site temperature: −10 °F to 115 °F
- Top deflection ≤ H/500 in normal wind and ≤ H/375 in extreme wind
- Stress factor of safety ≥ 1.65 on yield, and peak stress below the fatigue endurance limit
- Buckling factor of safety ≥ 8
- Natural frequency outside the rotor's 0.1–0.167 Hz (6–10 rpm) band, so the turbine can shut down safely after a blade detachment
- Fastener factor of safety ≥ 6


### Final Design
<div align="center">


| Parameter                     |           Value | Unit |
|-------------------------------|----------------:|:-----|
| Tower height                  |             525 | ft   |
| Outer diameter, base          |              40 | ft   |
| Outer diameter, top           |              20 | ft   |
| Wall thickness                |             4.2 | in   |
| Material                      | AISI 4140 steel | –    |
| Tower weight                  |           4,900 | tons |
| Base plate outer diameter     |              56 | ft   |
| Anchor bolts                  |             100 | –    |
| Bolt diameter                 |            6.75 | in   |
| Bolt hole thermal clearance   |               1 | in   |

</div>

<br><br>

### Hand Calculations and Design-Space Sweep
The tower was modeled as a cantilever with wind drag on the tower (distributed load) and on the rotor (point load at the hub), plus the moment from the rotor's 32 ft offset from the tower axis. The hand calculations covered compressive and bending stress, Euler buckling, top deflection, first-mode natural frequency, and thermal growth.

To minimize mass, the same checks were swept over outer diameters of 10–80 ft and wall thicknesses of 0.5–12 in. Every geometry that passed all the requirements was kept, and its mass was plotted:

![Tower mass heatmap against outer diameter and wall thickness](../Windmill/mass_heatmap.webp)

The lightest design the sweep found was a thin-walled tower about 80 ft across with a 1 in wall (star). In FEA it **failed buckling**. Euler column buckling, which the hand calculation checks, was not the limit: the thin wall buckled locally as a shell. Adding enough internal supports to fix that made it heavier than the chosen 40 ft, 4.2 in design (circle). There is a second infeasible region at thin walls that beam-theory hand calculations can't see.

#### Validating the Setup
Before simulating the tapered design, a straight 40 ft diameter, 4 in wall cylinder was run in Workbench and compared against the hand calculations:

<div align="center">

| Metric                  | Hand Calc | FEA  | Unit |
|-------------------------|----------:|-----:|:-----|
| Top deflection, normal  |      0.24 | 0.28 | ft   |
| Top deflection, extreme |      0.88 | 1.03 | ft   |
| Natural frequency       |      0.46 | 0.47 | Hz   |

</div>

The results agreed closely, so the same loads and supports were carried into the final model.

<br>

### Tower FEA (ANSYS Workbench)
- 2D shell mesh with 1 ft multizone quad elements (minimum element quality 0.848, maximum aspect ratio 1.39)
- Fixed base; nacelle and blade weight and rotor drag applied at the top; wind pressure along the tower; gravity
- Four load cases: normal and extreme wind, each at −10 °F and 115 °F, with thermal loading from a 52.5 °F installation temperature
- Cold air is denser, so extreme wind at −10 °F was the governing case

![Boundary conditions, extreme wind at −10 °F](../Windmill/bc_extreme_cold.webp){width=50%}

#### Deflection
<table class="gallery">
  <tr>
    <td><img src="../Windmill/deflection_extreme_hot.webp" alt="Deflection, extreme wind at 115 °F"/></td>
    <td><img src="../Windmill/deflection_extreme_cold.webp" alt="Deflection, extreme wind at −10 °F"/></td>
  </tr>
</table>

Top deflection in extreme wind reached 1.36 ft at −10 °F against a 1.40 ft limit, which made deflection the tightest requirement in the design. In normal wind it was 0.46 ft against a 1.05 ft limit.

#### Stress and Fatigue
![von Mises stress, extreme wind at −10 °F](../Windmill/stress_cold.webp){width=50%}

Peak von Mises stress was 26.3 ksi, a factor of safety of 3.6 on yield. That is well below the 70 ksi endurance limit of 4140 steel, so the tower has effectively infinite fatigue life.

#### Buckling
<table class="gallery">
  <tr>
    <td><img src="../Windmill/buckling_iso.webp" alt="First buckling mode, isometric view"/></td>
    <td><img src="../Windmill/buckling_detail.webp" alt="First buckling mode, detail near the base"/></td>
  </tr>
</table>

Eigenvalue buckling with the extreme-wind, −10 °F case as pre-stress gave a first-mode factor of safety of **50.7**, against 8 required. The mode shape is local shell wrinkling near the base, the same failure that ruled out the thin-walled tower from the sweep.

#### Natural Frequency
![First mode shape from pre-stressed modal analysis](../Windmill/modal.webp){width=50%}

Pre-stressed modal analysis put the first mode at 0.51 Hz, well above the 0.167 Hz top of the rotor's excitation band.

#### Thermal Growth
Between the 52.5 °F installation temperature and the site extremes, the top of the tower rises or drops 3.2 in (0.26 ft). The FEA matched the hand calculation exactly.

<br>

### Base Plate FEA
*Teammates' work, included for completeness.*

<table class="gallery">
  <tr>
    <td><img src="../Windmill/baseplate_drawing.webp" alt="Base plate drawing"/></td>
    <td><img src="../Windmill/baseplate_mesh.webp" alt="Base plate mesh with refinement around bolt holes"/></td>
  </tr>
</table>

- Loads at the tower base came from an APDL beam model (BEAM188) of the full tower under extreme wind
- A half model with a symmetry plane kept the run time down
- Multizone hex mesh at 4 in, refined to 1.2 in around each bolt hole
- Compression-only supports under the plate, inside the bolt holes, and at the washer faces, with the plate cold-soaked to −10 °F

<table class="gallery">
  <tr>
    <td><img src="../Windmill/baseplate_stress.webp" alt="Base plate von Mises stress"/></td>
    <td><img src="../Windmill/baseplate_fos.webp" alt="Base plate factor of safety"/></td>
  </tr>
</table>

Peak stress was 10.5 ksi at the tower-to-flange connection, for a minimum factor of safety of 9.0 in the plate and 2.85 on the weld (30 ksi design strength).

The flange grows or shrinks 0.31 in radially across the temperature range. Each bolt hole has 1 in of radial clearance, so thermal strain doesn't load the bolts.

<br>

### Results
<div align="center">

| Metric                          | Requirement           | Result    | Pass |
|---------------------------------|-----------------------|----------:|:----:|
| Top deflection, normal          | ≤ 1.05 ft (H/500)     |   0.46 ft | ✓ |
| Top deflection, extreme         | ≤ 1.40 ft (H/375)     |   1.36 ft | ✓ |
| Peak stress, extreme            | ≤ 57.6 ksi (FOS 1.65) |  26.3 ksi | ✓ |
| Peak stress vs endurance limit  | < 70 ksi              |  26.3 ksi | ✓ |
| Buckling factor of safety       | ≥ 8                   |      50.7 | ✓ |
| Natural frequency               | outside 0.1–0.167 Hz  |   0.51 Hz | ✓ |
| Fastener factor of safety       | ≥ 6                   | 7.7 (hand calc) | ✓ |
| Base plate factor of safety     | ≥ 1.65                |       9.0 | ✓ |

</div>

### Takeaways
- Beam-theory hand calculations miss local shell buckling, so the sweep's lightest design couldn't actually be built.
- Extreme-wind deflection, not stress, drove the final geometry.
- Splitting the structure into a tower model and a base plate model, connected by APDL beam reactions, kept each simulation small.

<br>

More information about this project in the [full report](https://drive.google.com/file/d/1-5WSvB5WNQlwNpneJfvLkyxx9BM18D8r/view?usp=sharing){target="_blank" rel="noopener"}
