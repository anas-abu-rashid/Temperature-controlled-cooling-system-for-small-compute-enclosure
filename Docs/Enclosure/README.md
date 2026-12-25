# Cooling enclosure CAD

The Fusion assembly contains the base, vented intake plate, fan end panel, removable lid, Uno carrier, breadboard tray, and heatsink cradle. The assembled shell is approximately **400 × 140 × 146 mm** (length × width × height). The external splice plates bring the overall width to 148 mm at the center seam.

![Cooling enclosure from the fan end, with the lid in place and both cable notches visible](images/assembly-exhaust-end.png)

## CAD files and views

| Part | Model details | Editable Fusion file | Image |
| --- | --- | --- | --- |
| Enclosure base | Two 200 × 140 mm halves, two bolt-on splice plates, eight end-panel tabs and four lid mounting blocks. The floor and side walls are nominally 3 mm thick, with two 6 × 6 mm cable notches on one wall. | [Split base F3D](cad/enclosure-base.f3d) | [Base](images/enclosure-base.png) · [Four lid mounts](images/assembly-lid-off.png) · [Intake-side mounts](images/base-mounts-from-intake.png) · [Fan-side mounts](images/base-mounts-from-fan.png) |
| Fan end panel | 140 × 140 × 3 mm, Ø116 mm exhaust opening, four Ø4.5 mm fan mounting holes and four Ø3.5 mm enclosure mounting holes | [F3D](cad/fan-end-panel.f3d) | [Fan panel](images/fan-end-panel.png) |
| Intake plate | 140 × 140 × 3 mm, sixteen 50 × 12 mm vents and four Ø3.5 mm enclosure mounting holes | [F3D](cad/intake-plate.f3d) | [Intake plate](images/intake-plate.png) |
| Removable lid | Two 200 × 140 × 3 mm halves with a 100 × 60 × 4 mm underside joining strip, four Ø3.5 mm seam holes, and four Ø3.5 mm corner mounting holes | [F3D](cad/removable-lid.f3d) | [Top](images/removable-lid.png) · [Underside](images/split-lid-underside.png) |
| Cooling enclosure assembly | Seven linked components in their installed positions | [Fusion archive](cad/cooling-enclosure-assembly.f3z) · [STEP](cad/cooling-enclosure-assembly.step) | [Exhaust end](images/assembly-exhaust-end.png) · [Intake end](images/assembly-intake-end.png) · [Lid off](images/assembly-lid-off.png) · [Mounts from the intake](images/assembly-mounts-intake-end.png) |

Use the F3Z to bring the linked assembly and all seven parts into Fusion. Use the F3D files to open parts individually, or the STEP file to inspect the assembled geometry in another CAD viewer.

[Dimensioned assembly layout drawing](assembly-drawing.pdf)

## Print preparation for the X1 Carbon

The Rover Team's Bambu Lab X1 Carbon has a 256 × 256 × 256 mm build volume. The 400 × 140 mm base and lid each need a split for flat printing. The 140 × 140 mm end panels fit on the build plate as drawn. [Bambu Lab specifications](https://public-cdn.bambulab.com/store/X1-Carbon%20tech%20specs.pdf#page=1)

Bambu Studio sliced all 11 individual pieces on the X1 Carbon profile. Both **200 × 140 × 143 mm** base halves fit with supports and a 5 mm outer brim. [Printable STL files and slicer check](print/README.md)

The split base F3D contains four solid bodies. Two 60 × 40 × 4 mm plates bridge the center seam on the outside walls. Each plate has four Ø3.5 mm bolt holes with matching cuts through the wall, two per base half. The older seam close-ups show the [left splice plate](images/base-splice-plate-left.png) and [right splice plate](images/base-splice-plate-right.png).

## Lid mounting

The four Ø3.5 mm lid corner holes match the corresponding base mounting holes. Their centers are 30 mm from the short ends. Four additional holes fasten the center joining strip.

Check the corner fasteners during the physical dry fit.

## Internal mounting layout

The ELEGOO UNO R3 sits on the intake half beside the cable-notch wall, with the USB connector facing the intake. Its removable **76 × 60 × 4 mm** carrier has four Ø3.5 mm clearance holes for M3 standoff screws and underside head recesses. The CAD uses the Arduino UNO R3 reference pattern and the hole arrangement visible in the ELEGOO kit photo. Check the exact board and fasteners before fabrication. [Arduino mechanical drawing](https://docs.arduino.cc/resources/datasheets/A000066-datasheet.pdf#page=10) · [Uno mount F3D](cad/uno-r3-mount.f3d) · [Uno mount STL](cad/uno-r3-mount.stl) · [Uno mount view](images/uno-r3-mount.png)

The adjacent **100 × 64 mm** tray has an **88 × 58 mm** pocket and four low corner stops so the kit’s half-size breadboard can lift out. The two carrier footprints have 2 mm between them in the floor layout. Check the physical breadboard fit before securing the tray to the floor. [Tray F3D](cad/breadboard-tray.f3d) · [Tray STL](cad/breadboard-tray.stl) · [Tray view](images/breadboard-tray.png)

The fan-half sketch shows the measured **100 × 60 mm** heatsink and the separate **52 × 27 mm** uxcell **25 W, 30 Ω** power resistor footprint. The **116 × 84 × 2 mm** metal cradle has four **4 × 14 mm** slots for two adjustable straps and four Ø3.5 mm mounting holes on a **72 × 102 mm** rectangle. The base sketch shows the mating hole centers for a dry-fit check. The assembly models a provisional 6 mm gap beneath the cradle for metal spacers. [Cradle F3D](cad/heatsink-strap-cradle.f3d) · [Metal cut profile DXF](cad/heatsink-strap-cradle.dxf) · [Cradle view](images/heatsink-strap-cradle.png)

The resistor's two Ø3.5 mm flange holes are measured at about 27 mm diagonally. Check the photo-derived offsets with the [full-size resistor fit-check sheet](resistor-hole-fit-check.pdf). Physical fit, final resistor attachment and clearance under the lid are pending.

[Top view of the internal layout](images/internal-mount-layout.png)

## Airflow and cable routing

The planned airflow goes from the vented intake past the Arduino and breadboard, through the heatsink area, and out the fan end. The gold power resistor is the planned heat load. The metal temperature probe hangs in the air near the heatsink to measure air temperature.

Both cable notches open at the top edge so the cables can be laid in with the lid off. The USB notch is on the intake side and the power-supply notch is nearer the fan. The USB cable connects the Arduino Uno to the laptop for programming and monitoring. The external supply powers the fan, and the heat load needs its own rated power connection.

## Checks before fabrication and testing

- The fan panel now seats against its tabs after a 3 mm outward adjustment. Its bolt centers still align. Fusion reported no remaining interference between modeled parts. Check physical fan, heatsink, resistor, fasteners, and lid clearance during the unpowered dry fit.
- Verify that the actual USB and power cables fit the notches under the lid. Decide how the lid, end panels, boards, heatsink, and probe will be secured.
- Confirm the fabrication method and material for the 400 mm base and lid. Dry-fit the parts and confirm the fan draws air in through the intake and out through the fan panel.
- Verify the resistor and supply ratings before powering the heat load. Run the enclosed prototype and record air temperature and fan response under load.
