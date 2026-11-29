# Project Seraph — A01 Animatronic Eye Prototype

## Recommended 3D Printing Settings

These settings are intended for printing the initial mechanical components of Seraph's animatronic eye prototype. The primary objectives are dimensional accuracy, structural integrity, proper mechanical clearances, and smooth articulation of the eye mechanism.

### Printer Configuration

- Printer: Bambu Lab P1S
- Nozzle diameter: 0.4 mm
- Material: Standard PLA
- Build plate: Textured PEI
- Base process profile: 0.20 mm Standard
- Advanced settings: Enabled
- Model scale: 100%
- Print speed mode: Standard (100%)

## 1. Quality Settings

### Layer Height
- Layer height: 0.20 mm
- Initial layer height: 0.20 mm

### Line Width
- Default: 0.42 mm
- Initial layer: 0.50 mm
- Outer wall: 0.42 mm
- Inner wall: 0.45 mm
- Top surface: 0.42 mm
- Sparse infill: 0.45 mm
- Internal solid infill: 0.42 mm
- Support: 0.42 mm

### Seam
- Seam position: Back
- Scarf joint seam: Disabled

### Precision
- Slice gap closing radius: 0.049 mm
- Resolution: 0.012 mm
- Arc fitting: Enabled
- X-Y hole compensation: 0.00 mm
- X-Y contour compensation: 0.00 mm
- Elephant foot compensation: Preset default
- Precise Z height: Disabled

### Ironing
- Ironing type: No ironing

### Wall Generator
- Wall generator: Classic

### Advanced
- Order of walls: Inner/Outer
- Print infill first: Disabled
- Bridge flow: 1.0
- Thick bridges: Disabled
- Avoid crossing wall: Enabled
- Smooth speed discontinuity area: Enabled

## 2. Strength Settings

### Walls
- Wall loops: 4
- Detect thin wall: Disabled

### Top/Bottom Shells
- Top surface pattern: Monotonic
- Top shell layers: 5
- Top shell thickness: 1.00 mm
- Bottom surface pattern: Monotonic
- Bottom shell layers: 5
- Bottom shell thickness: 1.00 mm

### Sparse Infill
- Sparse infill density: 15%
- Sparse infill pattern: Gyroid

### Advanced
- Infill/wall overlap: 15%
- Infill direction: 45 degrees
- Detect narrow internal solid infill: Enabled
- Ensure vertical shell thickness: Enabled

## 3. Speed Settings

All linear speed values are expressed in millimeters per second (mm/s).

### Initial Layer Speed
- Initial layer: 30 mm/s
- Initial layer infill: 50 mm/s

### Other Layers Speed
- Outer wall: 60 mm/s
- Inner wall: 100 mm/s
- Small perimeters: 50%
- Sparse infill: 100 mm/s
- Internal solid infill: 100 mm/s
- Vertical shell speed: 80%
- Top surface: 50 mm/s
- Slow down for overhangs: Enabled
- Overhang speeds: Preset defaults
- Bridge: 25 mm/s
- Gap infill: 50 mm/s

### Travel Speed
- Travel: 500 mm/s

### Acceleration
- Normal printing: 5,000 mm/s²
- Travel: 10,000 mm/s²
- Initial layer: 500 mm/s²
- Outer wall: 2,000 mm/s²
- Inner wall: 4,000 mm/s²
- Top surface: 2,000 mm/s²

## 4. Support Settings

### Support
- Enable support: Disabled

### Raft
- Raft layers: 0

The prototype is intended to be printed without generated supports in the recommended orientations. Inspect the sliced preview before printing.

Avoid placing support material inside the mechanical pivot holes, as support removal may damage the internal surfaces and affect dimensional accuracy.

## 5. Others Settings

### Bed Adhesion
- Skirt loops: 1
- Skirt height: 1 layer
- Brim type: No brim
- Optional brim for lid clearance arc: 3 mm outer brim, if needed

### Prime Tower
- Enable prime tower: Disabled

