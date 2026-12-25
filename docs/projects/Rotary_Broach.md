---
ogtitle: "Rotary Broach — Pavan Kapoor"
image: "https://pavankapoor.com/projects/covers/Rotary_Broach.jpg"
---

<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light dark">

<script>
  document.title = "Pavan Kapoor — Rotary Broach";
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



# Rotary Broach
### Intermediate Manual Machining Independent Study

<img src="../Rotary broach/Finished Assembly/RB1.JPG" alt="Finished rotary broach" style="max-width:500px;">

A compact rotary broach machined from raw steel bar on a manual lathe and mill, as part of the Intermediate Manual Machining Independent Study (EID-364A, spring 2026). It's four machined parts (locking ring, shank, body and spindle) running on two radial bearings and a thrust bearing. Held in a drill chuck, it cuts hexagonal holes in a spinning workpiece.

Solo project, built to the Hemingway Kits HK2570 compact rotary broach plans. I changed the shank design, taking the idea from Stefan Gotteswinter's build of the same kit.

## How It Works

The back face of the body is cut 1° off square, so the spindle and broach sit tilted 1° to the shank. The spindle spins freely on its bearings: when the broach touches the spinning workpiece, it turns along with it. Because of the tilt, only one edge of the cutter engages at a time, so the hex is cut out a little at a time instead of all at once.

![Assembly drawing with exploded view and section](../Rotary broach/assembly_drawing.webp)

![The machined parts laid out in assembly order, from shank to locking ring](../Rotary broach/web/parts_layout.jpg)

## Parts and Machining

| Part | Stock | Key operations |
|------|--------|------------------------|
| Locking ring | 7/8" steel bar | 52 TPI external thread single-pointed on the lathe, 10.2 mm bore, 16 mm face for the bearing race, two 1.6 mm spanner holes, faced flush once threaded into the body |
| Shank | 1" steel bar + 0.375" hardened dowel pin | Flange bored to 0.374" for a press fit, 4 mm locating slot, two 3.5 mm through-holes counterbored 4 mm deep |
| Body | 1" steel bar | Stepped bores for each bearing (11, 18 and 19 mm, each test-fitted), 52 TPI internal thread, 1° back face, 4 mm key slot, two M3 tapped holes |
| Spindle | 1" steel bar | Turned between a collet and a live center to 17.6, 12, 10 and 7 mm, reamed and bored to 8 mm for the broach, M4 cross-tapped for the set screw |

<table class="gallery">
  <tr>
    <td style="width:50%"><img src="../Rotary broach/web/ring_thread.jpg" alt="Locking ring in the 6-jaw chuck after the external thread and bore"/></td>
    <td style="width:50%"><img src="../Rotary broach/web/body_bore.jpg" alt="Boring and threading the body"/></td>
  </tr>
  <tr>
    <td><img src="../Rotary broach/web/body_1deg.jpg" alt="Setting the 1 degree face with a digital protractor"/></td>
    <td><img src="../Rotary broach/web/body_tap.jpg" alt="Tapping the M3 holes in the body's back face"/></td>
  </tr>
</table>

The 1° face was the riskiest setup, coming after most of the body's machining was done. I set the angle roughly with a digital protractor, then checked and adjusted it with a dial indicator. The body was already at length, so I painted the face with layout blue and skimmed it with a 1/2" end mill only until the blue just disappeared. I adjusted the key slot width until it was a tight fit on the shank's slot. The two M3 holes are offset 0.7 mm toward the high side of the face.

### Shank: Design Change

The plans have a one-piece mild steel shank, but the shank takes a beating from being clamped in a drill chuck. I bored the flange to 0.374" instead and pressed in a 0.375" hardened steel dowel pin, salvaged from a broken roundover bit. The flange is 12.7 mm thick instead of 6.5 mm to give the press fit more area. That way the features are machined in easy-to-cut mild steel, and the part the chuck grips is hardened. I added Loctite to the bore as a backup. The press was started with the mill quill and finished in the vise.

<table class="gallery">
  <tr>
    <td style="width:50%"><img src="../Rotary broach/web/shank_press.jpg" alt="Pressing the dowel pin into the shank flange"/></td>
    <td style="width:50%"><img src="../Rotary broach/web/shank_cbore.jpg" alt="Shank flange after counterboring"/></td>
  </tr>
  <tr>
    <td><img src="../Rotary broach/web/spindle_turn.jpg" alt="Turning the spindle supported by a live center"/></td>
    <td><img src="../Rotary broach/web/spindle_done.jpg" alt="Finished spindle"/></td>
  </tr>
</table>

## Using It

To test it, I mounted the broach in the tailstock drill chuck and cut a hex in a brass part spinning in the lathe. I first drilled a pilot hole and added a lead-in chamfer.

<table class="gallery">
  <tr>
    <td style="width:50%"><img src="../Rotary broach/broach_in_TS.JPG" alt="Rotary broach mounted in the drill chuck"/></td>
    <td style="width:50%"><img src="../Rotary broach/Pilot_hole.JPG" alt="Pilot hole with lead-in chamfer"/></td>
  </tr>
  <tr>
    <td><img src="../Rotary broach/broach_in_use.jpg" alt="Rotary broach cutting the brass part"/></td>
    <td><img src="../Rotary broach/Hex_cut.JPG" alt="Broached hexagonal hole"/></td>
  </tr>
  <tr>
    <td><img src="../Rotary broach/hex_key.JPG" alt="Allen key test-fit in the broached hex hole"/></td>
    <td><img src="../Rotary broach/hex_chip.JPG" alt="Chips from the hex broach at the bottom of the hole"/></td>
  </tr>
</table>

The hex came out clean, and an Allen key fits it. The last photo shows the chips the broach left at the bottom of the hole.

## What Went Wrong

- **Locking ring, attempt 1:** I didn't disengage the threading tool before backing the carriage out, which destroyed the threads.
- **Locking ring, attempt 2:** I didn't lock the Z axis while parting. Cutting forces made it drift and the part came out too short. The third one worked.
- **Thread depth:** I wasn't sure whether the thread depth was radial or diametral, so I cut the external thread to 0.007" deep instead of 0.0145". I made up for it on the body by opening the internal thread's minor diameter to 0.7725" so the ring still threads in.

## Takeaways

- Lots of parts with tight fits. Test-fitting each bearing as its bore was cut kept errors from stacking up.
- The riskiest setups, like the 1° face, come last, when a mistake costs the most machining time. Those deserve the most care.
- The tool works: it cuts clean hex holes, so I can now make custom hardware.

More information about this project in the [full report](https://drive.google.com/file/d/12k7lvhOsZVkHeWcsfHF24WQQF1rhIih_/view?usp=sharing){target="_blank" rel="noopener"}
