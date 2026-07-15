This page is dedicated to Cerulean Surveyor 240-16 MBES data pre-processing and in-field assessment.

Normally, entire survey (drone flight for SPH Engineering's [EchoNIMBUS-MBES](https://shop.sphengineering.com/products/echonimbus-mbes) or USV boat run) is recorded into one file consisting of multiple survey lines, often lines for the Patch Test, and data recorded when vehicle was going to/from survey grid. While Cerulean Sonar provides SonarView application free of charge, splitting of data file using SonarView is extremely not convenient, while all recommended MBES data processing software packages (BeamworX, Hydromagic) require lines in separate files, at least for the Patch Test.

GeoHammer allows quick lines splitting as well data assessment in the field without use of "heavy" software. All involved functions are available in free Geohammer version.

Below is a sequence of steps:

0. Download dataset used here by the [link](https://app.dronegis.sphengineering.com/api/v1/shared_urls/6a1d6a155dc1e175815b5a13), 'Attachments" section. You need only "2026-05-15-08-11-27-sonar-0.svlog" file.

1. Open this file in GeoHammer. Use "Toggle GPS track layer" icon if you don't see survey track after file import. Data series displayed in plot are can be selected in drop-down list using check marks. 

<img width="800" alt="image" src="https://github.com/user-attachments/assets/70458c7f-d946-4c90-a126-4f03aebca257" />

2. Double-click on track and use 'Split the line" icon to break the lines

<img width="500" alt="image" src="https://github.com/user-attachments/assets/f2212be1-b484-4468-bf03-a1ca7062667b" />

3. Delete unnecessary lines

<img width="500" alt="image" src="https://github.com/user-attachments/assets/4754e35c-741b-4ea9-9845-94d17ae60673" />

4. Use selection tool to select only useful parts of survey lines

<img width="500" alt="image" src="https://github.com/user-attachments/assets/50504581-22e6-432e-99a9-ec443415d807" />

5. Delete unnecessary parts of track. In plot area you will see vertical separators between lines.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/fba664bd-3882-49f6-8c49-e47929cf1d46" />

6. Now you can easily estimate regularity of lines and geometrical accuracy. If you have multiple data files, you can open them together to check if you have gaps between survey lines.

7. Click Save icon.

<img width="357" alt="image" src="https://github.com/user-attachments/assets/2ef38372-bb8e-4646-b3fa-543788a8c176" />

In reality, it will not change your data. Instead, it will create file with the same name and extension ".geohammer" where all your manipulations with lines are stored

<img width="600" alt="image" src="https://github.com/user-attachments/assets/975f1e3a-9b9d-43bc-9329-06728cc19781" />

8. To save lines as separate files, use "Save to" icon and select "Multiple files with separate lines"

<img width="400" alt="image" src="https://github.com/user-attachments/assets/035991cd-2eef-4a83-8ba4-0f4f1b014189" />

9. To assess the data, set flag & select Depth field in list of data field, and generate a grid. Using data plot and colored grid you can quickly validate continuity of the data and correlation between expected and gathered values. Please note that GeoHammer is not a full-blown data processing software for MBES. Depth here are values recoded from the most vertical virtual beam of MBES, the same as we would get if we use MBES. 

<img width="800" alt="image" src="https://github.com/user-attachments/assets/698e52cf-acb4-4777-8250-9e7c60bda887" />









