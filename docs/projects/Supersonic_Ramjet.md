---
ogtitle: "Supersonic Ramjet Engine — Pavan Kapoor"
description: "2D hydrogen ramjet for Mach 2.75–3.25, designed in MATLAB"
image: "https://pavankapoor.com/projects/covers/Supersonic_Ramjet.jpg"
---

<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light dark">

<script>
  document.title = "Pavan Kapoor — Supersonic Ramjet Engine";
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



# Supersonic Ramjet Engine

![Stylized profile at Mach 3.25, colored by static temperature. The combustor is cut shorter (break marks) to fit.](../Ramjet/profile.webp)

![Full-length profile to scale. Black: body. Blue: cowl. Red dashed: oblique shock. Magenta: normal shock. Thin blue: nozzle characteristics.](../Ramjet/profile_full.webp)

A 2D hydrogen-fueled ramjet designed for flight at Mach 2.75–3.25 at 55,000 ft. I wrote two MATLAB scripts: one sizes the engine station by station at Mach 3.25, and the other runs that fixed geometry across the full Mach range.

Solo final project for ME 433 (Rocket Science), fall 2026.

| | |
|---|---|
| **Fuel** | Hydrogen, equivalence ratio 0.4 at the design point |
| **Size** | 60.4 m long, 3.91 m high, 500 kg/s of air per meter of depth |
| **Net thrust** | 137 kN at Mach 2.75 to 253 kN at Mach 3.25, per meter of depth |
| **Fuel flow** | 2.90 to 5.83 kg/s of H₂ |

## Design, Station by Station

| Section | Model | Result at Mach 3.25 |
|---|---|---|
| Inlet | Single 20° ramp, oblique shock on the cowl lip, then a normal shock | Mach 0.554 into the diffuser, 50% stagnation pressure recovery |
| Diffuser | Quasi-1D isentropic | Mach 0.224 into the flameholder, 10.3 m long |
| Flameholder | Given pressure drop, ΔP/P = 0.81γM² | 5.3% stagnation pressure loss |
| Combustor | Rayleigh flow, given burn time model | 33.5 m long, sized at Mach 2.75 |
| Converging section | Quasi-1D isentropic, choked throat | 2.73 m throat height |
| Nozzle | 2D method of characteristics, 40 characteristics | Exit Mach 1.66 |

The burn time grows quickly at lower pressure and temperature. At Mach 2.75 the fuel needs 132 ms to burn instead of 56 ms, so the slowest case sets the combustor length.

![Minimum-length nozzle designed with the method of characteristics](../Ramjet/moc_nozzle.webp)

## Axial Distributions

<table class="gallery">
  <tr>
    <td style="width:50%"><img src="../Ramjet/dist_pressure.webp" alt="Pressure vs axial position"/></td>
    <td style="width:50%"><img src="../Ramjet/dist_temperature.webp" alt="Temperature vs axial position"/></td>
  </tr>
  <tr>
    <td style="width:50%"><img src="../Ramjet/dist_stag_pressure.webp" alt="Stagnation pressure vs axial position"/></td>
    <td style="width:50%"><img src="../Ramjet/dist_stag_temperature.webp" alt="Stagnation temperature vs axial position"/></td>
  </tr>
</table>

<p style="text-align:center;"><em>Pressure, temperature, stagnation pressure and stagnation temperature along the engine at Mach 2.75, 3.00 and 3.25.</em></p>

Stagnation pressure drops only at the shocks, the flameholder and the combustor. Stagnation temperature rises only in the combustor.

## Performance Across Mach Numbers

With the geometry fixed, the fuel flow at each Mach number is set to keep the nozzle at its design entrance Mach number.

| Flight Mach | Air (kg/s) | H₂ (kg/s) | Equivalence ratio | Net thrust (kN) |
|---|---|---|---|---|
| 2.75 | 373 | 2.90 | 0.267 | 137 |
| 3.00 | 435 | 4.18 | 0.330 | 191 |
| 3.25 | 500 | 5.83 | 0.400 | 253 |

![Net thrust per meter of depth across the flight Mach range](../Ramjet/thrust.webp)

Thrust nearly doubles across the range: the fixed inlet captures more air, and each kilogram of air can take more heat.

The model is inviscid, so friction in the long combustor would cut into these numbers. The peak temperature of 1960 K is also above the melting point of titanium. Several weaker oblique shocks in the inlet would recover more than 50% of the stagnation pressure and would be the first improvement.

More information about this project in the [full report](https://drive.google.com/file/d/1jLESGS6L1eDNfhfN9Z1PJxEiFuJ-RYTS/view?usp=sharing){target="_blank" rel="noopener"}
