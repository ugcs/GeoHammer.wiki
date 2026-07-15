This page covers data pre-processing and in-field assessment for the Cerulean Surveyor 240-16 MBES.

Normally, an entire survey (a drone flight for SPH Engineering's [EchoNIMBUS-MBES](https://shop.sphengineering.com/products/echonimbus-mbes) or a USV boat run) is recorded as a single file that contains multiple survey lines — often including lines for the Patch Test, as well as data recorded while the vehicle was travelling to and from the survey grid. Although Cerulean Sonar provides the SonarView application free of charge, splitting a data file in SonarView is very inconvenient, and all recommended MBES data processing software packages (BeamworX, Hydromagic) require the lines as separate files, at least for the Patch Test.

GeoHammer allows quick line splitting as well as in-field data assessment without heavy software. All of these functions are available in the free GeoHammer version.

The steps are as follows:

0. Download the dataset used here via [this link](https://app.dronegis.sphengineering.com/api/v1/shared_urls/6a1d6a155dc1e175815b5a13) under the "Attachments" section. You need only the "2026-05-15-08-11-27-sonar-0.svlog" file.

1. Open this file in GeoHammer. Use the "Toggle GPS track layer" icon if you don't see the survey track after importing the file. The data series displayed in the plot can be selected from a drop-down list using checkmarks. 

<img width="800" alt="image" src="https://github.com/user-attachments/assets/70458c7f-d946-4c90-a126-4f03aebca257" />

2. Double-click on the track and use the "Split the line" icon to split the lines.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/f2212be1-b484-4468-bf03-a1ca7062667b" />

3. Delete the unnecessary lines.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/4754e35c-741b-4ea9-9845-94d17ae60673" />

4. Use the selection tool to select only the useful parts of the survey lines.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/50504581-22e6-432e-99a9-ec443415d807" />

5. Delete the unnecessary parts of the track. In the plot area you will see vertical separators between the lines.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/fba664bd-3882-49f6-8c49-e47929cf1d46" />

6. You can now easily assess the regularity of the lines and their geometric accuracy. If you have multiple data files, you can open them together to check for gaps between survey lines.

7. Click the Save icon.

<img width="357" alt="image" src="https://github.com/user-attachments/assets/2ef38372-bb8e-4646-b3fa-543788a8c176" />

This will not change your original data. Instead, it will create a file with the same name but the extension **.geohammer**, where all your line manipulations are stored.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/975f1e3a-9b9d-43bc-9329-06728cc19781" />

8. To save the lines as separate files, use the "Save to" icon and select "Multiple files with separate lines".

<img width="400" alt="image" src="https://github.com/user-attachments/assets/035991cd-2eef-4a83-8ba4-0f4f1b014189" />

9. To assess the data, mark and select the Depth field from the list of data fields, and generate a grid. Using the data plot and the colored grid, you can quickly validate the continuity of the data and the correlation between expected and measured values. Please note that GeoHammer is not full-fledged MBES data processing software. The Depth values here are recorded from the most vertical virtual beam of the MBES — the same values a single-beam echosounder would produce.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/698e52cf-acb4-4777-8250-9e7c60bda887" />









