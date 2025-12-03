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

<img width="1595" height="650" alt="image" src="https://github.com/user-attachments/assets/ac2c5dee-7233-45c0-adc0-c71af3280cc3" />

<br>

<div align="center">

<br>

| **Survey area tools**  | **Profile editing, saving and marking tools** |
| :------------- | :------------- |
| 1. Settings | 11. Open files..   |
| 2. Select Area | 12. Save |
| 3. Apply Crop | 13. Save to.. |
| 4. Split the line | 14. Save all |
| 5. Undo | 15. Close all |
| 6. Measure distance | 16. Create mark |
| 7. Export As.. | 17. Delete selected element |
| 8. Enable/disable background map layer | 18. Delete all additional elements |
| 9. Toggle amplitude map layer | 19. Fit previous line to window |
| 10. Toggle GPS track layer | 20. Fit current line to window |
|  | 21. Fit next line to window |
|  | 22. Zoom in |
|  | 23. Zoom out |
|  | 24. Fit current chart to window |
|  | 25. Crop samples |


</div>

<br>

4. Click **"Select area"** button and select area of interest using the selection tool and then click on the "**Apply crop**" to get individual profiles.

<div align="center">

<img width="561" height="581" alt="image" src="https://github.com/user-attachments/assets/d2d8d656-c0b5-4310-b677-64e429873d7f" />

</div>

* You will see that your one continuous profile was split to multiple separate profiles.

<div align="center">

<img width="563" height="714" alt="image" src="https://github.com/user-attachments/assets/84e7ff7b-e871-43f2-989f-e02bc0af48f2" />

</div>

* Let's remove the small leftover trace from one of the profiles at the bottom:

5. Using arrows for 'Fit the previous line' or 'Fit the next line' <img width="121" height="38" alt="image" src="https://github.com/user-attachments/assets/f1911fa8-5676-478e-b95b-e6a16d045d8d" /> locate the transversely laid out profile. It will be highlighted yellow in the map on the left side.

<div align="center">

<img width="557" height="690" alt="image" src="https://github.com/user-attachments/assets/438ee807-8163-475b-b386-5e09449609b1" />

</div>

6. Press the red '**X**' in the profile left upper side to remove it.

<div align="center">

<img width="729" height="442" alt="image" src="https://github.com/user-attachments/assets/5a859870-2424-41af-831a-bef8af79335b" />

</div>

* We now have succesfully imported and edited our GPR profiles.

<div align="center">

<img width="564" height="663" alt="image" src="https://github.com/user-attachments/assets/82426ce5-7df2-45c8-a493-37e6234f33f5" />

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

<img width="1720" height="885" alt="image" src="https://github.com/user-attachments/assets/d6b028ae-6bf3-41d4-b7c0-5baa753b8fa9" />

8. After resizing our profiles, we can  mark locations of burried objects or other structures. Double-click on the point of interest to create a waypoint and click on **"Create mark"** ![image](https://github.com/user-attachments/assets/54f487ce-ae75-4424-b059-16a9c11fccac).

<div align="center">

<img width="1404" height="764" alt="image" src="https://github.com/user-attachments/assets/01120ed2-91fa-4085-b54a-85da895c5ccb" />

</div>

8. After we have marked our locations, we can click on **"Export"**, select 'KML marks' to export and save them. After that has been done we can upload them to any platform that supports _.kml_ files, for example, Google Earth: <br>

_**Note, that this option is only available for licensed software!**_

<div align="center">

![image](https://github.com/user-attachments/assets/320a577d-aedd-4eb1-a7fc-685aff4faaf4)

</div>

9. For finalising the project, click **"Save"** to save new separate profiles to the same folder(s) as original file(s), or **"Save To"** to save them to a new folder. When you save the files, flags will be saved as marks in _.sgy_ files, additional markup will be saved in separate files.

<br>


***
