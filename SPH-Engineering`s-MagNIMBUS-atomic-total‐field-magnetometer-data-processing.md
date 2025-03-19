| <a href="url"><img src="https://github.com/user-attachments/assets/ed440f0a-d06c-4637-b00a-18a77aba176a" height="500" width="500" ></a> | <a href="url"><img src="https://github.com/user-attachments/assets/4b20799e-ac43-4a0e-bf00-ee99bafde9cf" height="500"  ></a>  |
| ------------- | ------------- |

<br>
Processing magnetic survey data might seem overwhelming at first, but with tools like UgCS GeoHammer, it becomes a much simpler task, even for beginners. In this article, we’ll walk you through the step-by-step process of handling airborne magnetic data, starting from importing your data to processing it and generating detailed maps.

Whether you’re new to geophysical surveys or looking for a more efficient way to manage your data, UgCS GeoHammer provides an intuitive platform to streamline the entire process. By following this guide, you’ll learn how to quickly transform raw magnetic data into meaningful results with ease. 

Data used in this tutorial can be downloaded [here](https://app.dronegis.sphengineering.com/project/6613ceea57b2fd651d231068/dataSet/6613ceea57b2fd651d231069/map?shared_url=6639999857b2fd651d310eba).
<br>
Data was gathered using a [MagNIMBUS atomic total-field magnetometer](https://shop.sphengineering.com/products/magnimbus-magnetometer) over the SPH Engineering's test range with buried pipes and barrels.
Comprehensive analysis of this survey "Ground versus UAV-based single-sensor magnetometer comparison" can be read [here](https://www.sphengineering.com/news/ground-versus-uav-based-single-sensor-magnetometer-comparison).
<br>
<br>

<div align="center">

| Flight parameters:  | Hardware: |
| ------------- | ------------- |
| Flight altitude 1.5 m from altimeter  | MagNIMBUS  |
| Flight altitude 0.5 m from the sensor  | DJI M350 RTK drone  |
| Flight velocity: 4 m/s | SkyHub onboard computer with TTF system and RTK GPS |

</div>


<br>

***

1. Use the **“Open files”** toolbar button or drag and drop the required file for processing.

![image](https://github.com/user-attachments/assets/d7885cd5-30bb-43f0-ba18-fd8e3166fd15)

2. Use the **“Select Area”** button to choose desired survey area and click **“Apply Crop”**.

![image](https://github.com/user-attachments/assets/9621236a-61a3-4bc8-ba19-d82cd60a5998)

3. Choose **“TMI”** in data processing zone for further data processing.

![image](https://github.com/user-attachments/assets/8a22114d-2582-46f3-933b-b367cb0a10b6)

4. Before applying the filters, we can grid the raw data to check if the data was recording correctly and we aren't missing any lines.
* First, we need to enter _cell size_ for our grid. Choosing a number too little will take a lot of time as it needs to generate very small cells, therefore, depending on the survey size and type it's advisable to start with _cell size_ 1/4th of the spacing between lines and gradually decreasing it. Lower cell size gives higher resolution but take more computing power. For our data set we chose the _cell size_ 0.05.
* Second, we need to enter _blanking distance_. _Blanking distance_ should be sufficient enough to cover areas between flight paths to make up for no-data zones. As our flights had 0.5 meter spacing between lines, we can enter 0.5 for complete blanking for our grid and click **"Apply"**.

![image](https://github.com/user-attachments/assets/b6217ff0-729b-4b0a-8331-93b28e6d5bea)
<br>
<br>
By gridding it now, we can make assumptions, of what filter values we should apply to our dataset, such as lag-correction.

5. First step for processing is to apply **Low-pass filter**. For our dataset we will apply 50 fiducials of cut-off wavelength and click **“Apply"**.

![image](https://github.com/user-attachments/assets/cc19d8b3-4f43-4b9c-9aa9-fb32a7b8c6c5)

* When **Low-pass filter** is applied, you can look at the filtered data for each profile with use of the tools from toolbar:

![image](https://github.com/user-attachments/assets/96a05336-e632-414c-977d-9a039d96f089)

* Dashed lines means the raw, unedited data and straight line represents the **Low-pass filtered** data. _Note, that the picture has big vertical scale exaggeration._
<br>
<br>

6. Next step is to perform **GNSS time-lag correction**. After applying different values, conclusion was made, that value of -14 worked the best.
<br>

![image](https://github.com/user-attachments/assets/b3f6b314-a0e1-47a1-a570-cb40a969406c)

<br>

After applying GNSS time-lag correction, we can compare our grid with and without LC filter to clearly see it.
<br>


| No time-lag correction  | Applied time-lag correction |
| ------------- | ------------- |
| ![i](https://github.com/user-attachments/assets/4082afb1-42b2-40b3-acfb-69cee0f0ead1)  | ![1](https://github.com/user-attachments/assets/5f1dc13e-22b0-492f-b165-fe5ca6b56403)|

<br>
<br>

7. After applying time-lag correction, next step is to apply **Running median filter**. Using this filter will give us the amplitude of local magnetic anomalies relative to median value. We'll enter a window size of 5500 (covering the length of the area).
* _Note, that applying smaller window will also make noise more prominent._

![image](https://github.com/user-attachments/assets/edb41f2f-d112-4c63-b6de-271afb07bbe7)

8. Now that we have created residual anomaly data, we need to grid it. Choose the TMI_anomaly field in the slider menu and apply **Gridding** with previous conditions. Now that we only have residual anomalies, we can change the Range slider option in **Gridding settings**, to choose high, low or all available values.

![image](https://github.com/user-attachments/assets/0b03bbd2-ee75-435a-9587-76fadde900ac)

9. If everything is done correctly, you should get the final Residual Anomaly map. For better visual presentation, you can disable flight path by selecting **GPS track layer** ![image](https://github.com/user-attachments/assets/c39bc90e-826c-44c1-b22c-9199bf5077a7). 

![image](https://github.com/user-attachments/assets/44e4e0e1-1c0d-4dd6-b0b3-9caeddd567aa)


10. Next step is to pick anomalies that are potentional targets considerable for further investigation. First find an anomaly that has strong enough signal to be worth checking out, double left-click on the center of an anomaly to set point and choose **"Create mark"** ![image](https://github.com/user-attachments/assets/b0efed22-5b12-4bb0-bcf9-fafc30626778) in the toolbar. Do this to all identifiable anomalies. By using the slider option for Gridding, we can get even better Residual Anomaly map for further data visualization.
After all the anomalies have been picked, it should look like this:

![image](https://github.com/user-attachments/assets/6e044bba-9bb4-485b-b219-35f432b8e66c)

* Another way to pick anomalies is by using the center graph and individually looking through each line, where same principle can be applied:

![image](https://github.com/user-attachments/assets/1684e935-0264-4537-9148-8b7a3a6225b8)

11. After you have picked all the neccessary anomalies, you can export them as an _.kml_ file if you need to upload them to any GIS software or look at them through Google Maps or Earth, or you can export the map as a georefferenced _.geotiff_ image.

_**Note, that this option is only available for licensed software!**_

![421281853-0fd26b06-eb75-4024-a343-fcfd28f775e9](https://github.com/user-attachments/assets/f49e16d4-7431-4b5b-bb91-5ef432691057)

12. As a last step, you can do **“Quality control”** to check whether the data acquistion has been done without any high margin errors for flight path. By knowing the distance between lines of each flight and the flight altitude _(AGL)_ we can look for discrepancies between flight lines and their error amplitude as tolerance.

![image](https://github.com/user-attachments/assets/0ffaab7a-9ce0-4fc8-8e66-3f6b29ba0699)

* Just by checking out a smaller portion of survey area, we can clearly see that the flight path has almost at all times been within error margin. Red line shows the area where tolerance was not met.

![image](https://github.com/user-attachments/assets/12555b9e-8e0c-4103-93a3-b44f6dbc0edc)