Geotagging is a post-processing procedure that embeds precise geospatial coordinates (latitude, longitude (for the .SGY files only), and altitude (for the rest of data files)) into sensor data files, including those produced by magnetometers, ground-penetrating radar (GPR), and related instruments. It is useful because many sensors record measurements without reliable positioning metadata or with positions that are inaccurate due to GNSS limitations, clock drift, system latency or some software errors. By synchronizing sensor observations with high-quality navigation solutions (e.g., RTK/PPK), geotagging enables accurate spatial referencing of each measurement, which is essential for mapping, gridding, and interpretation in GeoHammer, GIS and domain-specific software.
Geotagging is typically necessary when:
* Position and sensor data are logged by separate systems
* RTK/PPK processing is performed after acquisition
* Timestamps do not align perfectly and require time-offset correction
* The acquisition rate differs between the positioning stream and the sensor stream, requiring interpolation.

## Main functions

* Extracts coordinates and altitude from **Position Solution Files** and injects them into data files to update using timestamp-based synchronization
* Interpolates coordinates when observations are not available at the exact acquisition time
* Supports **SEG-Y** files (commonly used for **GPR** data)
* Supports **all GeoHammer templates**

## Templates

| Data files | Position solution files |
| ----- | ----- |
| Echo sounder NMEA log | RTKLib `.pos` files |
| SENSYS MagDrone R1 and R3 data (_.CSV_) | KlauPPK `.pos` files |
| Geometrics MagArrow data (_.CSV_) | UgCS SkyHub `position.csv` logs |
| SEG-Y files with GPR data
| Potentially any _.CSV_ format via a custom template

Previously, UGcS-Geotagger was distributed as a standalone application; it has now been fully integrated into GeoHammer as a built-in workflow component.

<br>

In this tutorial we'll use data MagArrow Mk2 magnetometer data, that can be downloaded [here](https://app.dronegis.sphengineering.com/project/65e10a3bd1d52f0c525f3b1c/dataSet/65e10a3bd1d52f0c525f3b29/map). <br>
Data was gathered using a [Geometrics MagArrow Mk2 magnetometer](https://shop.sphengineering.com/products/geometrics-magarrow) over the SPH Engineering's test range with buried pipes and barrels.<br>
Comprehensive analysis of this survey **"UAV-based magnetometer comparison: utilities detection test"** can be read [here](https://www.sphengineering.com/news/uav-based-magnetometer-comparison-utility-test).
<br>

***
<br>

<div align="center">

**0. Prior any work is done to the existing files, make a backup for both position and data files, as they will be overwritten!**

</div>

1. First, we need to export **MagArrow Mk2 data** (.magdata) into a .CSV (raw data output) file format using [Geometrics Survey Manager](https://www.geometrics.com/software/survey-manager/)
As we are doing all the filtering in GeoHammer, we'll leave decimation (samples/sec) filter box untouched and include records without locations as we'll use our position file for precise coordinates.

<img width="410" height="428" alt="image" src="https://github.com/user-attachments/assets/de088beb-1ebd-49d9-a7c2-d1555d29cfe1" />

2. Now that we have the more easily usable _.csv_ file, we can start GeoHammer and open the Geotagging function.

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/ba90f797-e32b-4bfb-8f5e-71be06dd77c2" />

<br>

3. In the **'Position Files'** window we can _Drag&Drop_ our position _.csv_ file (or use the **Add file** button). <br>
If there are multiple position and data files, you can set the specific folder and Geotagging function will automatically link them, for example, if you have two folders, one with position files, other with data files. In this window, you can also look at the start/end time so that you can be sure, the correct files have been chosen. <br>
When you have imported your data and position file, click on blue **Process** button at the bottom of the window.

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/f3a1af61-f4c3-46c3-8e50-0629a6e8da63" />

When the Geotagging function has been completed, we can open the newly-acquired, GNSS precise data file in Geohammer and do the rest of processing.
For comparison, we'll show an unmodified flight, where the RTK wasn`t properly working and the newly made file, with precise coordinates.

<img width="1000" height="750" alt="image" src="https://github.com/user-attachments/assets/988dac87-dc4c-41f8-a1d2-1973537d6933" />

<br>
Note, that small upper flight part where only blue line is visible is due to the RTK system starting to work properly (hence, overlapping the red line), as the surveyer had to change drone batteries to fully complete all the intended flight task.
