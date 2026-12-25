---
ogtitle: "Autonomous Mobile Robot — Pavan Kapoor"
description: "Mecanum robot that finds an IR target, shoots a ping pong ball, and docks itself"
image: "https://pavankapoor.com/projects/covers/Autonomous_Mobile_Robot.jpg"
---

<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light dark">

<script>
  document.title = "Pavan Kapoor — Autonomous Mobile Robot";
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



# Autonomous Mobile Robot

<table class="gallery">
  <tr>
    <td style="width:50%"><img src="../AMR/robot_photo.jpg" alt="Finished autonomous mobile robot in the arena"/></td>
    <td style="width:50%"><img src="../AMR/cad_assembly.webp" alt="Full CAD assembly of the robot"/></td>
  </tr>
</table>

<p style="text-align:center;"><em>Finished robot in the arena (left) and the full CAD assembly (right).</em></p>

An autonomous robot built for the 2026 Cooper Union Robot Tank Battle. On each run it leaves its home dock, drives around randomly placed obstacles, finds the opponent's IR beacon, fires a ping pong ball at it, and backs into its dock to be reloaded by hand. No map is allowed and nothing can be sent to the robot during a run.

Team project for ME 412 (Autonomous Mobile Robots), fall 2026.

| | |
|---|---|
| **Size limit** | 1 ft × 1 ft × 10 in |
| **Drive** | Four 12 V encoded worm-gear motors, 97 mm Mecanum wheels |
| **Sensing** | Six VL53L0X time-of-flight sensors, three IR phototransistors, MPU-6050 IMU |
| **Launcher** | Machined aluminum flywheel on a 775 motor, servo release gate |
| **Controller** | ESP32-S3, C with ESP-IDF and FreeRTOS |
| **Parts cost** | $137.23 |

## Mechanical Design

![](../AMR/exploded.webp){alt="Exploded view of the four chassis layers, launcher and top hat" style="width:70%"}

The chassis is four 3D printed PLA layers held together with brass heat-set inserts, so the upper layers come off for battery swaps and wiring fixes.

- **Bottom layer:** motors, battery and motor driver, kept low for a low center of gravity. Corner cutouts tuck the wheels inside the footprint.
- **Middle layer:** a sensor ring with angled pockets for the distance and IR sensors, above the wheels.
- **Top layer:** closes the electronics bay and gives a rigid deck for the launcher.
- **Launcher and top hat:** a fixed chute that holds one ball, plus the plate that carries the competition IR beacon.

The robot aims by turning the whole chassis instead of using a turret. The motor couplers were machined from stainless hex stock because printed couplers strip under Mecanum loads and hard reversals.

<table class="gallery">
  <tr>
    <td style="width:50%"><img src="../AMR/launcher.webp" alt="Launcher chute and servo gate highlighted in CAD"/></td>
    <td style="width:50%"><img src="../AMR/flywheel.webp" alt="Machined aluminum flywheel highlighted in CAD"/></td>
  </tr>
</table>

<p style="text-align:center;"><em>Gravity-fed launcher chute with servo gate (left) and the lathe-turned aluminum flywheel (right).</em></p>

The flywheel was turned on a lathe for balance at high RPM, and its mass keeps it from bogging down when the ball drops in. This gave flat, repeatable shots under the 1 ft height limit.

## Sensing and Control

![](../AMR/sensor_layout.webp){alt="Top-down layout of the six distance sensor directions and three IR sensors" style="width:55%"}

Background tasks read every sensor and keep the latest values in memory, while a 4 Hz decision loop picks what to do: shoot, avoid, cruise, or go home. A watchdog stops the wheels if drive commands ever stall.

![](../AMR/state_flow.webp){alt="Match flow: start, side-step, hunt, shoot, go home"}

- **Avoiding obstacles:** the robot commits to one turn direction and uses separate blocked (310 mm) and clear (400 mm) thresholds, so it doesn't twitch back and forth along a wall.
- **Targeting:** the distance sensors' own IR reflects off white walls, so IR readings are split into tiers. Weak readings spin up the flywheel, medium ones fire only with clear space ahead, and strong ones fire right away. Shots facing within ±40° of our own wall are blocked.
- **Docking:** wheel slip makes encoder odometry drift, so the robot backs toward its home wall on gyro heading, slides along the wall until the rear IR sensor finds the home beacon, and checks three conditions before calling itself docked.

## Testing and Results

The biggest early problem was the ESP32 browning out and the motor driver locking the I²C bus whenever the motors reversed. Moving the motor driver onto its own bus and powering the ESP32 from a separate supply fixed both. Other fixes from bench and arena testing:

- Slowed motor commands to 4 Hz after the driver dropped direction changes at 50 Hz.
- Added an integral term to heading hold to stop the robot pulling to one side.
- Kept the wheels stopped while the flywheel spins up to avoid battery sag.

In the final competition the robot met all of the autonomous behavior requirements. Over four rounds we lost three and tied one, improving each round as we tuned thresholds between runs.
