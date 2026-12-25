---
ogtitle: "Turducken Thermal Simulation — Pavan Kapoor"
description: "Transient thermal FEA"
image: "https://pavankapoor.com/projects/covers/Turducken_Thermal_Simulation_FEA.jpg"
---

<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light dark">

<script>
  document.title = "Pavan Kapoor — Turducken Thermal Simulation (FEA)";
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


# Turducken Thermal Simulation (FEA)
### Heated Skewers to Cook a Turducken Faster with Less Burning

<div class="video-container">
  <video src="../Turducken/anim_skewer.mp4" autoplay loop muted playsinline></video>
</div>

Designed a pair of heated skewers and simulated cooking a turducken (a turkey stuffed with a duck-and-chicken layer and vegetable stuffing) in ANSYS Transient Thermal. The goal was to fully cook the turkey while burning as little of it as possible.
With two skewers, cook time dropped from **6 h 20 min to 4 h 15 min**, and the burnt volume dropped from **44.8% to 23.7%**.

*ME 408: Computer Aided Engineering, The Cooper Union, Fall 2025. Four-person team project. My part: meshing both models in HyperMesh, running the transient simulations and iterating on skewer heat output, placement and cook time, and calculating the burnt percentage from element data exported out of APDL. Teammates handled the material property model, the hand calculations and the skewer drawing.*

### Design Requirements
- Turkey starts fully refrigerated at 42 °F
- Cooked when no point in the turkey is below 165 °F; any region above 300 °F counts as burnt
- Oven between 350 °F and 550 °F, with at most two temperature settings
- Up to two identical skewers, each rejecting a constant heat rate and switched on or off at most once
- Skewer cross-section no larger than 1/2 in in any direction, so it fits a home kitchen


### Skewer Design
![Engineering drawing of the skewer](../Turducken/skewer_drawing.webp)

- Ø0.49 in stainless steel shaft with a 10.63 in heating element and a pointed tip
- Two grooves mark the insertion depth for each position, so the identical skewers are interchangeable
- Skewer 1 goes in through the back of the turkey into the stuffing; skewer 2 goes across, just above the wings
- Each skewer puts out 90 BTU/h (about 26 W) for the whole cook, with the oven held at 350 °F

<br>

### Hand Calculations
A 1-D lumped-capacitance model through the stuffing, ducken and turkey layers predicted about 7 hours to cook with oven heat alone, which set the baseline to beat in 3-D.

<table class="gallery">
  <tr>
    <td style="width:40%"><img src="../Turducken/layers.webp" alt="Turducken layer schematic for the 1-D model"/></td>
    <td style="width:60%"><img src="../Turducken/bulk_temps.webp" alt="Predicted bulk temperatures of each layer"/></td>
  </tr>
</table>

<br>

### Mesh (HyperMesh)
- Half model with a symmetry plane, since the skewer layout is symmetric
- Quad/tri surface mesh, then boundary layers plus tetrahedra for the volume, with SOLID70 thermal elements
- At least two boundary-layer elements at every interface between turkey, ducken and stuffing, so the temperature jump across each material boundary is resolved
- Surface elements around the skewer holes at half the size used elsewhere

<table class="gallery">
  <tr>
    <td rowspan="2" style="width:53%"><img src="../Turducken/mesh_skewer.webp" alt="Skewer model mesh, section view"/></td>
    <td style="width:47%"><img src="../Turducken/mesh_noskewer.webp" alt="Baseline model mesh without skewers"/></td>
  </tr>
  <tr>
    <td><img src="../Turducken/mesh_boundary_layer.webp" alt="Boundary layer around a skewer hole"/></td>
  </tr>
</table>

![Elements with aspect ratio above 6 in the skewer model](../Turducken/mesh_skewer_ar.webp){width=75%}

The baseline mesh has 601,217 elements, and only 15 have an aspect ratio above 6. In the skewer model, 0.2% of elements are above 6, clustered around the skewer holes.

<br>

### Simulation (ANSYS Transient Thermal)
![Boundary conditions for the skewer model](../Turducken/bc_skewer.webp)

- Starts at 42 °F; the oven steps to 350 °F after 1 s
- Convection at 1.23 BTU/hr·ft²·°F (oven with the fan off) and radiation with an emissivity of 0.6, both to 350 °F
- Skewers modeled as a heat flow on the hole surfaces, 90 BTU/h each
- Each run continued until the coldest element in the turkey reached 165 °F

I ran both models and then iterated on skewer heat output, placement and cook time to bring the burnt percentage down.

#### Results: Without vs With Skewers
<table class="gallery">
  <tr>
    <th>Without skewers (6 h 20 min)</th>
    <th>With skewers (4 h 15 min)</th>
  </tr>
  <tr>
    <td><video src="../Turducken/anim_noskewer.mp4" autoplay loop muted playsinline style="width:100%; border-radius:6px;"></video></td>
    <td><video src="../Turducken/anim_skewer.mp4" autoplay loop muted playsinline style="width:100%; border-radius:6px;"></video></td>
  </tr>
  <tr>
    <td><img src="../Turducken/temp_noskewer.webp" alt="Temperature at the end of cooking without skewers"/></td>
    <td><img src="../Turducken/temp_skewer.webp" alt="Temperature at the end of cooking with skewers"/></td>
  </tr>
</table>

Without skewers, the center is the last to cook, so the outer turkey sits in a 350 °F oven long enough to burn. The skewers heat the center from the inside, so the oven time, and with it the outer burning, comes down.

<table class="gallery">
  <tr>
    <td><img src="../Turducken/top_skewer1.webp" alt="Top section through skewer 1"/></td>
    <td><img src="../Turducken/top_skewer2.webp" alt="Top section through skewer 2"/></td>
  </tr>
</table>

![Temperature through the turkey, showing the hottest and coldest points](../Turducken/temp_max.webp)

The cold spots end up between the two skewers, and the hottest material (548 °F) is right against the heating elements.

<br>

### Burnt Percentage (APDL + MATLAB)
ANSYS doesn't report how much of each material is above a temperature, so I exported the temperature, volume and material of every element at the final time step through APDL. A MATLAB script then looked up each element's density at its temperature, giving its mass, and summed the volume and mass above 300 °F for each material.

<div align="center">

| Burnt (by volume)     | Without Skewers | With Skewers |
|-----------------------|----------------:|-------------:|
| Turkey                |           65.3% |    **29.7%** |
| Ducken                |              0% |         4.3% |
| Stuffing              |            4.5% |        23.9% |
| **Whole turducken**   |       **44.8%** |    **23.7%** |
| Whole turducken, by mass |        44.1% |        23.9% |
| **Cook time**         |  **6 h 20 min** | **4 h 15 min** |

</div>

Burnt turkey dropped by more than half. The trade-off is the stuffing, which goes from 4.5% to 23.9% burnt because skewer 1 runs right through it.

<br>

### Customer Instructions
<img src="../Turducken/manual.webp" alt="Turducken skewer instruction sheet" style="width:520px;"/>

<br>

### Takeaways
- Treating each layer as homogeneous ignores skin and uneven fat, which would change local heating.
- Adding heat from the inside trades burnt turkey for burnt stuffing, so where the skewers go matters as much as how much heat they put out.

More information about this project in the [full report](https://drive.google.com/file/d/1jCSM1BpuHARLJvr6aD05eFfHcWGtPmnc/view?usp=sharing){target="_blank" rel="noopener"}

<br>
