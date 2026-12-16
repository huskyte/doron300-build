# Doron300 build diary

![The red-and-white Doron300 with its circular bed and an unlit LED strip inside the enclosure](images/doron300-december-2026.jpg)

*December 13, 2026. The red-and-white enclosure, round build plate and unlit LED strip. Wiring is still visible at the top and inside the enclosure.*

The [construction gallery](CONSTRUCTION-GALLERY.md) follows the early CAD revisions from April 3 to June 16, with 47 CAD views and a printer-camera frame from June 10.

## March–April · Base and compartment prototypes

The earliest clearly labeled Doron300 slicer project I found was saved on March 26. The X1C project includes a segmented lower-base prototype named `Untere Base Puzzle V01`, alongside other objects. An H2S project saved on April 6 groups the compartment floor and the underside of the upper floor. These saved projects date the prototypes in the project archive. The delivery date still needs a separate record.

## May 6 · Designing around a heated chamber

The enclosure changed the design brief for the toolhead. I wanted a compact hotend with bed sensing and considered water cooling for the cold end. The goal for part cooling was to leave the CPAP blower running and use a flap to direct airflow to short bridges and overhangs without waiting for the blower to spool up. These were design goals at this stage.

For the effector, I explored moving the Sherpa motor lower to bring its mass closer to the center of gravity. The nozzle sits at the center of the delta, with the three arm pairs arranged 120 degrees apart. That geometry gave me a starting point for redrawing the effector plate around the proposed toolhead. I also shared two previews of the top lid on May 6.

## May 10–26 · Breaking the enclosure into printable parts

The May roof project has separate plates for towers A, B and C, along with lid parts, wire channels and upper tower insulation pieces. It also includes a delta air-intake coupler. That gives a much clearer picture of the top assembly than the lid preview alone.

Later in May, I saved a single-piece X1C project for the middle of the upper CA skirt and a larger skirt project with left, middle and right sections, an AC upper rail and inserts. The saved files show how the roof, rails and skirts were split across several prints.

## June 27 · Chamber first

The chamber went through several revisions before the first fit checks. In late June I was concentrating on the enclosure itself, with the door planned for the final stage.

## July 1–7 · Making the enclosure fit

The enclosure work started with the interfaces between the frame, panels, printed rails, skirts and PTC ducts. The July 1 revision gave the ducts another 2 mm of wall thickness. The first trial fit showed that the magnets fit, but the rails needed clearance for the top and bottom covers, which were separate components in Fusion. The next revision added two hidden screws between the corners and the side skirts.

By July 11, ease of servicing had become part of the design. In the assembled stack, the side skirts could only come off after other parts were removed. I considered moving part of the skirt geometry to the duct pieces so the rear skirt sections could slide out once unscrewed. The early July slicer projects preserve several parts from this stage, including the lower inner chamber floor, bed holder ring, C-tower duct segments and floor ducting.

