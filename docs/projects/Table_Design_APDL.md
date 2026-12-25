---
ogtitle: "Table Design in APDL — Pavan Kapoor"
description: "Structural design and analysis in ANSYS APDL"
image: "https://pavankapoor.com/projects/covers/Table_Design_APDL.jpg"
---

<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light dark">

<script>
  document.title = "Pavan Kapoor — Table Design in APDL";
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



# Table Design in APDL (FEA)

![Von Mises stress from below, with a 1112 N point load in one quadrant](../Table_APDL/stress_q1_bottom.webp)

The frame, legs and support plate for a stone-topped executive desk, sized with hand calculations and checked with a beam-and-shell FEA model in ANSYS APDL. The final design meets every requirement, with a stress factor of safety of 3.2 and a buckling factor of safety of 17.9.

Three-person team project for ME 408 (Computer Aided Engineering), fall 2025. I contributed to most of it, from the hand calculations through the APDL model and load cases.

## Design Requirements

- 3 m × 2 m stone top (275.4 kg) on a support plate, perimeter frame with cross diagonals, and four 1.2 m legs
- Carry the dead load plus a 1112 N point load anywhere on the top
- Factor of safety of 1.75 on yield and 4 on buckling

## Hand Calculations

We chose 304 stainless steel (215 MPa yield) for the support plate and frame. It's the densest of the available materials but has the highest yield strength, and it avoids rust and moisture problems.

The hand calculations gave starting sizes. We treated the plate and frame diagonals as beams under the stone, the plate's own weight and the point load. For the worst case on a leg, we put the point load directly above it, giving 2700 N in compression. Sizing for buckling used an effective length factor of 2.5, more conservative than the usual 2.2 for a fixed-free column. That set a minimum moment of inertia of 1.97 × 10⁻⁸ m⁴, which a 2" × 2" × 1/4" leg covers easily.

## APDL Model

<table class="gallery">
  <tr>
    <td style="width:50%"><img src="../Table_APDL/bc_lines.webp" alt="Line model with numbered legs"/></td>
    <td style="width:50%"><img src="../Table_APDL/mesh.webp" alt="Meshed table"/></td>
  </tr>
</table>

- **Elements:** BEAM188 for the legs and frame, SHELL181 for the support plate, 0.02 m global element size.
- **Supports:** the feet are restrained just enough to stop rigid-body motion. Leg 1 is fixed in x, y and z, leg 2 in x and z, leg 3 in y and z, and leg 4 in z only.
- **Loads:** gravity plus a 450 Pa pressure on the plate for the stone. The 1112 N point load was run in three spots: the center, quadrant one and quadrant two.

![Dead load applied as pressure on the support plate](../Table_APDL/dead_load.webp){width=75%}

## Iteration: Plate Thickness

The first model used a 1/8" support plate. It passed under the dead load, but the point load in quadrant one pushed the plate to 243 MPa, above the 122 MPa allowable and above yield. Doubling the plate to 1/4" fixed it.

![1/8" plate with the quadrant one point load: 243 MPa peak, over yield](../Table_APDL/prelim_point_stress.webp){width=75%}

## Results

<table class="gallery">
  <tr>
    <td style="width:50%"><img src="../Table_APDL/deform_dead.webp" alt="Displacement under dead load"/></td>
    <td style="width:50%"><img src="../Table_APDL/stress_dead.webp" alt="Von Mises stress under dead load"/></td>
  </tr>
  <tr>
    <td><img src="../Table_APDL/stress_center.webp" alt="Von Mises stress, point load at center"/></td>
    <td><img src="../Table_APDL/stress_center_bottom.webp" alt="Von Mises stress from below, point load at center"/></td>
  </tr>
  <tr>
    <td><img src="../Table_APDL/stress_q1.webp" alt="Von Mises stress, point load in quadrant one"/></td>
    <td><img src="../Table_APDL/stress_q2_bottom.webp" alt="Von Mises stress from below, point load in quadrant two"/></td>
  </tr>
</table>

| Load case | Max deflection | Max von Mises | Buckling FOS (mode 1) |
|---|---|---|---|
| Dead load | 6.7 mm | 25.6 MPa | n/a |
| + point load, center | 11.6 mm | 57.2 MPa | 21.1 |
| + point load, quadrant 1 | 10.3 mm | 66.4 MPa | 18.2 |
| + point load, quadrant 2 | 11.4 mm | 60.7 MPa | 17.9 |

The worst stress is 66.4 MPa, a factor of safety of 3.2 against the 1.75 required. The lowest buckling factor is 17.9 against the 4 required. Under the dead load alone, the center of the table drops 4.4 mm.

With a point load, the largest deflection always shows up at leg 4. That comes from the supports, not the structure: leg 4 is only held vertically, so its foot slides. A real table's feet aren't pinned in any direction, so actual deflection would be somewhat larger.

| Part | Section |
|---|---|
| Legs | 2" × 2" × 1/4" tube |
| Frame | 2" × 1.5" × 1/8" tube |
| Support plate | 1/4" plate |

## Takeaways

- The point load, not the stone's weight, drove the plate thickness. The 1/8" plate looked fine until we added the point load.
- The 678 kg design has a lot of margin, especially in buckling, so the legs and frame could be lightened in another iteration.
- Supports that only stop rigid-body motion still shape the results. Know which displacements come from the constraints.

More information about this project in the [full report](https://drive.google.com/file/d/1dQCCjXycUBAJTBsOkgYJsitW8fW3preJ/view?usp=sharing){target="_blank" rel="noopener"}
