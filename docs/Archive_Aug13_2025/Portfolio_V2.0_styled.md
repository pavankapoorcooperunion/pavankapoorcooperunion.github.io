<meta name="viewport" content="width=device-width, initial-scale=1">

<style>
/* Global image rules: center + consistent max width + responsive */
img {
  display: block;
  margin: 16px auto;
  max-width: 900px;
  width: 100%;
  height: auto;
  object-fit: contain;
}

/* Optional fixed buckets for special sizing */
.img-s { max-width: 420px; }
.img-m { max-width: 680px; }
.img-l { max-width: 900px; }

figure { margin: 1rem auto; text-align: center; }
figcaption { font-size: 0.9rem; color: #666; }

/* Responsive image grids */
.grid-2, .grid-3, .grid-4 {
  display: grid;
  gap: 12px;
  margin: 12px 0;
}
.grid-2 { grid-template-columns: repeat(2, 1fr); }
.grid-3 { grid-template-columns: repeat(3, 1fr); }
.grid-4 { grid-template-columns: repeat(4, 1fr); }

@media (max-width: 900px) {
  .grid-3 { grid-template-columns: repeat(2, 1fr); }
  .grid-4 { grid-template-columns: repeat(2, 1fr); }
}

/* If you keep tables for galleries, keep images tidy */
table img { width: 100%; height: auto; }
table td { text-align: center; vertical-align: top; }
</style>

# Pavan Kapoor: Mechanical Engineering Portfolio

- [Pavan Kapoor: Mechanical Engineering Portfolio](#pavan-kapoor-mechanical-engineering-portfolio)
- [Cooper Union Motorsports: Formula SAE](#cooper-union-motorsports-formula-sae)
  - [Nosecone](#nosecone)
    - [Mold Manufacturing](#mold-manufacturing)
    - [Infusion Layup Setup](#infusion-layup-setup)
    - [Resin Infusion](#resin-infusion)
    - [Post-Processing](#post-processing)
    - [Post-Vinyl](#post-vinyl)
  - [Firewall: Electrically and Thermally Insulative, Ballistically Protective](#firewall-electrically-and-thermally-insulative-ballistically-protective)
    - [Materials](#materials)
    - [Design](#design)
    - [Lower Firewall Manufacturing](#lower-firewall-manufacturing)
    - [Upper Firewall Manufacturing](#upper-firewall-manufacturing)
  - [Anti-Intrusion Plate and Impact Attenuator](#anti-intrusion-plate-and-impact-attenuator)
    - [AIP Welding](#aip-welding)
    - [Impact Attenuator Adhesion](#impact-attenuator-adhesion)
  - [Harness Tabs](#harness-tabs)
  - [Drivetrain \& Accumulator Mounting](#drivetrain--accumulator-mounting)
- [Class Projects](#class-projects)
  - [3 Month Sumo Robot Project](#3-month-sumo-robot-project)
    - [CAD](#cad-1)
    - [Test prints](#test-prints)
    - [3D Printed Chassis](#3d-printed-chassis)
    - [Custom Silicone wheels](#custom-silicone-wheels)
    - [Final Robot](#final-robot)
- [CNC Machining Projects](#cnc-machining-projects)
  - [Name Plate Engraving](#name-plate-engraving)
  - [Weight-Efficient Coaster](#weight-efficient-coaster)
- [Contact](#contact)

# Cooper Union Motorsports: Formula SAE

![Car](Images/car.jpg)

#### Body/Cockpit/Safety System Assembly that I Desgined(Excluding frame)

![Assembly](Images/ASSEM.png)

## Nosecone

### Mold Manufacturing

<div class="grid-2">
<img src="Nosecone/NC1.JPG" alt="NC1">
<img src="Nosecone/NC2.JPG" alt="NC2">
<img src="Nosecone/NC3.JPG" alt="NC3">
<img src="Nosecone/NC4.JPG" alt="NC4">
</div>

### Infusion Layup Setup

<div class="grid-2">
<img src="Nosecone/NC5.JPG" alt="NC5">
<img src="Nosecone/NC6.JPG" alt="NC6">
</div>

### Resin Infusion

<div class="grid-2">
<img src="Nosecone/NC7.JPG" alt="NC7">
<img src="Nosecone/NC8.JPG" alt="NC8">
</div>

### Post-Processing

<div class="grid-2">
<img src="Nosecone/NC9.JPG" alt="NC9">
<img src="Nosecone/NC10.JPG" alt="NC10">
</div>

![NC11](Nosecone/NC11.JPG)

### Post-Vinyl

![NC12](Nosecone/NC12.JPG)

## Firewall: Electrically and Thermally Insulative, Ballistically Protective

### Materials

The Firewall is made of a sandwich panel of 6 layers of 200 gsm bidirectional basalt fiber with a sheet of Nomex Honeycomb in the middle. It also has a layer of 0.64mm thick 6061 Aluminum facing the tractive system. I used Basalt because it had the highest resistivity and acceptable tensile strength. The Nomex Honeycomb adds an air gap which improves the area moment of interia and the thermal resistivity of the panel leading to greater stiffness and themral insulation without adding more layers of basalt.

### Design

#### CAD

<div class="grid-2">
<img src="Firewall/FW1.png" alt="FW1">
<img src="Firewall/FW2.png" alt="FW2">
</div>

![FW3](Firewall/FW3.webp)

#### Lasercut Plywood prototype

<div class="grid-3">
<img src="Firewall/FWP1.JPG" alt="FWP1">
<img src="Firewall/FWP2.JPG" alt="FWP2">
<img src="Firewall/FWP3.JPG" alt="FWP1">
</div>

### Lower Firewall Manufacturing

<div class="grid-2">
<img src="Firewall/FW4.JPG" alt="FW4">
<img src="Firewall/FW5.jpeg" alt="FW5">
<img src="Firewall/FW6.jpeg" alt="FW6">
<img src="Firewall/FW7.JPG" alt="FW7">
</div>

#### Post Processed

![Firewall](Firewall/FW8.JPG)

### Upper Firewall Manufacturing

<div class="grid-2">
<img src="Firewall/UFW_1.JPG" alt="UFW1">
<img src="Firewall/UFW_2.JPG" alt="UFW2">
<img src="Firewall/UFW_3.JPG" alt="UFW3">
<img src="Firewall/UFW4.JPG" alt="UFW4">
</div>

#### Post Processed

![UF4](Firewall/UFW5.JPG)

---

## Anti-Intrusion Plate and Impact Attenuator

### AIP Welding

<div class="grid-2">
<img src="IA_AIP/IA1.JPG" alt="FWP1">
<img src="IA_AIP/IA2.JPG" alt="FWP2">
</div>

### Impact Attenuator Adhesion

![AIP](IA_AIP/AIP.JPG)

---

## Harness Tabs

Harness tab was designed to be able withstand 15,000N of tearout load per tab based on rules from FSAE.

The tabs were designed to be manufactured from rectangular steel tubing so that the bolts were in double shear while being easy and efficient to manufacture since there it was milled out of correctly sized tube rather than a solid block of steel. Although 2 tabs cut from 1/8" sheet metal could have been used, it would have been very challenging to weld the inside edge of the tab as required by rules. The hardware is M12 high-strength alloy steel shouldered bolts.

The factor of safety for the harness tab is 2.1.

<div class="grid-3">
<img src="Harness/harness1.jpg" alt="HR1">
<img src="Harness/harness4.png" alt="HR4">
<img src="Harness/harness2.webp" alt="HR2">
</div>

## Drivetrain & Accumulator Mounting

#### Drivetrain Mounting Fixture

![Fixture](Drivetrain_Accum_Weld/fixture.JPG)

#### Drivetrain Tabs Tack Welded

![Tacked](Drivetrain_Accum_Weld/tack.JPG)

#### My Friend and I welding the Accumalator Tabs under intense time pressure

![Accum/weld](Drivetrain_Accum_Weld/accumweld.JPG)

# Class Projects

## 3 Month Sumo Robot Project

### CAD

![CAD1](SUMo/CAD1.webp)
![CAD2](SUMo/CAD2.webp)

### Test prints

<div class="grid-2">
<img src="SUMo/test1.JPG" alt="wheel1">
<img src="SUMo/test2.JPG" alt="wheel2">
</div>

### 3D Printed Chassis

![print](SUMo/Printvid.gif)

### Custom Silicone wheels

<div class="grid-2">
<img src="SUMo/Wheel1.JPG" alt="wheel1">
<img src="SUMo/Wheel2.JPG" alt="wheel2">
<img src="SUMo/Wheel3.JPG" alt="wheel3">
<img src="SUMo/Wheel4.JPG" alt="wheel4">
</div>

![final_wheel](SUMo/Wheel5.JPG)

### Final Robot

<div class="grid-3">
<img src="SUMo/top2.jpeg" alt="FWP1">
<img src="SUMo/Iso.jpeg" alt="FWP2">
<img src="SUMo/back.jpeg" alt="FWP1">
</div>

![final_right](SUMo/Match2.gif)

# CNC Machining Projects

## Name Plate Engraving

![NP1](CNC/NP1.JPG)
![NP2](CNC/NP2.JPG)
![NP3](CNC/NP3.JPG)

## Weight-Efficient Coaster

![AlU_C1](CNC/ALU_C1.JPG)
![AlU_CVid](CNC/CNC_VID.gif)
![AlU_C2](CNC/ALU_C2.JPG)
![AlU_C3](CNC/ALU_C3.JPG)

---

# Contact

- [pavantarunkapoor@gmail.com](mailto:your.email@example.com)
