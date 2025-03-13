Idea is to simplify processing of large amounts of GPR or CSV data and allow survey results assessment by not geophysicists in the field. It will never be a replacement for full-blown geophysical packages like Oasis Montaj, Prism2, Geolitix etc.

<br>

If creating a GPR amplitude maps is required [click here](https://github.com/ugcs/UgCS-GeoHammer/wiki/GPR-amplitude-maps).

<br>

That being said, let's start!

***


0. Download the latest build - [**UgCS GeoHammer**](https://github.com/ugcs/UgCS-GeoHammer/releases) (select .zip file).

1. Extract files to any folder.

2. Ensure that you have Java 8 installed on your computer - or download and install java from [**this**](https://www.oracle.com/java/technologies/javase-jre8-downloads.html) page.

3. Start app using **geohammer.exe** or **start.cmd** (on Windows) or **start.sh** (on Mac or Linux).

4. Click on "**Open files**" or drag and drop **.sgy** or **.csv** files (even folders) to the application window.

* Sample files are available [**here**](https://files.ugcs.com/s/5GgBDRg8TH6kd7a) (GPR and Magnetometer), [**here**](https://files.ugcs.com/s/pjwttKyrP3E2Xed) (GPR) or [**here**](https://app.dronegis.sphengineering.com/api/v1/shared_urls/656c9c959a6dff6e20f7de42) (Magnetometer).

<br>

You will see the track on the map, profile in the center and processing menu on the right side.

![1](https://github.com/user-attachments/assets/b53aab3d-a367-4ebe-850e-1fab836a8044)
<br>

<div align="center">

| **Survey area tools**  | **Profile editing, saving and marking tools** |
| :------------- | :------------- |
| 1. Select Area | 9. Open files |
| 2. Apply Crop | 10. Save |
| 3. Undo Crop | 11. Save to.. |
| 4. Export map to GeoTIFF image _(only with licensed software)_ | 12. Create mark |
| 5. Export marks to KML _(only with licensed software)_ |  13. Delete selected element |
| 6. Enable/disable background map layer | 14. Delete all additional elements |
| 7. Toggle amplitude map layer | 15. Fit previous line to window |
| 8. Toggle GPS track layer | 16. Fit current line to window |
| | 17. Fit next line to window |
| | 18. Zoom in |
| | 19. Zoom out |
| | 20. Fit current chart to window |

</div>

<br>

5. Click **"Select area"** button and select area of interest using the selection tool and then click on the "**Apply crop**" to get individual profiles.

<div align="center">

![5](https://github.com/user-attachments/assets/d768b00a-c7a6-4f68-8aec-8b0f325d216b)

</div>



<div align="center">

![image](https://github.com/user-attachments/assets/1f18c168-adc8-49dd-a671-5228d8f5ae9b)

</div>


* You will see that your one continuous profile was split to multiple separate profiles.
* Let's remove one of the transversely laid out flight lines to have the profiles facing only one direction.

6. Double left-click on the profile that needs to be removed to highlight it, press "**Fit current line to window**", click red **X** mark to delete the profile and click **Ok** to confirm.

<div align="center">

![7](https://github.com/user-attachments/assets/59f6480b-3475-44a9-a12c-d6b418a62219)

</div>

* We have succesfully imported and edited our GPR profiles

<div align="center">

![image](https://github.com/user-attachments/assets/588d7819-09cf-4872-b9ab-18ed1d15dec3)

</div>

<div align="center">

<br>
<br>

**Now we can start to do the data processing.**

</div>

<br>
<br>

7. Click **"Remove background"** (button on top-right) and adjust contrast slider till you get good reflections in the profile.

<div align="center">

![image](https://github.com/user-attachments/assets/bf1693b9-644e-44d1-8b8e-c06f56b360e4)

</div>

* You should see something like this. (Note, that radarogramms will differ in looks due to geology, flight altitude, settings in GPR etc.)

<div align="center">

![image](https://github.com/user-attachments/assets/d40e9f9e-9b43-4643-be79-b365c833ccf3)

</div>

8. We can also mark location of identified pipes or other structures. Double-click on the point of interest to create a waypoint and click on **"Create mark"** ![image](https://github.com/user-attachments/assets/54f487ce-ae75-4424-b059-16a9c11fccac).

<div align="center">

![image](https://github.com/user-attachments/assets/a01641e2-04e7-4dbc-8827-8fa6171b4fdb)

</div>

9. After we have marked our locations, we can use **"Export marks to KML"** and we can then upload them to any platform that supports _.kml_ files, for example, Google Earth: <br>

_**Note, that this option is only available for licensed software!**_

<div align="center">

![image](https://github.com/user-attachments/assets/320a577d-aedd-4eb1-a7fc-685aff4faaf4)

</div>

10. For finalising the project, click **"Save"** to save new separate profiles to the same folder(s) as original file(s), or **"Save To"** to save them to a new folder. When you save the files, flags will be saved as marks in _.sgy_ files, additional markup will be saved in separate files.

<br>


***

