Idea is to simplify processing of large amounts of GPR or CSV data and allow survey results assessment by not geophysicists in the field. It will never be a replacement for full-blown geophysical packages like Oasis Montaj, Prism2, Geolitix etc.

<br>

If creating a GPR amplitude maps is required [click here](https://github.com/ugcs/UgCS-GeoHammer/wiki/GPR-amplitude-maps).

<br>

That being said, let's start!

***


0. Download the latest build - [**GeoHammer**](https://github.com/ugcs/GeoHammer/releases/latest) (select appropriate installer in Assets section).

1. Extract files to any folder.

2. Start app using **geohammer.exe** (on Windows) or **start.sh** (on Mac or Linux).

3. Click on "**Open files**" or drag and drop '**.sgy**', '**.csv**' or '**.asc**' files (even folders) to the application window.

* Sample files are available [**here**](https://files.ugcs.com/s/5GgBDRg8TH6kd7a) (GPR and Magnetometer), [**here**](https://files.ugcs.com/s/pjwttKyrP3E2Xed) (GPR) or [**here**](https://app.dronegis.sphengineering.com/api/v1/shared_urls/656c9c959a6dff6e20f7de42) (Magnetometer).

<br>

You will see the track on the map, profile in the center and processing menu on the right side.

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/c74907f9-53c8-4e63-9633-ef032bec822c" />

<br>

<div align="center">

<br>

| **Survey area navigation and selection tools**  | **Profile processing, saving, and marking tools** | **Profile display, settings and status tools** |
| :------------- | :------------- | :------------- |
| 1. Settings | 11. Open files..   | 28. Close opened file |
| 2. Select Area | 12. Save | 29. Remove selected line |
| 3. Apply Crop | 13. Save to.. | 30. Y-axis unit |
| 4. Split the line | 14. Save all | 31. Cropping/gridding slider _(Only for GPR)_ |
| 5. Undo | 15. Close all | 32. X-axis unit |
| 6. Measure distance | 16. Create mark | 33. Map zoom controls |
| 7. Export As.. | 17. Delete selected element | 34. Software version status |
| 8. Enable/disable background map layer | 18. Delete all additional elements | 35. License information |
| 9. Toggle amplitude map layer | 19. Fit previous line to window | 36. Feedback button |
| 10. Toggle GPS track layer | 20. Fit current line to window |  |
|  | 21. Fit next line to window |  |
|  | 22. Zoom in |  |
|  | 23. Zoom out |  |
|  | 24. Fit current chart to window |  |
|  | 25. Crop samples |  |
|  | [26. Multichannel channel selector _(Only for GPR)_](https://github.com/ugcs/GeoHammer/wiki/GSSI-DZT-format) |  |
|  | [27. GeoTagging function](https://github.com/ugcs/GeoHammer/wiki/The-use-of-Geotagging-function) |  |


</div>

<br>

4. Click **"Select area"** button and select area of interest using the selection tool and then click on the "**Apply crop**" to get individual profiles.

<div align="center">

<img width="648" height="597" alt="image" src="https://github.com/user-attachments/assets/a90fb261-7592-4b80-91a9-e489f5658f1b" />

</div>

* You will see that your one continuous profile was split to multiple separate profiles.
* Let's remove the perpendicular crossing line, as it was not part of the GPR survey.

5. Using arrows for 'Fit the previous line' or 'Fit the next line' <img width="121" height="38" alt="image" src="https://github.com/user-attachments/assets/f1911fa8-5676-478e-b95b-e6a16d045d8d" /> locate the transversely laid out profile. It will be highlighted yellow in the map on the left side.
<div align="center">

<img width="473" height="503" alt="image" src="https://github.com/user-attachments/assets/6c06cfc6-0a05-47f7-9c2c-551af41fd409" />


</div>

6. Press the red '**X**' in the profile left upper side to remove it.

<div align="center">

<img width="507" height="438" alt="image" src="https://github.com/user-attachments/assets/c025c75e-f907-4445-8cc4-4aa49a660818" />

</div>

* We now have succesfully imported and edited our GPR profiles.

<div align="center">

<img width="489" height="525" alt="image" src="https://github.com/user-attachments/assets/bf9043f5-6336-480c-adbc-5b01ff58c986" />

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

<img width="964" height="370" alt="image" src="https://github.com/user-attachments/assets/c7fc9125-4678-46f3-89ed-e750152ba8eb" />

</div>

7. Now because the penetration depth of our GPR didn`t exceed 100 ns, we can cut all the unnecessary data so that vertical scale increases and we can more easily see hyperbolas. By moving up and down the blue triangles, we can adjust the part, that will remain after cutting has been applied.

<img width="1185" height="965" alt="image" src="https://github.com/user-attachments/assets/fbcfbcbd-0d6c-45cb-ae5c-e893d65829e6" />

8. After resizing our profiles, we can  mark locations of burried objects or other structures. Double-click on the point of interest to create a waypoint and click on **"Create mark"** ![image](https://github.com/user-attachments/assets/54f487ce-ae75-4424-b059-16a9c11fccac).

<div align="center">

<img width="803" height="759" alt="image" src="https://github.com/user-attachments/assets/08df6992-248f-467c-9d7f-d08dd687bd2e" />

</div>

8. After we have marked our locations, we can click on **"Export"**, select 'KML marks' to export and save them. After that has been done we can upload them to any platform that supports _.kml_ files, for example, Google Earth: <br>

_**Note, that this option is only available for licensed software!**_

<div align="center">

![image](https://github.com/user-attachments/assets/320a577d-aedd-4eb1-a7fc-685aff4faaf4)

</div>

9. For finalising the project, click **"Save"** to save new separate profiles to the same folder(s) as original file(s), or **"Save To"** to save them to a new folder. When you save the files, flags will be saved as marks in _.sgy_ files, additional markup will be saved in separate files.

<br>


***
