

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

5. Click **"Select area"** button and select area of interest using the selection tool.

<div align="center">

![image](https://github.com/user-attachments/assets/183481e3-4ad5-4f52-ad4d-4838164f7ba3)

</div>

6. Click on the "**Apply crop**" to get individual profiles.

<div align="center">

![image](https://github.com/user-attachments/assets/1f18c168-adc8-49dd-a671-5228d8f5ae9b)

</div>


* You will see that your one continuous profile was split to multiple separate profiles.
* Let's remove one of the transversely laid out profiles to have the profiles facing only one direction.

7. Double left-click on the profile that needs to be removed to highlight it, press "**Fit current line to window**", click red **X** mark to delete the profile and click **Ok** to confirm.

![image](https://github.com/user-attachments/assets/8a9f72fe-2e74-40a6-a384-03950e8077de)

* Now we can start to do the data processing.

<br>
<br>
<br>
<br>
<br>



![](https://user-images.githubusercontent.com/21184180/86374758-98e86880-bc8d-11ea-8b63-d413a7df77a7.png)

7. Click Background removal (button on top) and adjust contrast

![](https://user-images.githubusercontent.com/21184180/86374952-ccc38e00-bc8d-11ea-9d8c-0233b6a25aab.png)

8. Using double clicks you can sync positions on the map and in profile

![](https://user-images.githubusercontent.com/21184180/86375257-1ad89180-bc8e-11ea-8d6f-f9cbca7266e5.png)

and insert marks where you want using the button ![](https://user-images.githubusercontent.com/21184180/86375344-38a5f680-bc8e-11ea-808d-0c1efb50739f.png)

9. Click **Save** to save new separate profiles to the same folder(s) as original file(s), or **Save To** to save them to a new folder.

When you save the files, flags will be saved as marks in sgy files, additional markup will be saved in separate files

Idea is to simplify pre-processing of large amounts of GPR data and allow survey results assessment by not geophysicists in the field. It will never be a replacement for full-blown geophysical packages like Radan, Prism2, etc.
