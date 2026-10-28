<!-- TBD: embed the video walkthrough here when it is ready -->

<div align="center">

<img width="200" height="450" alt="Patch test route: six lines over the surveyed stretch" src="https://github.com/user-attachments/assets/61a2c75e-e50f-4948-ab52-b313ffe1a53e" />

</div>

If you fly a **Cerulean Surveyor** multibeam echosounder (for example SPH Engineering's [EchoNIMBUS-MBES](https://shop.sphengineering.com/products/echonimbus-mbes)) and need to plan a patch test, this page shows how to build the route in GeoHammer. **The function is free: no GeoHammer license is needed.**

A multibeam echosounder needs to be calibrated for the small misalignments between the sonar head and the vessel/drone — roll, pitch, yaw and the timing latency between position and sounding. This calibration, the **patch test**, is done by flying the same stretch of seabed several times in a fixed pattern: the same line forward and back, and two lines offset to either side, forward and back. Planning that pattern by hand — picking the right offset for the water depth, keeping the shape flyable, exporting it as a route — is fiddly and easy to get wrong. The **MBES Patch Test route** script builds the whole six-line pattern automatically from a line you already surveyed, and writes it out as a KML route ready for mission planning.

<br>

***

## Before you start

**1. Install GeoHammer.** Download the latest build from the [releases page](https://github.com/ugcs/GeoHammer/releases/latest) and pick the installer for your system in the _Assets_ section. The free version is enough. See [Quick Start](https://github.com/ugcs/GeoHammer/wiki/Quick-Start) for a tour of the interface.

**2. Install Python and connect it to GeoHammer.** The route is built by a Python script that ships with GeoHammer.

* Install Python 3.8 or newer from [python.org](https://www.python.org/downloads/).
  > **TBD:** recommended Python version and any installer options (e.g. _"Add python.exe to PATH"_ on Windows) — check with Semin.
* In GeoHammer open _Settings_ and set _Python Executor Path_ to the Python interpreter (for example `C:\Users\<you>\AppData\Local\Programs\Python\Python312\python.exe` on Windows or `/usr/local/bin/python3` on macOS).
* The script needs the `scipy` and `Shapely` packages. GeoHammer installs them automatically on the first run, so the first run needs an internet connection. Without internet, install them by hand: `python -m pip install scipy shapely`.
* To check that scripts are connected, open any SVLOG file and look at the _Scripts_ tab of the right-hand panel: the _Select script_ drop-down should list the scripts available for this file.
  > **TBD:** any other setup steps Semin had to do on a clean machine.

More details: [Getting Started with Python Scripts](https://github.com/ugcs/GeoHammer/wiki/Getting-Started-with-Python-Scripts).

**3. Check your input data.**

* An **SVLOG log of a Cerulean Surveyor** multibeam sonar. An OmniScan (side-scan) log does not work: a side-scan sonar records no soundings.
* At least **one straight line** over a slope or a distinct seabed feature.
* The **depth change** along the line should be at least **2×** (the deepest point is at least twice as deep as the shallowest). With a flatter bottom the route is still built, but the patch test may not resolve roll and pitch well.

**4. Record the source line.** If you plan the patch test before going to the site, record the source line during a preliminary flight:

* choose a straight line across a slope or over a distinct feature (a channel edge, a mound, a pier footing);
* > **TBD:** recommended line length, flight altitude above water and speed — check with the MBES team.

<br>

***

## Building the route

1. **Open the SVLOG file** recorded by the Cerulean Surveyor: click _"Open files"_ on the toolbar or drag & drop the file into the GeoHammer window. The survey track appears on the map (use _"Toggle GPS track layer"_ if it is hidden) and the sonar data, such as _Depth_, appears in the chart. The file is recognized as a multibeam log if **MBES Patch Test route** is listed in the _Scripts_ tab (step 2).

   GeoHammer treats a freshly opened SVLOG as a single line covering the whole recording (index `0`). If the patch test stretch is only part of a longer survey, cut it out as its own line first: double-click the track on the map and use the _"Split the line"_ tool, then delete the parts you don't need — see [Cerulean Surveyor 240-16 MBES](https://github.com/ugcs/GeoHammer/wiki/Cerulean-Surveyor-240‐16-MBES), steps 2–5. Pick a straight stretch over a slope or a distinct seabed feature, with a real depth change along it.

<div align="center">

<img width="900" alt="SVLOG file opened in GeoHammer: track on the map and the depth chart" src="https://github.com/user-attachments/assets/c614596f-f1d8-459f-be85-4264b6fe15ff" />

</div>

2. In the right-hand panel switch to the _Scripts_ tab and choose **MBES Patch Test route** in the _Select script_ drop-down.

   > **Script not in the list?** Check that the opened file is a Cerulean Surveyor log (not OmniScan) and that the file is selected, so its chart is active. If the drop-down is empty for every file, Python is not set up — see [Before you start](#before-you-start).

<div align="center">

<img width="350" alt="Scripts tab with MBES Patch Test route selected" src="https://github.com/user-attachments/assets/9556ed9f-0509-4806-b433-665a6d23dbb6" />

</div>

3. Set **Survey line** to the line you picked (`0` if you didn't split the file). Either type its index into the spinner (the valid range for the opened file is shown next to the label, e.g. `(0-5)`), or first click the line on the chart or the map to select it, then click _"Use selected"_. GeoHammer hands the script only the data of that one line, so the rest of the recording is never touched.

<div align="center">

<img width="350" alt="Survey line and Output folder parameters" src="https://github.com/user-attachments/assets/6ea8df77-22da-4314-b4ce-18742da53846" />

</div>

4. Click the _"Select"_ button next to **Output folder** and pick where the KML should be written. This field is required.

5. Click _"Apply"_.

   While the script runs, the status bar at the bottom shows its output and the _Scripts_ panel is locked.
   > **TBD:** typical run time for a line of a few hundred metres.

   On success the status bar ends with:

   ```
   Patch test route saved to <output folder>/<file name>_line<N>_patchtest.kml
   ```

   Before that, the script reports the line it read, for example `Line 0: 1250 pings, depth 3.10-8.40 m, change 2.71x`. If the depth change is too small, it also prints:

   ```
   WARNING: depth change is below 2x, the patch test may not resolve pitch and roll
   ```

   The KML is still written, but the patch test over this stretch may not resolve roll and pitch. Pick another stretch with a steeper slope, or record a new source line over more pronounced relief.

   If the script fails, an error dialog shows the last lines of its output — see [Troubleshooting](#troubleshooting).

<br>

***

## What's next

**1. Check the result.** The KML is saved in the output folder as `<file name>_line<N>_patchtest.kml`, for example `2026-05-15-08-11-27-sonar-0_line2_patchtest.kml`. Open it in Google Earth or in UgCS to have a look.

> **TBD:** can the KML be shown in GeoHammer itself?

A normal result is three lines side by side: the surveyed centerline and one offset line on each side, each in the KML twice (once in each direction). Over a flat bottom the offset lines are parallel to the centerline; over a sloping bottom they curve slightly, moving further out where the water is deeper — see [How it works](#how-it-works).

<div align="center">

<img width="1000" alt="Resulting patch test route: centerline and two offset lines" src="https://github.com/user-attachments/assets/ed17946c-f6e3-48f4-96f7-6d81976866d0" />

</div>

**2. Import into UgCS.**

> **TBD:** step by step — how to import the KML, turn the lines into a route, and which flight parameters to set (altitude, speed, turns). Check with Semin where he got stuck.

The KML lines are named `L1`–`L6` and stored in the order `L1, L4, L5, L2, L3, L6`. Fly them in this order and don't rearrange them: each line starts right where the previous one ended, so the drone flies back and forth across the site without long transits, and every line is flown once in each direction.

**3. Fly and process.** After the flight, process the patch test lines in BeamworX or other MBES software to compute the roll, pitch, yaw and latency offsets.

> **TBD:** link to the patch test course in SPH Academy.

<br>

***

## Troubleshooting

| Problem | What to do |
| --- | --- |
| **MBES Patch Test route** is not in the _Scripts_ list | Open a Cerulean Surveyor SVLOG and select it so its chart is active. If no scripts are listed for any file, set _Python Executor Path_ in _Settings_ — see [Before you start](#before-you-start). |
| Python error on start, or packages fail to install | Check that _Python Executor Path_ points to Python 3.8 or newer. The first run needs internet to install `scipy` and `Shapely`; offline, install them with `python -m pip install scipy shapely`. See [Dependencies](https://github.com/ugcs/GeoHammer/wiki/Getting-Started-with-Python-Scripts#dependencies). |
| _"This script cannot be applied to an Omniscan log"_ | The file is an OmniScan (side-scan) log. A patch test needs a Cerulean Surveyor multibeam log. |
| _"Selected line has fewer than two pings with both position and depth"_ | The selected line has no GPS positions or no depth. Check that the right line is selected and that the track is shown on the map. |
| _"Line is shorter … than the waypoint spacing"_ | The selected line is too short. Pick a longer stretch. |
| _"Output folder does not exist"_ | Select an existing folder in **Output folder**. |
| _"WARNING: depth change is below 2x"_ | The bottom is too flat along the line. Pick a stretch with a steeper slope, or record a new source line. |
| The KML is empty or the lines look wrong | Check that the source line is straight and that the depth chart has no gaps or spikes along it. |

> **TBD:** add problems found while testing on a clean machine.

<br>

***

## How it works

The script works on the single survey line you pick from the opened file:

* **Reads the line:** extracts each ping's position (from the embedded NMEA sentences) and depth (the nadir-most beam of the multibeam swath), then smooths the depth with a rolling median to suppress noise.
* **Checks the depth change:** a patch test needs the bottom to actually get shallower/deeper along the line to resolve pitch and roll — if the deepest point is less than 2× the shallowest, the script still builds the route but warns that the test may not resolve them well.
* **Builds three tracks:** the surveyed centerline, and a track offset to each side by the swath's edge distance at that point (local water depth × half the sonar's beam width) — placing the offset lines where they overlap the centerline's own swath edge, which is what lets the yaw offset be computed later.
* **Turns each track into a flyable route:** the dense, GPS-noisy track is simplified to the waypoints that actually define its shape, thinned so no two waypoints sit closer than a metre apart, and any turn sharper than 90° is smoothed out by dropping the offending waypoint — repeated until nothing is left to fix.
* **Writes the KML:** all six lines are written as `L1`–`L6` placemarks into a single KML file: `L1`/`L2` along the centerline (there and back), `L3`/`L4` and `L5`/`L6` along the two offset lines.

**Offset distance.** The offset lines aren't placed at a fixed distance: at every point they sit as far from the centerline as the sonar's own swath reaches at the local depth (`depth × tan(half beam width)`), recomputed continuously along the track. This is why a straight input line over a sloping bottom produces offset lines that curve slightly to follow it, rather than a perfectly straight line to either side.

**Line order.** The six lines are written in the order `L1, L4, L5, L2, L3, L6`, not `L1..L6`, so that each leg starts where the previous one ended: centerline forward, first offset back, second offset forward, centerline back, first offset forward, second offset back.
