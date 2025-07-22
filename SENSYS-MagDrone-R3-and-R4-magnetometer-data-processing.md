| <a href="url"><img src="https://github.com/user-attachments/assets/e09d6ebd-a1ff-4fba-bf38-75a6cc3a39e6" height="500" width="500" ></a> | <a href="url"><img src="https://github.com/user-attachments/assets/cb2c4d7c-1260-4871-b748-c5ca4bde782f" height="450" width="600" ></a> |
| ----- | ----- |

The [SENSYS MagDrone R3](https://shop.sphengineering.com/products/sensys-magdrone-r3) is an ultra-portable magnetometer designed to be mounted on any UAV with a minimum payload capacity of 1 kg. It features two triaxial fluxgate magnetic sensors, a sensor bar, and an onboard data recorder. From serial number SN000200 onward, it includes built-in GPS and supports external GPS for improved geotagging—especially effective when paired with SkyHub and RTK-enabled drones. <br>
The [MagDrone R4](https://shop.sphengineering.com/products/sensys-magdrone-r4) is an ultra light weight magnetometer with 5 triaxial Fluxgates to be attached to any UAV capable to carry 2 kg of payload.
In opposite to the [MagDrone R3](https://shop.sphengineering.com/products/sensys-magdrone-r3), the [MagDrone R4](https://shop.sphengineering.com/products/sensys-magdrone-r4) is used for high resolution mapping in order to detect small and compact objects as well as structures in the ground, such as UXO or archaeological features.


Data used in this tutorial can be downloaded here: [R3](https://app.dronegis.sphengineering.com/project/656b852d9a6dff6e20f7bd0d/dataSet/66827c1b6c8575625b552ff3/map?shared_url=66827f466c8575625b553cc3) and [R4](https://app.dronegis.sphengineering.com/project/656b852d9a6dff6e20f7bd0d/dataSet/6655766490bdd1186b05bd91/map). <br>
Data was gathered using a [MagDrone R3](https://shop.sphengineering.com/products/sensys-magdrone-r3?_pos=2&_sid=dea39dbae&_ss=r) and [MagDrone R4](https://shop.sphengineering.com/products/sensys-magdrone-r4) magnetometer over the [SENSYS - Magnetometers & Survey Solutions](https://sensysmagnetometer.com/) test range.


***


1. Use the “Open files” toolbar button or drag and drop the required file for processing.

![image](https://github.com/user-attachments/assets/ad137f1b-f142-4fd8-8422-1d337e7a58b5)

2. Use the “Select Area” button to choose desired survey area and click “Apply Crop”.

![image](https://github.com/user-attachments/assets/fc387fbf-2103-4360-9d3e-1179c5173172)

3. Choose “TMI” in data processing zone for further data processing.

![image](https://github.com/user-attachments/assets/eced445d-baaa-46af-86c4-69eec4177eac)

4. Before applying the filters, we can grid the raw data to check if the data was recording correctly and we aren't missing any lines.

* First, we need to enter cell size for our grid. Choosing a number too little will take a lot of time as it needs to generate very small cells, therefore, depending on the survey size and type it's advisable to start with cell size 1/4th of the spacing between lines and gradually decreasing it. Lower cell size gives higher resolution but take more computing power. For our data set we chose the cell size 0.1.<br>
* Second, we need to enter blanking distance. Blanking distance should be sufficient enough to cover areas between flight paths to make up for no-data zones. As our flights had less than 1.0 meter spacing between lines, we can enter 1 for complete blanking for our grid and click "Apply".
* For better visual interpretation we can enable **hill-shading** and **smoothing** and set dedicated **range** as well.

| Gridded map | Parameters used in gridding |
| ----- | -----|
| <img width="1001" height="173" alt="image" src="https://github.com/user-attachments/assets/330edd54-0acd-4e2f-9290-3085c93c3324" /> | <img width="345" height="290" alt="image" src="https://github.com/user-attachments/assets/c82f6889-9e84-42d5-bf5f-4003036776fa" /> |

5. Let's apply Low-Pass filter. For our dataset we will apply 100 fiducials of cut-off wavelength and click **“Apply"**.

![image](https://github.com/user-attachments/assets/de4c49e1-a9bb-4b64-b2ee-89d17685748a)

6. Next step is to perform **GNSS time-lag correction**. In our case, the time-lag isn't as pronounced after checking the gridded data, but if we test by adding small values, we can see that after applying Time-Lag Correction of just 15 fiducials, anomalies look a bit better than previously:

<div align="center">

| No GNSS Time-lag correction | GNSS Time-lag correction of 15 fiducials |
| ----- | ----- |
| <img width="428" height="299" alt="image" src="https://github.com/user-attachments/assets/ee7634b4-08b6-4af7-8799-94cdd541d4fc" />| <img width="456" height="298" alt="image" src="https://github.com/user-attachments/assets/009ea161-2a00-42b2-b3e1-8209ca801f74" /> |

</div>

7. After applying  **Time-lag correction**, next step is to apply **Running median filter**. Using this filter will give us the amplitude of local magnetic anomalies relative to median value. We'll enter a window size of 1250 as we`re interested in smaller anomalies found in the survey area.
* _Note, that applying smaller window will also make noise more prominent._

After applying our Running Median filter, we need to change our data view to **"TMI_anomaly"** as this will be our final result. Click on it and apply Gridding once again with the same parameters.

![image](https://github.com/user-attachments/assets/bb42a96d-600a-44d8-9db6-f424fabf20d6)

We have completed SENSYS MagDrone R3 data processing.

<img width="1059" height="197" alt="image" src="https://github.com/user-attachments/assets/08311a89-aa22-473f-aa74-d7c4994e1ebb" />

For comparison, we'll also process SENSYS MagDrone R4 data. By following the same steps as previously, we'll produce residual anomaly map from SENSYS MagDrone R4 magnetometer data (without flight path lines):

<img width="1026" height="186" alt="image" src="https://github.com/user-attachments/assets/5d4277a5-ef31-43d7-bc6d-01e03c4d8b72" />

If we need to place marks or export map as .tiff file, you can read about more [here](https://github.com/ugcs/GeoHammer/wiki/Setting-marks-in-the-data). <br>


