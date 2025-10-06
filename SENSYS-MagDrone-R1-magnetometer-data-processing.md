<img width="1605" height="280" alt="image" src="https://github.com/user-attachments/assets/4165f633-e19c-4b51-9ead-a405f0fa1745"/>

Processing magnetic survey data might seem overwhelming at first, but with tools like GeoHammer, it becomes a much simpler task, even for beginners. In this article, we’ll walk you through the step-by-step process of handling airborne magnetic data, starting from importing your data to processing it and generating detailed maps.<br>
<br>
Whether you’re new to geophysical surveys or looking for a more efficient way to manage your data, GeoHammer provides an intuitive platform to streamline the entire process. By following this guide, you’ll learn how to quickly transform raw magnetic data into meaningful results with ease.
<br>
<br>
Data used in this tutorial can be downloaded [here](https://app.dronegis.sphengineering.com/api/v1/shared_urls/656c9c959a6dff6e20f7de42).<br>
Data was gathered using a [MagDrone R1](https://shop.sphengineering.com/products/sensys-magdrone-r1) magnetometer over the [SENSYS - Magnetometers & Survey Solutions](https://sensysmagnetometer.com/) test range.
<br>
<br>
***

1. Use the **“Open files”** toolbar button or drag and drop the required file for processing.

<img width="683" height="256" alt="image" src="https://github.com/user-attachments/assets/cbd301a0-5495-4179-b8be-c62e56f9680a" />

2. Use the **“Select Area”** button to choose desired survey area and click **“Apply Crop”**.

<img width="855" height="304" alt="image" src="https://github.com/user-attachments/assets/93972d42-7ed3-42f7-8227-a08bf359af7b" />

3. Choose **“TMI”** in data processing zone for further data processing.

<img width="283" height="330" alt="image" src="https://github.com/user-attachments/assets/19f681c7-15bc-40fa-93d4-32ad61acccec" />

4. Before applying the filters, we can grid the raw data to check if the data was recording correctly and we aren't missing any lines.
* First, we need to enter _cell size_ for our grid. Choosing a number too little will take a lot of time as it needs to generate very small cells, therefore, depending on the survey size and type it's advisable to start with _cell size_ 1/4th of the spacing between lines and gradually decreasing it. Lower cell size gives higher resolution but take more computing power. For our data set we chose the _cell size_ 0.05.
* Second, we need to enter _blanking distance_. _Blanking distance_ should be sufficient enough to cover areas between flight paths to make up for no-data zones. As our flights had 0.5 meter spacing between lines, we can enter 1 for complete blanking for our grid and click **"Apply"**. We can also apply hill-shading and smoothing for better visual inspection.

<img width="277" height="305" alt="image" src="https://github.com/user-attachments/assets/64047167-cf8b-4548-9d31-74b91aa03cc6" />

5. First step for processing is to apply **Low-pass filter**. For our dataset we will apply 50 fiducials of cut-off wavelength and click **“Apply"**.

<img width="341" height="107" alt="image" src="https://github.com/user-attachments/assets/38c34983-570a-42de-bf3c-521b2491c49a" />

* When **Low-pass filter** is applied, you can look at the filtered data for each profile with use of the tools from toolbar:

<img width="1356" height="485" alt="image" src="https://github.com/user-attachments/assets/107fa0c9-f63c-42cc-b2d0-405faeaff81d" />

* Dashed lines means the raw, unedited data and straight line represents the **Low-pass filtered** data.

6. Next step is to perform **GNSS time-lag correction**. In our case, the time-lag isn't as pronounced after checking the gridded data, therefore no lag correction was applied here.

![image](https://github.com/user-attachments/assets/a7abcf68-6653-466b-8431-72e31cd8f4f1)

7. If no **lag-correction** was required, next step is to apply **Running median filter**. Using this filter will give us the amplitude of local magnetic anomalies relative to median value. We'll enter a window size of 1250 as we`re interested in smaller anomalies found in the survey area.
* _Note, that applying smaller window will also make noise more prominent._

![image](https://github.com/user-attachments/assets/61fbb122-1bde-4d49-9776-a4fc675ce83e)

8. Now that we have created residual anomaly data, we need to grid it. Choose the TMI_anomaly field in the slider menu and apply **Gridding** with previous conditions. Now that we only have residual anomalies, we can change the Range slider option in **Gridding settings**, to choose high, low or all available values.

<img width="499" height="286" alt="image" src="https://github.com/user-attachments/assets/e2226c6a-da22-45c7-a177-7220f312567f" />

9. If everything is done correctly, you should get the final Residual Anomaly map. For better visual presentation, you can disable flight path by selecting **GPS track layer** ![image](https://github.com/user-attachments/assets/c39bc90e-826c-44c1-b22c-9199bf5077a7) and enabling both hill-shading and Smoothing in gridding area.

<img width="971" height="190" alt="image" src="https://github.com/user-attachments/assets/be30188a-5219-4042-95c1-a0ed9869ec41" />

10. Next step is to pick anomalies that are protentional targets considerable for further investigation. First find an anomaly that has strong enough signal to be worth checking out, double left-click on the center of an anomaly to set point and choose **"Create mark"** ![image](https://github.com/user-attachments/assets/b0efed22-5b12-4bb0-bcf9-fafc30626778) in the toolbar. Do this to all identifiable anomalies.
After all the anomalies have been picked, it should look like this:

<img width="1178" height="219" alt="image" src="https://github.com/user-attachments/assets/4c44206b-cd09-4b92-8d62-d600f2b1933d" />

* Another way to pick anomalies is by using the center graph and individually looking through each line, where same principle can be applied:

![image](https://github.com/user-attachments/assets/980cbd75-58e2-4b03-af37-6ba9ffc42cf0)

For more thorough manual mark setting tutorial click [here](https://github.com/ugcs/GeoHammer/wiki/Setting-marks-in-the-data) or if you want to use automated marking script, click [here](https://github.com/ugcs/GeoHammer/wiki/Automated-Magnetic-Anomaly-Marking).

11. After you have picked all the necessary anomalies, you can export them as an _.kml_ file if you need to upload them to any GIS software or look at them through Google Maps or Earth, or you can export the map as a georeferenced _.geotiff_ image.

_**Note, that this option is only available for licensed software!**_

<img width="429" height="170" alt="image" src="https://github.com/user-attachments/assets/1e1c76f1-e7a6-485a-8186-63e59214b231" />

12. As a last step, you can do **“Quality control”** to check whether the data acquisition has been done without any high margin errors for flight path. By knowing the distance between lines of each flight and the flight altitude _(AGL)_ we can look for discrepancies between flight lines and their error amplitude as tolerance.

<img width="745" height="236" alt="image" src="https://github.com/user-attachments/assets/238625c7-f5eb-422d-898d-5f12c975e6e6" />

* After applying quality control, we can clearly see that the flight path has some error margin. Yellow line represents error for distance between lines while the red line indicates a displacement in altitude.

<img width="880" height="165" alt="image" src="https://github.com/user-attachments/assets/f3b03fa9-ae71-416e-9b2a-3ab8e3ba3243" />