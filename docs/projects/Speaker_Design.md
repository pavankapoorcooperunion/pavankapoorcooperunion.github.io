---
ogtitle: "Speaker Design — Pavan Kapoor"
description: "3D printed ported desktop speaker, modeled and tested in an anechoic chamber"
image: "https://pavankapoor.com/projects/covers/Speaker_Design.jpg"
---

<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light dark">

<script>
  document.title = "Pavan Kapoor — Speaker Design";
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



# Speaker Design

<table class="gallery">
  <tr>
    <td style="width:50%"><img src="../Speaker/speaker_front.jpg" alt="Finished 3D printed desktop speaker"/></td>
    <td style="width:50%"><img src="../Speaker/cad_section.webp" alt="Section view of the enclosure CAD with the integrated port"/></td>
  </tr>
</table>

<p style="text-align:center;"><em>Finished speaker (left) and a section of the enclosure CAD showing the integrated port (right).</em></p>

A ported desktop speaker built around a single 3" full-range driver. I measured the driver myself, sized the enclosure and port with an equivalent circuit model, and 3D printed the enclosure in one piece.

Solo final project for ME 493 (Electroacoustic Transducer Design), fall 2026.

| | |
|---|---|
| **Driver** | Dayton Audio PC83-4, 3" full-range |
| **Enclosure** | 3.53 L net volume, printed in one piece in PLA |
| **Port** | 25 mm diameter × 85 mm long, tuned to about 70 Hz |
| **Print** | Bambu Lab P1S, 0.6 mm nozzle, 10 h 44 min, 800 g |
| **Parts cost** | $136, including the amplifier |

## Driver Parameters

I measured the driver's impedance in free air with an NI USB-4431 DAQ and a sine sweep, then repeated the sweep with known masses added to the cone to separate the moving mass from the suspension compliance.

| Parameter | Measured | Datasheet |
|---|---|---|
| Resonance, f₀ | 106 Hz | 80.1 Hz |
| Total Q, Qₜ | 0.588 | 0.54 |
| Compliance, Cₘ | 0.618 mm/N | 1.47 mm/N |
| Voice coil resistance, Rₑ | 5.40 Ω | 3.9 Ω |

The Q values matched the datasheet within about 9%. The new driver's suspension was much stiffer than the datasheet's broken-in value, which raised the resonance by 26 Hz. I used the measured values for the design.

## Enclosure and Port Tuning

The circuit model puts the driver, the air in the box and the port into one acoustic circuit. I varied the box volume and the port's diameter and length in the model to get the flattest response that would still print.

![Modeled response of the final design: flat within a few dB from about 100 Hz to 4 kHz](../Speaker/tuned_response.webp)

Printing in one piece shaped the design. The enclosure prints driver-face down inside the printer's 256 mm build volume. The port has to be straight, so the enclosure depth limits its length. Fillets are cut off at a 55° overhang so they print without supports.

<table class="gallery">
  <tr>
    <td style="width:50%"><img src="../Speaker/enclosure_printed.jpg" alt="3D printed enclosure"/></td>
    <td style="width:50%"><img src="../Speaker/enclosure_fluff.jpg" alt="Acoustic fill inside the enclosure"/></td>
  </tr>
</table>

<p style="text-align:center;"><em>Printed enclosure (left) and acoustic fill inside before closing it up (right).</em></p>

The driver and terminal cup bolt into M4 heat-set inserts, and their gaskets seal the enclosure.

## Testing

<table class="gallery">
  <tr>
    <td style="width:33%"><img src="../Speaker/impedance_setup.jpg" alt="Driver impedance measurement setup"/></td>
    <td style="width:33%"><img src="../Speaker/turntable.jpg" alt="Speaker on the turntable in the anechoic chamber"/></td>
    <td style="width:33%"><img src="../Speaker/anechoic_mic.jpg" alt="Measurement microphone in the anechoic chamber"/></td>
  </tr>
</table>

<p style="text-align:center;"><em>Driver impedance measurement (left), and the speaker on a turntable facing the microphone in the anechoic chamber (center, right).</em></p>

In the anechoic chamber, I measured the on-axis frequency response with the microphone about 2 m away. Then I rotated the speaker from 0° to 180° in 5° steps to measure directivity.

![Measured on-axis response compared with the circuit model](../Speaker/measured_vs_model.webp)

- **Low end:** the port peak around 60–70 Hz and the dip after it show up where the model predicts, though the peak is smaller.
- **Midrange:** roughly flat from about 110 Hz to 4 kHz, as modeled. The 6 dB rise between 150 Hz and 1 kHz is the baffle step, which the model leaves out.
- **Highs:** above 7 kHz the cone stops moving as a rigid piston. The response rises instead of rolling off, with a notch near 13 kHz.

![Directivity in octave bands, normalized to the on-axis level](../Speaker/directivity.webp)

The speaker radiates almost equally in all directions up to 250 Hz. Above 500 Hz it gets more directional, and at 8–16 kHz the level falls off within 30° of on-axis. That's fine for a desktop speaker aimed at one listener.

A tweeter and crossover would be the biggest improvement for a next version.

More information about this project in the [full report](https://drive.google.com/file/d/10pRXsHDVOavPnKEsAccid8AAMq5XLmIK/view?usp=sharing){target="_blank" rel="noopener"}
