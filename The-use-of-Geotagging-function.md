Geotagging is a post-processing procedure that embeds precise geospatial coordinates (latitude, longitude (for the .SGY files only), and altitude (for the rest of data files)) into sensor data files, including those produced by magnetometers, ground-penetrating radar (GPR), and related instruments. It is useful because many sensors record measurements without reliable positioning metadata or with positions that are inaccurate due to GNSS limitations, clock drift, system latency or some software errors. By synchronizing sensor observations with high-quality navigation solutions (e.g., RTK/PPK), geotagging enables accurate spatial referencing of each measurement, which is essential for mapping, gridding, and interpretation in GeoHammer, GIS and domain-specific software.
Geotagging is typically necessary when:
* Position and sensor data are logged by separate systems
* RTK/PPK processing is performed after acquisition
* Position and sensor records are not taken at the same moments and must be matched by timestamp
* The acquisition rate differs between the positioning stream and the sensor stream, requiring interpolation.

## Main functions

* Extracts coordinates and altitude from **Position Solution Files** and injects them into data files to update using timestamp-based synchronization
* Interpolates coordinates when observations are not available at the exact acquisition time
* Supports **SEG-Y** files (commonly used for **GPR** data)
* Supports **GeoHammer CSV templates** whose data has a timestamp
* Does not support GSSI **.DZT** files and **NMEA** logs

## Templates

| Data files | Position solution files |
| ----- | ----- |
| Echo sounder logs (_.svlog_) | RTKLib `.pos` files |
| SENSYS MagDrone R1 and R3 data (_.CSV_) | KlauPPK `.pos` files |
| Geometrics MagArrow data (_.CSV_) | UgCS SkyHub `position.csv` logs |
| SEG-Y files with GPR data
| Potentially any _.CSV_ format via a custom template

Previously, UGcS-Geotagger was distributed as a standalone application; it has now been fully integrated into GeoHammer as a built-in workflow component.

<br>

In this tutorial we'll use data MagArrow Mk2 magnetometer data, that can be downloaded [here](https://app.dronegis.sphengineering.com/api/v1/shared_urls/664c51dc90bdd1186b026fe1). <br>
Data was gathered using a [Geometrics MagArrow Mk2 magnetometer](https://shop.sphengineering.com/products/geometrics-magarrow) over the SPH Engineering's test range with buried pipes and barrels.<br>
Comprehensive analysis of this survey **"UAV-based magnetometer comparison: utilities detection test"** can be read [here](https://www.sphengineering.com/news/uav-based-magnetometer-comparison-utility-test).
<br>

***
<br>

<div align="center">

**0. Before processing, make a backup of the data files, as they will be overwritten in place! Position files are only read and never changed.**

</div>

1. First, we need to export **MagArrow Mk2 data** (.magdata) into a .CSV (raw data output) file format using [Geometrics Survey Manager](https://www.geometrics.com/software/survey-manager/)
As we are doing all the filtering in GeoHammer, we'll leave decimation (samples/sec) filter box untouched and include records without locations as we'll use our position file for precise coordinates.

<img width="410" height="428" alt="image" src="https://github.com/user-attachments/assets/de088beb-1ebd-49d9-a7c2-d1555d29cfe1" />

2. Now that we have the more easily usable _.csv_ file, we can start GeoHammer and open the Geotagging function.

<img width="1268" height="759" alt="image" src="https://github.com/user-attachments/assets/d431099a-07ec-467e-86bf-d1a85ac15620" />

<br>

3. In the **Position Files** window, drag and drop the position `.csv` file, or use the **Add file** button. <br>
If you have multiple position and data files, you can specify the relevant folders, and the Geotagging function will automatically link the corresponding files. For example, this is useful when one folder contains position files and another folder contains data files. In this window, you can also check the start and end times to make sure the correct files have been selected. <br>
Once the data file and position file have been imported, click the blue **Process** button at the bottom of the window.

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/85a96c69-1a9c-462b-9b98-5091f397d8c7" />

When the Geotagging function has been completed, the data files have new, GNSS precise coordinates:
* Data files that were **not open** in GeoHammer are overwritten in place. Open them in GeoHammer and do the rest of processing.
* Data files that were **already open** in GeoHammer are updated only in GeoHammer, and their undo history is cleared. **Save** them to write the new coordinates to disk.
For comparison, we'll show an unmodified flight, where the RTK wasn`t properly working and the newly made file, with precise coordinates.

<img width="1000" height="750" alt="image" src="https://github.com/user-attachments/assets/4405f972-daa0-4d48-b791-074f29937451" />
