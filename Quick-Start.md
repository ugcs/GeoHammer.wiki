Idea is to simplify processing of large amounts of GPR or CSV data and allow survey results assessment by not geophysicists in the field. It will never be a replacement for full-blown geophysical packages like Oasis Montaj, Prism2, Geolitix etc.

<br>

If creating a GPR amplitude maps is required [click here](https://github.com/ugcs/UgCS-GeoHammer/wiki/GPR-amplitude-maps).

<br>

That being said, let's start!

***


0. Download the latest build - [**UgCS GeoHammer**](https://github.com/ugcs/UgCS-GeoHammer/releases) (select .zip file).

1. Extract files to any folder.

2. Start app using **geohammer.exe** (on Windows) or **start.sh** (on Mac or Linux).

3. Click on "**Open files**" or drag and drop '**.sgy**', '**.csv**' or '**.asc**' files (even folders) to the application window.

* Sample files are available [**here**](https://files.ugcs.com/s/5GgBDRg8TH6kd7a) (GPR and Magnetometer), [**here**](https://files.ugcs.com/s/pjwttKyrP3E2Xed) (GPR) or [**here**](https://app.dronegis.sphengineering.com/api/v1/shared_urls/656c9c959a6dff6e20f7de42) (Magnetometer).

<br>

You will see the track on the map, profile in the center and processing menu on the right side.

<img width="1595" height="700" alt="image" src="https://github.com/user-attachments/assets/c5a3da6a-d0b0-435c-93eb-321c2d52b4d5" />

<br>

<div align="center">

<br>

| **Survey area tools**  | **Profile editing, saving and marking tools** |
| :------------- | :------------- |
| 1. Select Area | 10. Open files..  |
| 2. Apply Crop | 11. Save |
| 3. Split the line | 12. Save to.. |
| 4. Undo | 13. Save all |
| 5. Measure distance | 14. Create mark |
| 6. Export As.. | 15. Delete selected element |
| 7. Enable/disable background map layer | 16. Delete all additional elements |
| 8. Toggle amplitude map layer | 17. Fit previous line to window |
| 9. Toggle GPS track layer | 18. Fit current line to window |
|  | 19. Fit next line to window |
|  | 20. Zoom in |
|  | 21. Zoom out |
|  | 22. Fit current chart to window |
|  | 23. Crop samples |


</div>

<br>

4. Click **"Select area"** button and select area of interest using the selection tool and then click on the "**Apply crop**" to get individual profiles.

<div align="center">

<img width="697" height="628" alt="image" src="https://github.com/user-attachments/assets/49552521-5674-4f9a-a9c9-b3ad3bdd9422" />


</div>


* You will see that your one continuous profile was split to multiple separate profiles.

<div align="center">

<img width="554" height="573" alt="image" src="https://github.com/user-attachments/assets/a8c0d314-a718-47c9-a18f-0fbbd649cb65" />

</div>

* Let's remove the transversely laid out flight line to have the profiles facing only one direction.

5. Using arrows for 'Fit the previous line' or 'Fit the next line' <img width="121" height="38" alt="image" src="https://github.com/user-attachments/assets/f1911fa8-5676-478e-b95b-e6a16d045d8d" /> locate the transversely laid out profile. It will be highlighted yellow in the map on the left side.

<div align="center">

<img width="519" height="579" alt="image" src="https://github.com/user-attachments/assets/b0eaac2a-cab6-483b-a768-c1381c2ef416" />

</div>

6. Press the red '**X**' in the profile left upper side to remove it.

<div align="center">

<img width="929" height="338" alt="image" src="https://github.com/user-attachments/assets/18a9a92b-21e3-410c-b2c8-6235e8ae78ee" />

</div>

* We now have succesfully imported and edited our GPR profiles.

<div align="center">

<img width="529" height="571" alt="image" src="https://github.com/user-attachments/assets/78758ee4-5b0d-4f77-b809-4b58d971a36b" />

</div>

<div align="center">

<br>
<br>

**Now we can start to do the data processing.**

</div>

<br>
<br>

6. Click **"Remove background"** (button on top-right) and adjust contrast slider till you get good reflections in the profile.

<div align="center">

<img width="355" height="270" alt="image" src="https://github.com/user-attachments/assets/1002cccd-b975-4f96-a668-86dd5aa5bfa4" />

</div>

* You should see something like this. (Note, that radargramms will differ in looks due to geology, flight altitude, settings in GPR etc.)

<div align="center">

![image](https://github.com/user-attachments/assets/d40e9f9e-9b43-4643-be79-b365c833ccf3)

</div>

7. Now because the penetration depth of our GPR didn`t exceed 125 ns, we can cut all the unnecessary data so that vertical scale increases and we can more easily see hyperbolas. By moving up and down the blue triangles, we can adjust the part, that will remain after cutting has been applied.

<img width="1723" height="886" alt="image" src="https://github.com/user-attachments/assets/45378f7f-fb2b-4da1-9e2f-0e542bb09183" />

8. After resizing our profiles, we can  mark locations of burried objects or other structures. Double-click on the point of interest to create a waypoint and click on **"Create mark"** ![image](https://github.com/user-attachments/assets/54f487ce-ae75-4424-b059-16a9c11fccac).

<div align="center">

<img width="1403" height="764" alt="image" src="https://github.com/user-attachments/assets/8dcae124-08f4-4252-8917-49cce120be3d" />

</div>

8. After we have marked our locations, we can click on **"Export"**, select 'KML marks' to export and save them. After that has been done we can upload them to any platform that supports _.kml_ files, for example, Google Earth: <br>

_**Note, that this option is only available for licensed software!**_

<div align="center">

![image](https://github.com/user-attachments/assets/320a577d-aedd-4eb1-a7fc-685aff4faaf4)

</div>

9. For finalising the project, click **"Save"** to save new separate profiles to the same folder(s) as original file(s), or **"Save To"** to save them to a new folder. When you save the files, flags will be saved as marks in _.sgy_ files, additional markup will be saved in separate files.

<br>


***
