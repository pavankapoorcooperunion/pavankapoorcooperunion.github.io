---
ogtitle: "Automotive Heat Exchanger CFD — Pavan Kapoor"
description: "Oil-to-air heat exchanger design"
image: "https://pavankapoor.com/projects/covers/Automotive_Heat_Exchanger_CFD.jpg"
---

<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light dark">

<script>
  document.title = "Pavan Kapoor — Automotive Heat Exchanger CFD";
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



# Automotive Heat Exchanger CFD

![Complete radiator: air duct (blue) feeding the heat exchanger (gray), with oil winding through copper pipes (orange)](../HEX_CFD/radiator_render.webp)

An air-cooled engine oil radiator, designed with hand calculations and simulated in ANSYS Fluent. Air from an intake at the front of the car flows through a curved duct into a heat exchanger, where it cools oil running through one long copper pipe. The simulations show the design cooling 6 gallons of oil per minute from 350 °F to 236.8 °F at 27 mph, under the 240 °F limit.

Five-person team project for ME 407 (Computational Fluid Dynamics), spring 2025. My part: the hand calculations, CAD, meshing and simulations. Teammates also ran some of the simulations and wrote most of the report.

## Design Requirements

- Cool up to 6 gpm of engine oil from 350 °F to at most 240 °F
- Work with 110 °F air at a minimum car speed of 27 mph
- Duct runs from a 20" × 10" intake to a heat exchanger 60" back and 36" to the side
- Heat exchanger inlet under 36" in width and height, and under 275 in² in area

## Design

![Heat exchanger drawing](../HEX_CFD/hex_drawing.webp)

- **Duct:** aluminum, constant 20" height. It widens from 10" to 13.75" while curving smoothly through the offset, to keep bend losses low.
- **Heat exchanger:** a 13.75" × 20" aluminum box, 12 ft long, built from 12 identical 1 ft sections.
- **Oil pipe:** one continuous 1/2" square copper pipe, 275 ft long in total. Square pipe gives more surface area than round. The pipe winds up and down each section through 180° bends with a 1" radius. The bends set up Dean vortices that mix the oil and break up the thermal boundary layer at the wall.
- **Size:** about 17 ft long overall, 588 lb dry.

## Hand Calculations

We first ran an energy balance for the oil-side heat load: about 142,000 BTU/hr, taking the oil all the way down to 240 °F. Then we built a thermal circuit through the oil film, the copper wall and the air film to find the pipe length:

- **Air side:** turbulent (Re ≈ 211,000 at the heat exchanger inlet). We used the Gnielinski correlation, giving h ≈ 123 BTU/hr·ft²·°F.
- **Oil side:** laminar (Re ≈ 743). We used Nu = 4.36 for constant heat flux.
- **Result:** about 331 ft of pipe for the required temperature drop.

An NTU estimate predicted 45.8% effectiveness. The hand calculations set the starting size, and the simulations decided where to stop adding pipe.

## Simulation Approach

Simulating the whole heat exchanger at once risked hours of compute that might not converge or might miss the target. Instead we modeled it as 12 one-foot submodels in series:

1. Solve one section.
2. Export the air and oil outlet velocity and temperature profiles.
3. Use them as the inlet conditions for the next section.
4. Repeat until the oil leaves below 240 °F.

A failed run cost one section's time, not the whole model's. The oil crossed the limit after 12 sections, at 275 ft of pipe.

![Pipe and air mesh around a 180° bend](../HEX_CFD/mesh_pipe.webp)

- **Mesh:** MultiZone hex/prism. Elements are 0.1" in the pipe and the air around it and 0.4" away from the pipe, with inflation layers on the pipe and heat exchanger walls.
- **Physics:** energy on, k-epsilon with enhanced wall treatment, COUPLED pressure-velocity, second-order pressure and momentum.
- **Boundary conditions:** a 39.6 ft/s (27 mph) air inlet to the duct and a 7.7 ft/s oil inlet at 350 °F. Copper and aluminum walls are modeled with shell conduction.

## Results

![Velocity vectors along the duct (left) and at the outlet (right)](../HEX_CFD/duct_velocity.webp)

The duct delivers air to the heat exchanger at 30.6 ft/s, close to the 28.8 ft/s from conservation of mass.

![Temperature in submodels 1, 4, 8 and 12 (left to right, top to bottom). Submodel 12 uses a different color scale.](../HEX_CFD/temp_contours.webp)

The oil-side temperature drop shrinks section by section: 16.1 °F in the first section, 5.7 °F in the last.

| | Hand calculation | Simulation |
|---|---|---|
| Oil outlet temperature | 258.6 °F | 236.8 °F |
| Oil temperature drop | 91.4 °F | 113.2 °F |
| Pipe length needed | 331 ft | 275 ft |
| Oil pressure drop | 3.67 × 10⁴ lbf/ft² | 5.22 × 10⁴ lbf/ft² |
| Effectiveness | 45.8% | 47.3% |

The hand calculation was conservative: the simulation met the target with 17% less pipe. That makes sense, since the hand calculation ignores the extra mixing from Dean vortices in the bends. The simulated oil pressure drop came out higher than the calculated one. The hand calculation assumes fully developed flow and uses a textbook loss coefficient for each bend, while the CFD resolves the separation and turbulence around them.

## Takeaways

- Splitting the model into submodels traded some manual setup for much less risk of throwing away a long run.
- Hand calculations set the starting size, and simulation trimmed it.
- Air-side convection limits the heat transfer. Fins on the pipes would be the next step to shrink and lighten the design.

More information about this project in the [full report](https://drive.google.com/file/d/1VCqYSP_IjIPGORkPQzzPSxOdVdTBt5YO/view?usp=sharing){target="_blank" rel="noopener"} and the [original assignment](https://drive.google.com/file/d/1451Hp0TVWpOrE3E7IqUipj_E0lH5_nzk/view?usp=sharing){target="_blank" rel="noopener"}.
