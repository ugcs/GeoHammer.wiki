
<img width="1000" height="290" alt="image" src="https://github.com/user-attachments/assets/29e386f5-01ad-499b-af64-2568989c3766" />


Manually marking anomalies can be time-consuming, especially in the field when fast data processing is required. GeoHammer allows you to automatically detect and mark anomalies in magnetic datasets quickly and accurately. The created marks can also be exported as `.kml` files for use in GIS applications, viewed in Google Maps or Google Earth, or opened directly in UgCS.

_Note:_ To use the available scripts in GeoHammer, you must first install [Python.](https://www.python.org/downloads/)
<br>
You can purchase GeoHammer Pro [here](https://shop.sphengineering.com/products/geohammer-pro).

Data used in this tutorial:
[MagNIMBUS magnetometer data.](https://app.dronegis.sphengineering.com/project/656b852d9a6dff6e20f7bd0d/dataSet/656b85499a6dff6e20f7bd0e/map)

Downlaod **2023-07-06 MagNIMBUS single-sensor.zip** and select **2023-07-06-12-38-33-quspin.csv**.

_Always make a backup file, before doing any data processing!_
***

First, we need to do the standard procedure of processing our data.

1. Use the “Open files” toolbar button or drag & drop the required file for processing.

<img width="831" height="335" alt="image" src="https://github.com/user-attachments/assets/fb1b2f82-c835-4f0b-a2a1-d58ed31a436d" />

2. Use the **Select Area** button to choose the desired survey area, then click **Apply Crop**.

<img width="535" height="244" alt="image" src="https://github.com/user-attachments/assets/62fa294d-aea2-42e3-b4fa-720dc5e81b91" />

3. Select **TMI** for further data processing.

<img width="349" height="298" alt="image" src="https://github.com/user-attachments/assets/3f4e56c3-f065-41a9-9319-f9969b169200" />

4. Apply 'Low-pass filter' of 100 fiducials.

<img width="332" height="104" alt="image" src="https://github.com/user-attachments/assets/0ab49dc5-0c3b-4d87-a642-cb03f1c55330" />

5. Apply 'GNSS time-lag' correction of -125 fiducials

<img width="332" height="112" alt="image" src="https://github.com/user-attachments/assets/604f1837-5dd4-4159-b98b-a794b70a0189" />

6. Now, apply the **Running median filter**. Since the survey area is approximately 70 m long, the data sampling rate was 50 Hz, and the drone velocity was 2 m/s, a rolling median of approximately **1800 fiducials** can be used.

<img width="223" height="102" alt="image" src="https://github.com/user-attachments/assets/e7023309-8e9b-4d08-aa3e-32c5d2a3e293" />

7. Next we need to choose 'TMI_LPF_LAG_RM' in our data processing tab.

<img width="352" height="331" alt="image" src="https://github.com/user-attachments/assets/cd65867b-7d7a-4252-9031-1d945053f8f8" />

8. Before we can use our script for automatic target picking, we need to save our file.

<img width="164" height="71" alt="image" src="https://github.com/user-attachments/assets/7d17b5ec-fb1f-45b0-86f5-9cb08fbbf4c7" />

9. In the lower part of the processing tab, choose **Scripts** and select **UXO Anomaly Marker.py**.

<img width="323" height="203" alt="image" src="https://github.com/user-attachments/assets/7a9f51ee-bc60-43a0-b16f-0dea56ad06bf" />

10. While observing the main data window, we can make notes of what parameters we should apply in anomaly marking script. By checking the min/max values of our magnetic data, we can estimate what threshold we should use for our data.

<img width="739" height="786" alt="image" src="https://github.com/user-attachments/assets/23ef828a-1a78-4337-a7bb-5b02f33d2213" />

11. In the script parameters window, select the values to be used for the data. First, set the column name to match the newly created LP-filtered and time-lag corrected data: **TMI_LPF_LAG_RM**.

For this dataset, we want to create marks for anomalies with an amplitude of at least **50 nT**, a minimum distance of **1 m** between marks, and a window size of at least **800 measurements**. To check measurements in your data, click the middle ruler to switch between **m / km / mi / ft / time / measurements**.

Since we do not want any other marks to remain on the map, enable the **Override existing marks** option. When finished, click **Apply**.

<img width="336" height="355" alt="image" src="https://github.com/user-attachments/assets/1a702790-8bf1-492b-b17a-ca70ab76bc08" />

12. After markers have been placed, we can check the map and verify them.

| **Mark not placed due to threshold** | **All criteria met - mark placed** |
| ------------- | ------------- |
| <img width="711" height="1242" alt="image" src="https://github.com/user-attachments/assets/2b2ff87d-37bd-4b0d-bed3-35908d0c18ac" />| <img width="688" height="1228" alt="image" src="https://github.com/user-attachments/assets/850b19b6-059f-4d48-8ea6-6a4e3208aa53" /> |

13. Now that we have our anomalies marked, we can also export them.

<img width="661" height="290" alt="image" src="https://github.com/user-attachments/assets/6ab60c54-a408-42c0-8cfd-2bacac75fe6d" />

For further use of marks please follow link [here](https://github.com/ugcs/GeoHammer/wiki/Export-marks-to-.KML-file).