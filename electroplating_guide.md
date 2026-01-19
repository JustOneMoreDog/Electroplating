# Copper Electroplating Guide

## Bill of Materials

### Equipment

| Item | Description | Link |
|------|-------------|------|
| Power Supply | 30V-10A Adjustable DC Power Supply | [Amazon](https://www.amazon.com/Adjustment-Quick-Charge-30V-10A-BLACK/dp/B09BFCF13Y) |
| Alligator Clips | For electrical connections | [Amazon](https://www.amazon.com/dp/B06XX25HFX) |
| Container | Electrolyte plating container (5L capacity) | [Amazon](https://www.amazon.com/dp/B0006384LI?th=1) or [Amazon](https://www.amazon.com/dp/B000R8E164) |
| Magnetic Stirrer | Ensures copper ion distribution | [Amazon](https://www.amazon.com/dp/B09YT1GLJ6) |
| Storage Bottles | For storing solution batches | [Amazon](https://www.amazon.com/dp/B07P1DSRXR?th=1) |
| Copper Plates | Anode material for plating | [Amazon](https://www.amazon.com/dp/B0BQ222S6L) |
| Premium Copper (Optional) | C101 OFHC copper for cleaner results | [McMaster-Carr](https://www.mcmaster.com/catalog/131/4338/89675K14) |
| Anode Bag Mesh | Fine mesh fabric for anode bags | [Amazon](https://www.amazon.com/dp/B07F2PHHWV) |
| Copper Wire | For connecting parts to rotator | [Amazon](https://www.amazon.com/dp/B0CC569T9J) |
| Conductive Paint | For making parts conductive | [Amazon](https://www.amazon.com/dp/B01N3AWGNX) |
| Stepper Motor | For rotating parts during plating | [Amazon](https://www.amazon.com/dp/B01CP18J4A) |
| Alternative Motor | DC Gear Motor (under consideration) | [Amazon](https://www.amazon.com/dp/B00PNEQ79Q) |
| Motor Controller | For alternative motor | [Amazon](https://www.amazon.com/dp/B07XMM3RLF) |
| Rock Tumbler | For polishing finished parts | [Amazon](https://www.amazon.com/Professional-Tumbler-Advanced-Function-Polisher/dp/B09PYR2RRT) |
| Polishing Medium | Stainless steel shot | [Amazon](https://www.amazon.com/dp/B011LKAYSA?th=1) |
| Burnishing Compound | For tumbler polishing | [Amazon](https://www.amazon.com/dp/B00OV956EQ) |

### Safety Equipment

| Item | Description | Link |
|------|-------------|------|
| Gloves | Chemical-resistant gloves for making the solution (you should consider an apron as well) | [Amazon](https://www.amazon.com/dp/B099NVQVBW) |

### Chemicals for DIY Electrolyte Solution

| Chemical | Purpose | Amount per Liter | Link |
|----------|---------|------------------|------|
| Copper Sulfate Pentahydrate (CuSO₄·5H₂O) | Metal source - provides Cu²⁺ ions | 200 g/L | [Amazon](https://www.amazon.com/dp/B005KECPOA) |
| Sulfuric Acid (H₂SO₄) 95-98% | Conductor and stabilizer | 50 g/L (~28-30 mL) | [USA Lab](https://www.usalab.com/lab-alley-sulfuric-acid-96-acs-reagent-grade-solution-95-98-concentrated-h2so4/) |
| Sodium Chloride (NaCl) | Catalyst and grain refiner | 2-5 mg/L | [Amazon](https://www.amazon.com/Sodium-Chloride-Purity-Crystals-99-9/dp/B00J5YHGEA) |

### Measurement Tools

| Item | Description | Link |
|------|-------------|------|
| Glass Measuring Cup | For measuring sulfuric acid | [Amazon](https://www.amazon.com/Borosilicate-Measuring-Cup-V-Shaped-Spout%EF%BC%8CGlass-Restaurant/dp/B0CXMX5F82) |
| Milligram Scale | For precise NaCl measurement | [Amazon](https://www.amazon.com/Milligram-Reloading-Calibration-Pennyweigh-MAXUS/dp/B07ZQZ962K) |

---

## Electroplating Process

### 1. Setup

#### Making the Electrolyte Solution

1. Copper Sulfate Pentahydrate (CuSO₄·5H₂O): 200g per liter 
 
The metal source. When dissolved, it provides Cu²⁺ ions that migrate to your part and deposit as solid copper. The high concentration (200 g/L) allows for faster plating without depleting ions near the surface.

2. Sulfuric Acid (H₂SO₄): 50g (~28-30 mL of 95-98% concentrated) per liter

The engine of the electrolyte. Increases electrical conductivity, allowing current to flow at lower voltages. Helps the anode dissolve at the same rate copper plates onto your part. Keeps pH low to prevent copper hydroxide sludge formation. Improves throwing power for plating into deep crevices and complex geometries

3. Sodium Chloride (NaCl): 2-5 mg per liter 

Prevents anode passivation (non-conductive film buildup). Promotes tight, fine-grained copper structure. Required for brightener additives to function.

Procedure:
1. Make solution 1 liter at a time using the magnetic stirrer
2. Mix each batch for at least 5 minutes
3. Store completed batches in dedicated container until all batches are complete
4. Total target: 5 liters of solution
5. Pour all 5 liters of completed solution back into main container and leave the stirrer on at max power for about 30 minutes.

Note: Always keep the lid on when not in use. I keep the stirrer at 50% power when I am not using the solution just to prevent things from settling. Your electrolyte solution can be reused. I do not know for how long it can be reused but I do know that I have platted at least 10 parts with it and have not had any issues (that were not my fault).

#### Jigs

- Solidworks Assembly: `jigs\electroplating_jig_assembly_with_stir.SLDASM`
- Exported Models: `jigs\electroplating_jig_assembly_with_stir.3mf`
- Rotator (WIP): `jigs\rotator.3mf`

The magnetic stirrer goes in the middle and then your container sits on top of the stirrer and is supported by the base plate. The jig for holding the anode bags goes into the container. It may take a minute or two but eventually it will sink. PLA is porous so the electrolyte will get inside of the jig and help it sink. 

The anode bags will help contain copper particulates and sludge that may come off the copper plates during platting. It is important to keep our electrolyte solution as clean as possible. These bags are especially important when not using high-purity C101 copper like the kind you get from Amazon. Standard copper plates work but can produce "nodules" (tiny bumps) on your finished part due to impurities creating floating copper dust. C101 (OFHC) copper is 99.99% pure and dissolves cleanly without leaving sludge, resulting in smoother finishes. The tumbler can fix nodules, but cleaner anodes mean less post-processing.

When you print the Anode bags you will want to stop the printer at 2mm and 4mm. At each pause you will lay down the mesh fabric and tightly secure it with magnets. Make sure to have your wall count set to 2 and infill pattern to be rectangular. You can then use an exacto knife to clean up the excess. 

I still need to finalize the design for the rotator as it is the latest addition to the setup. I have include what files I have for it now. I am looking to iterate this design to use a better stepper motor and a slip ring. TBD. Rotating the part is not 100% required but it does help ensure an even coating. The electroplating process is line of sight based. Whatever is facing the copper plates will get plated significantly faster than whatever is not. So with the complexity geometries of 3D printed parts, we will want to keep things moving around. 

---

### 2. Preparing the Part

- In the slicer you will want to punch a small hole (1.6mm if you are using the copper wire from above) into a hidden area of the model in the slicer. I try and get the hole about 8mm deep and as centered as possible. Think about the rotation and remember that the goal is to expose every bit of the model to the copper plates. 

<img title="Adding Hole To Part In Slicer" src="./images/hole_for_wire.png">

- You should not need any glue if you use the copper wire from above and use a 1.8mm hole. Should be friction fit.
- After plating you can carefully snip off the wire and grind the connection point smooth
- After your part is printed out use the conductive paint to evenly coat all surfaces
  - If you are printing your part using FDM instead of resin then I would increase the wall count, sand the surfaces to smooth layer lines, and then apply primer.
  - I have not found the need to do more than one coat. I will come back after an hour or so and see if I missed any spots.
- After the paint has had a chance to hard cure for 24 hours it should be ready to go
- Test the part with a multimeter and ensure that it has sub-10 ohm resistance

---

### 3. Setting Everything Up

#### Electrical Connections

1. Connect the **positive (+) terminal** to the copper plates (anode)
2. Use an alligator clip to connect both copper plates together
3. Connect the **negative (-) terminal** to your part (cathode)

Important: Do not let alligator clips enter the electrolyte solution as they will get plated.

#### Pre-Plating Checklist

1. Submerge the part fully in the solution (no power yet)
2. Check if part floats - adjust mounting if needed
3. Test resistance with multimeter:
   - From power supply to copper plates: should be very low
   - Through the complete circuit with part submerged: **target sub-50 ohms**
4. Verify rotation mechanism is centered and rotating smoothly
5. Check magnetic stirrer is creating adequate fluid movement

#### During Plating Checks

- **Test resistance every 4 hours**
- As copper deposits, the part gets heavier and may sink lower
- This typically **improves conductivity** and lowers resistance
- Adjust rotation/mounting if the part shifts position

---

### 4. Electroplating Steps

#### Current Schedule

| Phase | Current | Duration |
|-------|---------|----------|
| Phase 1 | 0.4 A | 8 hours |
| Phase 2 | 0.8 A | 8 hours |

#### Procedure

1. Set power supply to **maximum voltage** and **0.4 amps**
2. Turn on power - it should almost instantly switch to **constant current mode**
3. The power supply will automatically adjust voltage to maintain 0.4A
4. Ensure the magnetic stirrer is keeping the solution moving
5. After 8 hours, increase to 0.8 amps
6. Continue for another 8 hours

**Total plating time: ~16 hours**

#### Why Current Density Matters

*[Python program to be developed]*

The optimal current depends on the **surface area** of your part. The goal is to calculate:
- Input: STL file of your model
- Output: Surface area in **square decimeters (dm²)**

This allows you to calculate proper current density (A/dm²) for consistent results across different sized parts.

---

### 5. Polishing Steps

#### Rock Tumbling

**Equipment:**
- Rock tumbler (low speed setting)
- Stainless steel polishing medium
- Burnishing compound (1 capful)

*[Explanation of why these three work well together to be added]*

#### Procedure

1. Add polishing medium to tumbler
2. Add one capful of burnishing compound
3. Add your plated part
4. Run at **low speed**
5. Tumble for **24 hours at a time**
6. Check progress daily

#### Timeline

| Day | Expected Result |
|-----|-----------------|
| Day 1 | *[Image to be added]* |
| Day 2 | *[Image to be added]* |
| Day 3 | *[Image to be added]* |
| Day 4 | *[Image to be added]* |

#### Warnings

**Do not over-tumble!** Copper is a soft metal. Extended tumbling can actually **dent** the surface, ruining your finish.

#### Touch-Up

Use a Dremel with polishing bits to clean up any spots that were missed or need extra attention.

---

### 6. Sealing

*[TO BE DETERMINED]*

Copper will oxidize over time if left unsealed. Research needed for:
- Clear coat options
- Lacquer sealing
- Wax-based protection
- Renaissance wax
- Other patina prevention methods

---

## Appendix

### Chemical Roles Summary

| Chemical | Role | Key Benefits |
|----------|------|--------------|
| CuSO₄·5H₂O | Metal Source | Provides copper ions for deposition |
| H₂SO₄ | Conductor/Stabilizer | Conductivity, pH control, throwing power |
| NaCl | Catalyst | Anode health, grain refinement, brightness |

### Troubleshooting

| Issue | Possible Cause | Solution |
|-------|----------------|----------|
| Nodules/bumps on surface | Impure copper anode, floating particles | Use C101 copper, ensure anode bags are intact |
| Part not plating | Poor conductivity | Check all connections, verify conductive paint cure |
| Uneven plating | Insufficient agitation, part not rotating | Adjust stirrer, check rotation mechanism |
| High resistance | Bad connection, paint not cured | Re-cure paint, improve wire connection |

#### Weak Connection To Part

<img title="Adding Hole To Part In Slicer" src="./images/failure_weak_wire_connection.jpg">

The part got plated fairly well where the wire was firmly pressed against it but on all of the other areas it really struggled. This was after 24 hours of plating too. This is why we drill a hole in the slicer.

## Disclaimer

**Safety Warning**: This guide involves working with hazardous chemicals, including concentrated sulfuric acid (H₂SO₄). Before proceeding:

- **Read all Safety Data Sheets (SDS)** for every chemical you will be handling
- **Work in a well-ventilated area** or use proper fume extraction
- **Wear appropriate PPE**: chemical-resistant gloves, safety goggles, and an apron
- **Have neutralizing agents and first aid supplies readily available**
- **Never add water to acid** - always add acid to water slowly
- **Keep children and pets away** from your workspace

The author, of whom is not a chemist or in any way qualified to be working with chemicals, assumes no responsibility for any injuries, damages, or accidents resulting from the use of this guide. Proceed at your own risk.