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
Geolux RSS and all necessary to use it on the drones were developed and tested in the frame of UAWOS (Unmanned Airborne Water Observing System) project: [(https://uawos.dtu.dk.)](https://uawos.dtu.dk.)
<br>
<br>

To streamline data processing, a Python script was developed and integrated into GeoHammer. The implementation is based on the *UAWOS_processing* repository made by Peter Bauer-Gottwein and Xinqi Hu.

**Workflow summary.** <br>
The script uses opened SEG-Y file and identifies embedded marks by scanning trace headers for the byte sequence.
For each detected mark, the script:

* **Extracts data around the event:** selects a window of traces surrounding the marked trace.
* **Derives a representative spectrum:** averages the Doppler/velocity spectra across the selected traces.
* **Estimates surface velocity using two approaches:**

  * *Raw velocity*—the velocity corresponding to the maximum spectral peak.
  * *Full-waveform velocity*—a Gaussian peak fit (using curve_fit) to estimate a smoothed peak location.
* **Retrieves associated metadata:**

  * **Timestamp (UTC):** read from standard SEG-Y trace header fields (year, day, hour, minute, second).
  * **GNSS and ancillary information:** longitude, latitude, altitude, and a vendor-defined direction
* **Exports results:** writes all derived parameters and metadata to a CSV file (`*_processed.csv`), including velocities in m/s.
* **Applies basic post-processing:** computes a cleaned direction sign based on the track geometry, saves the updated CSV, and (where supported) attempts to open the output file automatically.

<br>

Let's acquire some data!

***

1. Use the “Open files” toolbar button or drag and drop the required file for processing.

<img width="1436" height="650" alt="image" src="https://github.com/user-attachments/assets/bc7cd621-69a1-42ff-acc2-61b4731d4fdf" />

2. Usually at the second step, we do area cropping, but we don`t need to do anything else here to limit the flight path. Open up the 'Scripts' part and choose 'RSS data processing'. A small checkbox and text box will be shown:
* If the checkbox is left unchecked, the script will not save the processed velocity data, but will open it up on the screen.
* If the checkbox is checked, you'll need to provide the output folder, where the processed data will be saved.

For now, let`s leave it unchecked as we just need to see the data and click apply.

<img width="1274" height="621" alt="image" src="https://github.com/user-attachments/assets/b174b2e8-6621-4b04-8b22-4a98006d2945" />

<br>
<br>
After all the necessary dependencies are automatically installed and the script is completed, a CSV (comma-delimited) file will be opened.
<br>
<br>

<div align="center">

<img width="937" height="641" alt="image" src="https://github.com/user-attachments/assets/e1863e64-df92-4b83-b409-abc4be5a674e" />

</div>