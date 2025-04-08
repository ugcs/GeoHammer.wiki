| <a href="url"><img src="https://github.com/user-attachments/assets/e09d6ebd-a1ff-4fba-bf38-75a6cc3a39e6" height="500" width="500" ></a> | <a href="url"><img src="https://github.com/user-attachments/assets/cb2c4d7c-1260-4871-b748-c5ca4bde782f" height="450" width="600" ></a> |
| ----- | ----- |

The [SENSYS MagDrone R3](https://shop.sphengineering.com/products/sensys-magdrone-r3) is an ultra-portable magnetometer designed to be mounted on any UAV with a minimum payload capacity of 1 kg. It features two triaxial fluxgate magnetic sensors, a sensor bar, and an onboard data recorder. From serial number SN000200 onward, it includes built-in GPS and supports external GPS for improved geotagging—especially effective when paired with SkyHub and RTK-enabled drones. <br>
The [MagDrone R4](https://shop.sphengineering.com/products/sensys-magdrone-r4) is an ultra light weight magnetometer with 5 triaxial Fluxgates to be attached to any UAV capable to carry 2 kg of payload.
In opposite to the [MagDrone R3](https://shop.sphengineering.com/products/sensys-magdrone-r3), the [MagDrone R4](https://shop.sphengineering.com/products/sensys-magdrone-r4) is used for high resolution mapping in order to detect small and compact objects as well as structures in the ground, such as UXO or archaeological features.

| [MagDrone R3](https://shop.sphengineering.com/products/sensys-magdrone-r3) **Detection Capabilities:** | [MagDrone R4](https://shop.sphengineering.com/products/sensys-magdrone-r4) **Recommended applications:** |
| --------- | --------- |
| * Small objects like F1 hand grenades (up to 0.5 m away) | * Searching for UXO (unexploded ordnance) |
| * Large UXOs like aerial bombs (detectable from several meters) | * Archaeology |
| **Typical Applications:** | * Surveying for any metal objects weighing a few hundred grams or heavier lying underground |
| * UXO detection in inaccessible, flooded, or mined areas |  |
| * Survey and surveillance missions |  |
| * Mine exploration |  |
| * Tracking and monitoring at flexible altitudes |  |


Data used in this tutorial can be downloaded here: [R3](https://app.dronegis.sphengineering.com/project/656b852d9a6dff6e20f7bd0d/dataSet/66827c1b6c8575625b552ff3/map?shared_url=66827f466c8575625b553cc3) and [R4](https://app.dronegis.sphengineering.com/project/656b852d9a6dff6e20f7bd0d/dataSet/6655766490bdd1186b05bd91/map). <br>
Data was gathered using a [MagDrone R3](https://shop.sphengineering.com/products/sensys-magdrone-r3?_pos=2&_sid=dea39dbae&_ss=r) and [MagDrone R4](https://shop.sphengineering.com/products/sensys-magdrone-r4) magnetometer over the [SENSYS - Magnetometers & Survey Solutions](https://sensysmagnetometer.com/) test range.



<div align="center">

| Flight parameters:  | Hardware: |
| ------------- | ------------- |
| Flight altitude 1.0 m from altimeter  | SENSYS MagDrone R3 magnetometer  |
| Flight altitude 0.55 m from the sensor  | DJI M300 RTK drone  |
| Flight velocity: 3 m/s | SkyHub onboard computer with TTF system |

<br>

| Flight parameters:  | Hardware: |
| ------------- | ------------- |
| Flight altitude 1.0 m from altimeter  | SENSYS MagDrone R4 magnetometer  |
| Flight altitude 0.4 m from the sensor  | DJI M300 RTK drone  |
| Flight velocity: 3 m/s | SkyHub onboard computer with TTF system |

</div>


***

1. Before we can do the data processing similar to [R1](https://github.com/ugcs/GeoHammer/wiki/SENSYS-MagDrone-R1-magnetometer-data-processing) and [MagNIMBUS](https://github.com/ugcs/GeoHammer/wiki/SPH-Engineering%60s-MagNIMBUS-atomic-total%E2%80%90field-magnetometer-data-processing) we need to check our template and add a new paragraph for our Rolling Median filter to work.

1.1. Open Your GeoHammer folder/templates/_30-MagDrone-ASC.yaml_ with any text editor, preferably Notepad++.

![image](https://github.com/user-attachments/assets/33b48f6c-6061-43d2-9718-fc19ea82d41a)

1.2. At the very end, add folowing lines:

<div align="center">

      - header: "Total field anomaly [nT] anomaly"
        semantic: "Total field anomaly [nT]_anomaly"
        units: "nT"

</div>
 
It should look like this:

![image](https://github.com/user-attachments/assets/44352be3-a6c9-489a-af2b-6cc347bada74)

Save the file and close it. Now we`re ready to do the processing!


2. Use the “Open files” toolbar button or drag and drop the required file for processing.

![image](https://github.com/user-attachments/assets/ad137f1b-f142-4fd8-8422-1d337e7a58b5)

3. Use the “Select Area” button to choose desired survey area and click “Apply Crop”.

![image](https://github.com/user-attachments/assets/fc387fbf-2103-4360-9d3e-1179c5173172)

4. Choose “Total field anomaly [nT]” in data processing zone for further data processing.

![image](https://github.com/user-attachments/assets/1b2d50be-cd48-451b-9796-9bf9bac2ddd0)

5. Before applying the filters, we can grid the raw data to check if the data was recording correctly and we aren't missing any lines.

* First, we need to enter cell size for our grid. Choosing a number too little will take a lot of time as it needs to generate very small cells, therefore, depending on the survey size and type it's advisable to start with cell size 1/4th of the spacing between lines and gradually decreasing it. Lower cell size gives higher resolution but take more computing power. For our data set we chose the cell size 0.1.<br>
* Second, we need to enter blanking distance. Blanking distance should be sufficient enough to cover areas between flight paths to make up for no-data zones. As our flights had less than 1.0 meter spacing between lines, we can enter 1 for complete blanking for our grid and click "Apply".

| Gridded map | Parameters used in gridding |
| ----- | -----|
| ![image](https://github.com/user-attachments/assets/f549e5ad-b899-469c-a07a-03882702bfe5) | ![image](https://github.com/user-attachments/assets/3766a715-33a3-4c5c-aff1-80164e066fdf) |

6. Let's apply Low-Pass filter. For our dataset we will apply 100 fiducials of cut-off wavelength and click **“Apply"**.

![image](https://github.com/user-attachments/assets/de4c49e1-a9bb-4b64-b2ee-89d17685748a)

7. Next step is to perform **GNSS time-lag correction**. In our case, the time-lag isn't as pronounced after checking the gridded data, but if we test by adding small values, we can see that after applying Time-Lag Correction of just 15 fiducials, anomalies look a bit better than previously:

<div align="center">

| No GNSS Time-lag correction | GNSS Time-lag correction of 15 fiducials |
| ----- | ----- |
| ![image](https://github.com/user-attachments/assets/0696f777-ba92-459d-bbdf-bc8eec768c86) | ![image](https://github.com/user-attachments/assets/a5b5f1e2-958d-4ca0-afc7-4bc6d8877fc1) |

</div>

8. After applying  **Time-lag correction**, next step is to apply **Running median filter**. Using this filter will give us the amplitude of local magnetic anomalies relative to median value. We'll enter a window size of 1250 as we`re interested in smaller anomalies found in the survey area.
* _Note, that applying smaller window will also make noise more prominent._

After applying our Running Median filter, we need to change our data view to **"Total field anomaly [nT]_anomaly"** as this will be our final result. Click on it and apply Gridding once again with the same parameters.

![image](https://github.com/user-attachments/assets/81c3e9fa-05bf-4a5e-bcfd-8856aaee0b25)

We have completed SENSYS MagDrone R3 data processing.

![image](https://github.com/user-attachments/assets/109abedd-fcf7-4f7d-b17c-868ade7f651b)

For comparison, we'll also process SENSYS MagDrone R4 data. By following the same steps as previously, we'll produce anomaly map from SENSYS MagDrone R4 magnetometer data:

![image](https://github.com/user-attachments/assets/c867545b-aebc-42d9-aff3-8bbf56135bbf)

If we need to place marks or export map as .tiff file, you can read about more [here](https://github.com/ugcs/GeoHammer/wiki/Setting-marks-in-the-data). <br>


