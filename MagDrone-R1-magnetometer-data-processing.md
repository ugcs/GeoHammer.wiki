
![image](https://github.com/user-attachments/assets/05a60473-933d-4321-8633-232e74d58ac3)

Processing magnetic survey data might seem overwhelming at first, but with tools like UgCS GeoHammer, it becomes a much simpler task, even for beginners. In this article, we’ll walk you through the step-by-step process of handling airborne magnetic data, starting from importing your data to processing it and generating detailed maps.<br>
<br>
Whether you’re new to geophysical surveys or looking for a more efficient way to manage your data, UgCS GeoHammer provides an intuitive platform to streamline the entire process. By following this guide, you’ll learn how to quickly transform raw magnetic data into meaningful results with ease.
<br>
<br>
Data used in this tutorial can be downloaded [here](https://app.dronegis.sphengineering.com/api/v1/shared_urls/656c9c959a6dff6e20f7de42).<br>
Data was gathered using a [MagDrone R1](https://shop.sphengineering.com/products/sensys-magdrone-r1) magnetometer over the [SENSYS - Magnetometers & Survey Solutions](https://www.linkedin.com/company/sensysmagnetometer/) test range.
<br>
<br>
***

1. Use the **“Open files”** toolbar button or drag and drop the required file for processing.

![1](https://github.com/user-attachments/assets/ced82975-1a47-457e-adb4-e630130060fd)


2. Use the **“Select Area”** button to choose desired survey area and click **“Apply Crop”**.

![image](https://github.com/user-attachments/assets/a23e38bd-58de-47bb-a275-2f7c9a866fcc)

3. Choose **“TMI”** in data processing zone for further data processing.

![image](https://github.com/user-attachments/assets/80386f03-c575-46dd-a31a-d38b22a89c42)

4. Before applying the filters, we can grid the raw data to check if the data was recording correctly and we aren't missing any lines.
* First, we need to enter _cell size_ for our grid. Choosing a number too little will take a lot of time as it needs to generate very small cells, therefore, depending on the survey size and type it's advisable to start with _cell size_ 1/4th of the spacing between lines and gradually decreasing it. Lower cell size gives higher resolution but take more computing power. For our data set we chose the _cell size_ 0.05.
* Second, we need to enter _blanking distance_. _Blanking distance_ should be sufficient enough to cover areas between flight paths to make up for no-data zones. As our flights had 0.5 meter spacing between lines, we can enter 0.5 for complete blanking for our grid and click **"Apply"**.

![image](https://github.com/user-attachments/assets/2469e436-c41e-4338-9627-105e89af2612)

5. First step for processing is to apply **Low-pass filter**. For our dataset we will apply 50 fiducials of cut-off wavelength and click **“Apply"**.

![image](https://github.com/user-attachments/assets/bee9d8b6-26be-453f-83a2-259fd29a03cb)

* When **Low-pass filter** is applied, you can look at the filtered data for each profile with use of the tools from toolbar:

![image](https://github.com/user-attachments/assets/0b1d3ac2-a996-4b04-9c38-fbe06812df81)

* Dashed lines means the raw, unedited data and straight line represents the **Low-pass filtered** data.

![image](https://github.com/user-attachments/assets/fecd0cf8-7d73-46de-98f4-16cd77bc9591)

6. Next step is to perform **GNSS time-lag correction**. In our case, the time-lag isn't as pronounced after checking the gridded data, therefore no lag correction was applied here.

![image](https://github.com/user-attachments/assets/a7abcf68-6653-466b-8431-72e31cd8f4f1)

7. If no **lag-correction** was required, next step is to apply **Running median filter**. Using this filter will give us the amplitude of local magnetic anomalies relative to median value. We'll enter a window size of 1250 as we`re interested in smaller anomalies found in the survey area.
* _Note, that applying smaller window will also make noise more prominent._

![image](https://github.com/user-attachments/assets/61fbb122-1bde-4d49-9776-a4fc675ce83e)

8. Now that we have created residual anomaly data, we need to grid it. Choose the TMI_anomaly field in the slider menu and apply **Gridding** with previous conditions. Now that we only have residual anomalies, we can change the Range slider option in **Gridding settings**, to choose high, low or all available values.
![image](https://github.com/user-attachments/assets/725fc9ae-c1d6-4bbc-8c9f-03c084ffd618)

9. If everything is done correctly, you should get the final Residual Anomaly map. For better visual presentation, you can disable flight path by selecting **GPS track layer** ![image](https://github.com/user-attachments/assets/c39bc90e-826c-44c1-b22c-9199bf5077a7).

![image](https://github.com/user-attachments/assets/ffd8f144-e492-4a94-89fd-f8de6705de8e)

* By using the slider option for **Gridding**, we can get even better Residual Anomaly map.

![image](https://github.com/user-attachments/assets/c7329a20-2b1c-4191-9861-7b9aaddb77ef)

10. Next step is to pick anomalies that are potentional targets considerable for further investigation. First find an anomaly that has strong enough signal to be worth checking out, double left-click on the center of an anomaly to set point and choose **"Create mark"** ![image](https://github.com/user-attachments/assets/b0efed22-5b12-4bb0-bcf9-fafc30626778) in the toolbar. Do this to all identifiable anomalies.
After all the anomalies have been picked, it should look like this:

![image](https://github.com/user-attachments/assets/8b4bb99b-e474-4f5e-9143-e71476cac6a8)

* Another way to pick anomalies is by using the center graph and individually looking through each line, where same principle can be applied:

![image](https://github.com/user-attachments/assets/980cbd75-58e2-4b03-af37-6ba9ffc42cf0)

11. After you have picked all the neccessary anomalies, you can export them as an _.kml_ file if you need to upload them to any GIS software or look at them through Google Maps or Earth, or you can export the map as a georefferenced _.geotiff_ image.

_**Note, that this option is only available for licensed software!**_

![image](https://github.com/user-attachments/assets/0fd26b06-eb75-4024-a343-fcfd28f775e9)

12. As a last step, you can do **“Quality control”** to check whether the data acquistion has been done without any high margin errors for flight path. By knowing the distance between lines of each flight and the flight altitude _(AGL)_ we can look for discrepancies between flight lines and their error amplitude as tolerance.

![image](https://github.com/user-attachments/assets/695de2ca-840d-4efc-bed6-52d9540b9328)

* Just by checking out a smaller portion of survey area, we can clearly see that the flight path has almost at all times been within error margin. Red line shows the area where tolerance was not met.

![image](https://github.com/user-attachments/assets/71e3b120-8541-4cc2-ac0e-e9c5c6697265)