### Special Mode
- Slicing mode: Regular
- Print sequence: By layer
- Spiral vase: Disabled
- Timelapse: Traditional
- Fuzzy skin: None

### Advanced
- All remaining parameters: Preset defaults

## 6. Filament Settings

Access these settings by editing the selected filament profile under Project Filaments in the Prepare workspace of Bambu Studio.

### Basic Information
- Filament type: PLA
- Filament diameter: 1.75 mm
- Flow ratio: Calibrated filament profile value

### Print Temperature
- Nozzle temperature, initial layer: 220°C
- Nozzle temperature, other layers: 220°C
- Textured PEI plate, initial layer: 55°C
- Textured PEI plate, other layers: 55°C

### Volumetric Speed Limitation
- Maximum volumetric speed: 12 mm³/s

### Cooling — Part Cooling Fan
- Maximum fan speed: 100%
- Slow printing down for better layer cooling: Enabled

### Cooling — Auxiliary Part Cooling Fan
- Fan speed: 0%

All unspecified filament and cooling parameters should remain at their preset defaults.

Temperature recommendations may require adjustment depending on the filament manufacturer. When printing PLA on the enclosed P1S, adequate ventilation of the printer chamber is recommended to reduce the possibility of heat creep.

## 7. Recommended Printing Sequence

### Plate 1 — Calibration and Mechanical Tolerance Testing

Print the following components first:

- 20 mm calibration cube
- Servo clearance gauge — 0.20 mm
- Servo clearance gauge — 0.40 mm
- Servo clearance gauge — 0.60 mm
- Pivot hole diameter gauge

These components are used to verify dimensional accuracy, servo mounting clearances, and appropriate pivot tolerances before printing the complete mechanical eye assembly.

### Plate 2 — Mechanical Eye Assembly

Print the following components after completing the calibration tests:

- 32 mm eyeball
- Yaw ring
- Fixed mounting frame
- Optional eyelid clearance arc

### Recommended Print Orientations

- Calibration cube: Flat against the build plate.
- Servo clearance gauges: Flat against the build plate.
- Pivot hole gauge: Flat against the build plate.
- Eyeball: Flat rear surface against the build plate, with the rounded front facing upward.
- Yaw ring: Flat against the build plate.
- Fixed mounting frame: Flat against the build plate.
- Eyelid clearance arc: Retain the supplied orientation.

Do not rescale the STL files, as doing so will alter the designed mechanical tolerances.

## 8. Post-Printing Inspection

Before assembling the prototype:

- Measure the 20 mm calibration cube along all three axes.
- Test the MG90S servo against the three servo clearance gauges.
- Test the pivot holes using an M3 bolt or a 3 mm metal shaft.
- Check all components for warping, cracking, and layer separation.
- Inspect horizontal pivot holes for excessive bridging sag.
- Remove any loose filament or surface imperfections.
- Verify that the eye rotates freely within the yaw ring.
- Verify that the yaw ring rotates freely within the fixed mounting frame.
- Check eyelid clearance throughout the intended range of motion.
- Perform manual articulation testing before connecting any servos.

Do not drill, ream, or enlarge the calibration holes before recording their original fit characteristics.

## 9. Recommended Bambu Studio Preset Names

Process preset:

`Seraph A01 - Mechanical Prototype - 0.20mm`

Filament preset:

`Seraph - PLA Mechanical Prototype`

Project filename:

`Seraph_A01_First_Prototype.3mf`

## 10. Development and Validation Notice

These components are part of Project Seraph, an ongoing personal research and development project focused on artificial intelligence, humanoid robotics, and animatronic systems.

The A01 prototype is designed to evaluate mechanical tolerances, servo mounting requirements, eye articulation, pivot geometry, and eyelid clearance before development of the powered animatronic eye assembly.

The recommended printing parameters represent an initial engineering baseline and have not yet been fully validated through physical testing. Future revisions may incorporate changes based on measured tolerances, mechanical performance, and assembly testing.

These prototype components are experimental and are not intended to represent a finalized production design.
