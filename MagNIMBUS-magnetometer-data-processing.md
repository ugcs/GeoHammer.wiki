| <img src="https://github.com/user-attachments/assets/ed440f0a-d06c-4637-b00a-18a77aba176a" height="500" width="500" > | <img width="590" height="517" alt="image" src="https://github.com/user-attachments/assets/03e5a712-2898-4b3b-a51e-058fab1718af" /> |
| ----- | ----- |

<br>
Processing magnetic survey data might seem overwhelming at first, but with tools like UgCS GeoHammer, it becomes a much simpler task, even for beginners. In this article, we’ll walk you through the step-by-step process of handling airborne magnetic data, starting from importing your data to processing it and generating detailed maps. Whether you’re new to geophysical surveys or looking for a more efficient way to manage your data, UgCS GeoHammer provides an intuitive platform to streamline the entire process. By following this guide, you’ll learn how to quickly transform raw magnetic data into meaningful results with ease. 
<br>

Data used in this tutorial can be downloaded [here](https://app.dronegis.sphengineering.com/project/6613ceea57b2fd651d231068/dataSet/6613ceea57b2fd651d231069/map?shared_url=6639999857b2fd651d310eba). Data was gathered using a [MagNIMBUS atomic total-field magnetometer](https://shop.sphengineering.com/products/magnimbus-magnetometer) over the SPH Engineering's test range with buried pipes and barrels. Comprehensive analysis of this survey "Ground versus UAV-based single-sensor magnetometer comparison" can be read [here](https://www.sphengineering.com/news/ground-versus-uav-based-single-sensor-magnetometer-comparison).
<br>

***

1. Use the **“Open files”** toolbar button or drag and drop the required file for processing.

![image](https://github.com/user-attachments/assets/d7885cd5-30bb-43f0-ba18-fd8e3166fd15)

2. Use the **“Select Area”** button to choose desired survey area and click **“Apply Crop”**.

<img width="729" height="716" alt="image" src="https://github.com/user-attachments/assets/51e3fa24-9f31-48f0-9c7f-f8d1432ded12" />

3. If the software hasn`t chosen automatically, then click and choose **“TMI”** in data processing zone for further data processing.

<img width="344" height="576" alt="image" src="https://github.com/user-attachments/assets/94c863b6-e0e5-4912-8958-cf46a09d992d" />

4. Before applying the filters, we can grid the raw data to check if the data was recording correctly and we aren't missing any lines.
* First, we need to enter _cell size_ for our grid. Choosing a number too little will take a lot of time as it needs to generate very small cells, therefore, depending on the survey size and type it's advisable to start with _cell size_ 1/4th of the spacing between lines and gradually decreasing it. Lower cell size gives higher resolution but take more computing power. For our data set we chose the _cell size_ 0.1.
* Second, we need to enter _blanking distance_. _Blanking distance_ should be sufficient enough to cover areas between flight paths to make up for no-data zones. As our flights had 1.0 meter spacing between lines, we can enter 1 for complete blanking for our grid and click **"Apply"**.

<img width="2300" height="400" alt="image" src="https://github.com/user-attachments/assets/bccc5dc8-a6f4-4eec-935f-f84659547d44" />
<br>
<br>
By gridding it now, we can make assumptions, of what filter values we should apply to our dataset, such as Low-pass filter or lag-correction.

5. First step for processing is to apply **Low-pass filter**. For our dataset we will apply 50 fiducials of cut-off wavelength and click **“Apply"**.

![image](https://github.com/user-attachments/assets/cc19d8b3-4f43-4b9c-9aa9-fb32a7b8c6c5)

* When **Low-pass filter** is applied, you can look at the filtered data for each profile with use of the tools from toolbar:

<img width="1257" height="1262" alt="image" src="https://github.com/user-attachments/assets/d5ee5104-7fbe-4675-ae6a-fc694d88645f" />

* Jagged, thinner line is the raw, unedited data and bold line represents the **Low-pass filtered** data. _Note, that the picture has big vertical scale exaggeration._
<br>
<br>

6. Next step is to perform **GNSS time-lag correction**. After applying different values, conclusion was made, that value of -14 fiducials worked the best.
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

8. Now that we have created residual anomaly data, we need to grid it. The software automatically chooses the new data column with updates values (LPF+LAG+RM). We just need to click apply on **Gridding** with previous conditions. Now that we only have residual anomalies, we can change the Range slider option in **Gridding settings**, to choose high, low or all available values.

<img width="349" height="801" alt="image" src="https://github.com/user-attachments/assets/833e42ac-d145-40fa-b060-b500e3dd0a1c" />

9. If everything is done correctly, you should get the final Residual Anomaly map. For better visual presentation, you can disable flight path by selecting **GPS track layer** ![image](https://github.com/user-attachments/assets/c39bc90e-826c-44c1-b22c-9199bf5077a7). 

<img width="761" height="746" alt="image" src="https://github.com/user-attachments/assets/8a85ed85-ad07-44f2-8f0b-b7b82f2c484d" />

10. Next step is to pick anomalies that are potential targets considerable for further investigation. First find an anomaly that has strong enough signal to be worth checking out, double left-click on the center of an anomaly to set point and choose **"Create mark"** ![image](https://github.com/user-attachments/assets/b0efed22-5b12-4bb0-bcf9-fafc30626778) in the toolbar. Do this to all identifiable anomalies. By enabling 'Analytic signal' in gridding menu, setting marks become much easier.
After all the anomalies have been picked, it should look like this:

<img width="751" height="772" alt="image" src="https://github.com/user-attachments/assets/2158c584-1817-43f4-b185-a501744edf08" />

* Another way to pick anomalies is by using the center graph and individually looking through each line, where same principle can be applied:

<img width="863" height="926" alt="image" src="https://github.com/user-attachments/assets/fe275941-9013-4878-9a64-f298e6f57869" />

11. After you have picked all the neccessary anomalies, you can export them as an _.kml_ file if you need to upload them to any GIS software or look at them through Google Maps or Earth, or you can export the map as a georefferenced _.geotiff_ image.

_**Note, that this option is only available for licensed software!**_

<img width="753" height="251" alt="image" src="https://github.com/user-attachments/assets/7fd0a910-7a9b-409e-bad5-85847f2a9fa0" />

12. As a last step, you can do **“Quality control”** to check whether the data acquistion has been done without any high margin errors for flight path. By knowing the distance between lines of each flight and the flight altitude _(AGL)_ we can look for discrepancies between flight lines and their error amplitude as tolerance.

![image](https://github.com/user-attachments/assets/0ffaab7a-9ce0-4fc8-8e66-3f6b29ba0699)

* Just by checking out a smaller portion of survey area, we can clearly see that the flight path has almost at all times been within error margin. Red line shows the area where tolerance was not met.

<img width="647" height="385" alt="image" src="https://github.com/user-attachments/assets/99cce28d-1a58-4157-b314-51e319769b11" />