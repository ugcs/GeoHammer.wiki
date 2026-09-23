
GeoHammer is not meant to replace full-blown geophysical packages like Oasis Montaj, Prism2 or Geolitix — but a survey rarely ends in GeoHammer either. Once the data has been filtered, cropped and checked, it often needs to be handed off to Oasis Montaj for gridding, levelling, or any other processing that GeoHammer itself does not offer. The **Export as Geosoft (Oasis montaj) database** script closes that gap: it writes the currently opened CSV file out as a Geosoft `.gdb` database that Oasis Montaj can open directly.

Since the script declares the `csv` wildcard in its template, it appears in the _Scripts_ drop-down for **any opened CSV file**, regardless of the sensor it came from.

_Note:_ this script only runs on **Windows**, and only on a machine where **Geosoft Oasis Montaj** (or the Geosoft Desktop Applications runtime) is installed — it relies on Geosoft's own `geosoft.gxpy` Python API to actually write the database.
<br>

**Workflow summary.** <br>
The script uses the opened CSV file and turns it into a Geosoft data line:

* **Selects the channels:** every column pandas recognizes as numeric is exported as a channel; text columns (names, statuses, timestamps stored as strings) are skipped, and the log lists what was skipped.
* **Projects the coordinates:** if the file has `Longitude` and `Latitude` columns, they become the `X`/`Y` channels and are reprojected from WGS84 into the UTM zone matching the average position of the data, so the database opens already georeferenced in Oasis Montaj.
* **Sanitizes channel names:** column names are cleaned up into valid Geosoft channel names (invalid characters replaced, duplicates disambiguated), with `X`/`Y` always placed first as Geosoft expects.
* **Tags known units:** well-known channels — coordinates, `Heading`, `Altitude`, TMI / `Bx`/`By`/`Bz` — get their unit of measure (`m`, `deg`, `nT`) set automatically.
* **Writes the database:** all rows are written as a single line into a new `.gdb` file, named after the input file.

<br>

***

1. Use the "Open files" toolbar button or drag & drop the CSV file you want to hand off to Oasis Montaj.

<div align="center"><img width="1000" alt="image" src="https://github.com/user-attachments/assets/47d6559f-856a-4bdf-a9f9-5944559fe991" /></div>

2. Do whatever cropping, filtering or column processing you need in GeoHammer first — the export is meant to be the last step before leaving GeoHammer, not a replacement for it.

3. In the _Scripts_ panel, choose **Export as Geosoft (Oasis montaj) database**. Since the script declares the wildcard `csv` template, it is available for any CSV file.

<div align="center"><img width="351" height="666" alt="export-02-select-script" src="https://github.com/user-attachments/assets/752a0ffb-34fa-4f8c-a784-d60c7902a3d3" /></div>

4. Click the _"Select"_ button next to **Output folder** and pick where the `.gdb` should be written. This field is required — the script will not run without it.

<div align="center"><img width="351" height="174" alt="export-03-output-folder" src="https://github.com/user-attachments/assets/57189b34-b7be-459d-8a58-22784adf3261" /></div>

5. Click _"Apply"_. The script will automatically download all required dependencies the first time it runs.

If everything worked properly, a message in the log will be shown: <br>

[Reading ...] <br>
[Projecting X/Y to UTM zone 35N (EPSG:32635) from center (...)] <br>
[Geosoft database saved to ...] <br>

Since the script only produces the external `.gdb` file and does not touch the opened CSV, there is nothing to reload in the chart — the database simply appears in the folder you chose, ready to be opened in Oasis Montaj.

<br>
<br>

<div align="center">

One small technical note!

Geosoft expects a named coordinate system catalog entry, not a bare EPSG code — that's why the script picks the UTM zone matching the data's own location (e.g. `WGS 84 / UTM zone 35N`) instead of just tagging the database with `EPSG:32635`.

If `Longitude`/`Latitude` are missing from the file, `X`/`Y` are simply not written and the database is exported without a coordinate system — everything else still works.

</div>
