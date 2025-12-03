
<img width="1000" height="290" alt="image" src="https://github.com/user-attachments/assets/29e386f5-01ad-499b-af64-2568989c3766" />


Marking anomalies manually can be time-consuming, especially in the field when fast processing is required. With GeoHammer, you can automatically detect and mark anomalies in your magnetic datasets quickly and accurately. Marks can also be exported as _.kml_ files for use in GIS applications or to be viewed in Google Maps, Google Earth or directly in UGcS.

_Note:_ To use the available scripts in GeoHammer, you must first install [Python](https://www.python.org/downloads/) along with the libraries "**Numpy, Pandas, and Scipy**".
<br>
You can purchase GeoHammer Pro [here](https://shop.sphengineering.com/products/geohammer-pro).

Data used in this tutorial:
[MagNIMBUS magnetometer data.](https://app.dronegis.sphengineering.com/project/656b852d9a6dff6e20f7bd0d/dataSet/656b85499a6dff6e20f7bd0e/map)

Downlaod **2023-07-06 MagNIMBUS single-sensor.zip** and select **2023-07-06-12-38-33-quspin.csv**.

_Always make a backup file, before doing any data processing!_
***

First, we need to do the standard procedure of processing our data.

1. Use the “Open files” toolbar button or drag & drop the required file for processing.

<img width="831" height="366" alt="image" src="https://github.com/user-attachments/assets/dcd4aa2a-e506-4db2-aadb-0f03e689d94c" />

2. Use the “Select Area” button to choose desired survey area and click “Apply Crop”.

<img width="536" height="273" alt="image" src="https://github.com/user-attachments/assets/9f0f1b39-6e30-4524-bfba-15886e7647cb" />

3. Choose 'TMI' for further data processing

<img width="159" height="279" alt="image" src="https://github.com/user-attachments/assets/07823fc4-afc5-4614-b58c-d87f8e59dc69" />

4. Apply 'Low-pass filter' of 100 fiducials.

<img width="332" height="104" alt="image" src="https://github.com/user-attachments/assets/0ab49dc5-0c3b-4d87-a642-cb03f1c55330" />

5. Apply 'GNSS time-lag' correction of -125 fiducials

<img width="332" height="112" alt="image" src="https://github.com/user-attachments/assets/604f1837-5dd4-4159-b98b-a794b70a0189" />

6. Now we need to apply 'Running median filter'. Given that our survey area is roughly 70 m long, data sampling rate was 50 Hz, and the velocity of drone was 2 m/s, we can use rolling median of 1800 fiducials.

<img width="223" height="102" alt="image" src="https://github.com/user-attachments/assets/e7023309-8e9b-4d08-aa3e-32c5d2a3e293" />

7. Next we need to choose 'TMI_LPF_LAG_RM' in our data processing tab.

<img width="159" height="280" alt="image" src="https://github.com/user-attachments/assets/2e477122-75b5-46e8-8fb2-4bf049de63d8" />

8. Before we can use our script for automatic target picking, we need to save our file.

<img width="164" height="71" alt="image" src="https://github.com/user-attachments/assets/7d17b5ec-fb1f-45b0-86f5-9cb08fbbf4c7" />

9. On the lower part of processing tab, choose 'Scripts' and select **'uxo_anomaly_marker.py'**

<img width="232" height="226" alt="image" src="https://github.com/user-attachments/assets/106586c6-0665-4ad0-8752-725a2ea9cf87" />

10. While observing the main data window, we can make notes of what parameters we should apply in anomaly marking script. By checking the min/max values of our magnetic data, we can estimate what threshold we should use for our data.

<img width="1155" height="694" alt="image" src="https://github.com/user-attachments/assets/172d0dd8-9976-4692-86c4-c2e80848cfca" />

11. In script parameters window, we need to choose what values will we use for our data. First step is to set the column name accordingly to our newly acquired LP-filtered, Time-lag corrected data - "TMI_LPF_LAG_RM". In our dataset, we want to get marks of anomalies, that are at least 50 nT, with minimum distance of 1 meter between them and window size of at least 800 measurements (to check measurements of your data, click on middle ruler, to switch between m/km/mi/ft/time/measurements). As we don`t want any other marks on our map, we can check 'Override existing marks' field. When done, click on 'Apply'.

<img width="281" height="309" alt="image" src="https://github.com/user-attachments/assets/453570d7-2c9a-4d70-96a5-c07c8b626bfa" />

12. After markers have been placed, we can check the map and verify them.

| **Mark not placed due to threshold** | **All criteria met - mark placed** |
| ------------- | ------------- |
| <img width="711" height="1242" alt="image" src="https://github.com/user-attachments/assets/2b2ff87d-37bd-4b0d-bed3-35908d0c18ac" />| <img width="688" height="1228" alt="image" src="https://github.com/user-attachments/assets/850b19b6-059f-4d48-8ea6-6a4e3208aa53" /> |

13. Now that we have our anomalies marked, we can also export them.

<img width="594" height="279" alt="image" src="https://github.com/user-attachments/assets/c4e19932-ba5f-48e4-a3f6-05cda0c4fd1b" />

For further use of marks please follow link [here](https://github.com/ugcs/GeoHammer/wiki/Export-marks-to-.KML-file).