The [FYSETC build thread](https://discord.com/channels/831691655005339688/1501232549895209020) has photo sets from July 5, 7, 10 and 16, including the camera installation and the milestone with the side panels in place.

## July 8 · A setback in the electronics

I connected the 55 V supply while several driver sockets were still set to the high-voltage rail. The Spider and its drivers failed, and I ordered a replacement board that day. The next explicit note about preparing a spare board is from September.

## July 10–16 · Camera, tower rails and chamber wiring

By July 10, the H2C and H2S slicer projects included the camera housing, an upper C-tower rail for the camera and lower tower rails for the Matchstick lights. The camera's full-size USB plug made it awkward to route through the enclosure.

![Red-and-white printed chamber components on the bench with wiring still exposed](images/doron300-july-chamber-assembly.jpg)

*July 16, 2026. Chamber components on the bench before final assembly. Later that day the side panels were in place and the chamber heaters were wired.*

### July 16 assembly details

![Underside of the upper assembly with the interior duct openings visible.](images/doron300-july-upper-interior.jpg)

*Underside of the upper assembly with the interior duct openings visible.*

![Open electronics compartment with the cable runs still accessible.](images/doron300-july-electronics.jpg)

*Open electronics compartment with the cable runs still accessible.*

![Clear side panels fitted around the white tower trim.](images/doron300-july-side-panels.jpg)

*Clear side panels fitted around the white tower trim.*

![Close-up of the panel edge and the threaded inserts in the printed rail.](images/doron300-july-panel-edge.jpg)

*Close-up of the panel edge and the threaded inserts in the printed rail.*

![Lower panel edge and the adjacent tower rail.](images/doron300-july-lower-panel-edge.jpg)

*Lower panel edge and the adjacent tower rail.*

![View into the lower compartment during wiring.](images/doron300-july-lower-compartment.jpg)

*View into the lower compartment during wiring.*

![Printed upper corner where the tower meets the enclosure.](images/doron300-july-upper-corner.jpg)

*Printed upper corner where the tower meets the enclosure.*

## August to September · Back to the Doron

The Doron was still waiting for its next round of work in August. By September 15, I had prepared a spare controller board. That was a milestone in its own right after the previous setback, with installation and commissioning still ahead.

## September 17–18 · A backup before the update

The 7-inch display also houses the Linux host, so the first task was to save the onboard eMMC, including both boot areas. The backup files passed integrity checks. Restoring them to the display board remains untested.

The Moonraker update hit the host’s memory limit during a dependency build. Once the dependency issue was resolved, updating KlipperScreen restored the display’s connection. On September 18, the updated Kalico host started successfully with the existing firmware on the Spider H7 and EBB42. The printer was idle during that check.

## September 18 · First effector prototype

I started with a rough effector layout to see where the parts needed to sit and how their placement would affect the center of gravity. Where exact CAD models were unavailable, I used similar models for the initial layout and made a draft print to check the fit. The slicer project saved that morning, `C1 ABS Effector V5.3mf`, contains `Effector Full Design v5.stl`. The build thread has two images of this stage.

## December 9 · Cooling and the C-column

I added a gradual fan ramp to the lower-compartment ESPHome controller. The controller still calls for full cooling immediately at high temperatures or when sensor readings go missing. The firmware update and telemetry were verified. The change in fan noise remains to be checked.

On the printer side, Kalico loaded the configuration for a 50-pixel GRB strip on the C-column. The December 13 photo captures the enclosure before the final hookup and light test.

## December 13 · Side skirts and lighting

The side skirts were nearly complete, with the connections hidden inside. An unexpected 1.48 mm difference at the upper corners left the ducts out of alignment. The Matchstick wiring was mostly in place, with one signal connection still to make.

The December ABS slicer projects preserve several skirt variants for sides A, B and C and upper and lower C-tower covers. I also saved separate mirrored and unmirrored PETG diffuser projects for the H2D. Both contain an object named `Light diffusor B column V01`. Those plates record diffuser iterations for the B-column. The Kalico lighting configuration above is for the C-column.

## December 14 · Upper CA Skirt V02 repairs

The first STL exports of the left, middle and right Upper CA Skirts had edges shared by four triangles. In Fusion, those spots traced back to four places where surfaces met along an edge, one on each outer skirt and two on the middle skirt.

The V02 repair adds a local cylindrical relief with a 0.30 mm radius at each contact. All three Fusion exports passed checks for closed, consistently oriented meshes. The checks also confirmed that the separate interior shells sit inside the outer surfaces. The repaired parts still need a print and fit check.

- Checked STLs [Left V02](../stl/side-skirts/Upper%20CA%20Skirt%20Left%20V02.stl), [Middle V02](../stl/side-skirts/Upper%20CA%20Skirt%20Middle%20V02.stl) and [Right V02](../stl/side-skirts/Upper%20CA%20Skirt%20Right%20V02.stl)
- [Complete repaired assembly exported from Fusion v3 as STEP](https://github.com/huskyte/doron300-build/releases/download/cad-v424/Doron300-v424-Fusion-v3.step)

The [Kalico configuration snapshot](../klipper/README.md) documents the settings from the December 9 Klipper Backup.

## December 15 · Portrait display and column lighting

I fitted the upper corner on column C and the cover on the A–C side of column A. The EBB42 is supplied with 24 V over AWG20 wiring. The new 5 V, 50-pixel strip on the EBB42 is `ab_saeule`. The original 50-pixel strip on the Spider H7 is `c_saeule`. Both strips were tested at the printer and work. After rebooting the printer host, Kalico reported both strips and returned to standby.

The 7-inch display now runs KlipperScreen at **480 × 800** with orange accents on an anthracite background. The panel's packed 24-bit framebuffer prevented the stock Xorg driver from rotating the picture. A direct test pattern established the correct direction for the mounted screen. A separate Xorg module now rotates the picture as it copies pixels to the framebuffer, and a libinput calibration matrix maps touch to the portrait layout. I confirmed the image and touch on the panel, then rebooted the host and confirmed that the portrait display loaded again. The [display notes](electronics/klipperscreen-portrait.md) record the configuration and how to return to landscape.

## December 16 · C-column heatpipe and seals

The V01 exports include the vertical BC heatpipe assembly and a double set of seals. The seal export contains 14 separate closed mesh components. The vertical channel export has 15 non-manifold edges and still needs mesh repair before slicing. The [heatpipe STL index](../stl/README.md#heatpipe-v01-exports) links both original exports.

![CAD view of the C-column heatpipe with the seals highlighted in blue.](images/doron300-december-heatpipe-bc.png)

## Next on the bench

- Investigate the lower ESP32-S3 restarts once the printer can be turned around.
- Collect the STL and STEP files and match them to the physical parts.
