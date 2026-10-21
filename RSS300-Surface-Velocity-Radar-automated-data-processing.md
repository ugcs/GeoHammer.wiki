<div align="center">

| <img width="382" height="396" alt="image" src="https://github.com/user-attachments/assets/b3e775d4-1b8b-49e6-9614-6d738d30aa2a" /> | <img width="460" height="381" alt="image" src="https://github.com/user-attachments/assets/7132aad5-d251-41e0-b18f-39f6e563b4b9" /> |
| ----- | ----- |

</div>
The Geolux RSS Doppler radar payload enables airborne measurements of surface-flow velocity in rivers and streams at very high spatial resolution. The payload is based on the Geolux RSS surface velocity radar, originally developed for static deployment on a fixed platform above a river channel. For UAV operation, the instrument has been modified to support aerial installation, interface with the UAV onboard computer, and transmit measurements in real time despite being mounted on a moving platform.

A key advantage of UAV-based sensing is the ability to conduct measurements in locations that are difficult to access or lack existing monitoring infrastructure. Data acquisition can be fully automated via the SkyHub onboard computer and UgCS mission-planning software, allowing the UAV-mounted sensor to collect measurements at predefined sampling points.

The Geolux RSS surface velocity Doppler radar is a continuous-wave (CW) Doppler radar operating in the K-band at 24.125 GHz. This frequency range is licence-exempt in many jurisdictions, enabling operation without the need for dedicated spectrum authorization in most regions. The effective isotropic radiated power (EIRP) is below 100 mW, which remains well within established health and safety limits.

The UAV application assumes that, for each observation, the drone hovers in a stationary position at a prescribed altitude, with the radar oriented upstream or downstream along the flow direction. The recommended acquisition time per measurement point is approximately 30 seconds. The radar reports a spatially averaged surface-flow velocity over a footprint of several square metres, with the footprint area increasing as flight altitude increases. An optimal operating altitude is typically around 5 m above the water surface.

Measurement quality, expressed as the signal-to-noise ratio, is strongly influenced by water-surface roughness as well as the magnitude of the flow velocity. Consequently, higher-velocity flows are generally measured more robustly than low-velocity flows.
<br>
<br>
Geolux RSS and all necessary to use it on the drones were developed and tested in the frame of UAWOS (Unmanned Airborne Water Observing System) project: [https://uawos.dtu.dk](https://uawos.dtu.dk)
<br>
<br>

To streamline data processing, a Python script was developed and integrated into GeoHammer. The implementation is based on the *UAWOS_processing* repository made by Peter Bauer-Gottwein and Xinqi Hu.

**Workflow summary.** <br>
The script reads the SEG-Y file as it is saved on disk and finds the marks stored in its trace headers. Everything before the first mark with number 1 is skipped.
For each detected mark, the script:

* **Extracts data after the mark:** selects the traces from the marked trace up to halfway to the next mark (for the last mark, up to the end of the file).
* **Derives a representative spectrum:** averages the Doppler/velocity spectra across the selected traces.
* **Estimates surface velocity using two approaches:**

  * *Raw velocity*—the velocity corresponding to the maximum spectral peak.
  * *Full-waveform velocity*—a Gaussian peak fit (using curve_fit) to estimate a smoothed peak location.
* **Retrieves associated metadata:**

  * **Timestamp (UTC):** read from standard SEG-Y trace header fields (year, day, hour, minute, second).
  * **GNSS and ancillary information:** longitude, latitude, altitude, and a vendor-defined direction
* **Exports results:** writes all derived parameters and metadata to a comma-separated CSV file named after the SEG-Y file, `<file name>_processed.csv`, in the same folder as the SEG-Y file. An existing file with this name is overwritten.
* **Applies basic post-processing:** computes a cleaned direction sign based on the track geometry, saves the updated CSV, and opens it in the default application of your system (for example Excel).

The opened SEG-Y file itself is not changed by the script.

<br>

Let's acquire some data!

***

1. Use the “Open files” toolbar button or drag and drop the required file for processing.

<img width="1194" height="671" alt="image" src="https://github.com/user-attachments/assets/cdf6970e-ca2d-4bed-a20c-09c765396a93" />

2. Usually, the second step is to crop the survey area, but in this case, no additional cropping is needed to limit the flight path. Open the **Scripts** section, select **RSS data processing** and click **Apply**. The script has no parameters.

<img width="1676" height="660" alt="image" src="https://github.com/user-attachments/assets/ab3927a6-3c19-4748-8722-6d376312bc98" />

<br>
<br>
After all required dependencies have been installed automatically and the script has finished running, the `<file name>_processed.csv` file is created next to the SEG-Y file and opens automatically.
<br>
<br>

<div align="center">

<img width="937" height="641" alt="image" src="https://github.com/user-attachments/assets/e1863e64-df92-4b83-b409-abc4be5a674e" />

</div>

<br>

If the source SEG-Y (.sgy) file contains no marks, the processing script cannot calculate surface velocity because it relies on those marks to segment the data. The script then stops with the message _"No marks found in this file. Please add marks, reload the file, and try again."_ This most often happens when the RSS300 is used manually in small or narrow/shallow rivers, where recording marks isn’t necessary, or when the .sgy has been edited/re-saved/converted and the original mark information was removed or shifted.

The workaround is to open the .sgy in GeoHammer, add the required marks manually at the appropriate positions (based on your workflow or field notes), and write a new file with **"Save to..."**. Then open the new file in GeoHammer and run the processing script on it.

_Note:_ the script reads the SEG-Y file as it is on disk. Marks and cropping made in GeoHammer reach the script only after they are written into a new file with "Save to..." — plain "Save" keeps them in the GeoHammer sidecar file (`.geohammer`), which the script does not read. "Save to..." numbers the marks from 1 in file order.

In our case, the data was recorded at four separate spots, so we will obtain a set of results for each location. First, we will trim the flight to keep only the sections where surface velocity was actually recorded.


| <img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/4fcf8b05-dcff-4866-b239-0682fae0a0bc" /> | <img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/3803002a-b627-4cb6-ae41-8565725c0408" /> |
| ------------- | ------------- |

Next, we place multiple marks on each of those zones and write the result to a new file with "Save to...".

<img width="1800" height="400" alt="image" src="https://github.com/user-attachments/assets/c2c1442e-a1d2-4ef9-ba56-3eebd6b87955" />

Now we can open the new .sgy file, run the RSS script on it and get the results.

<img width="929" height="352" alt="image" src="https://github.com/user-attachments/assets/5d428891-5f12-4447-ad21-21922aaa2962" />
