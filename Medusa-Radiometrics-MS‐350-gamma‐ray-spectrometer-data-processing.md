<div align="center">

<a href="url"><img src="https://github.com/user-attachments/assets/b0bf45f9-5785-4174-9d84-05b7a8aaeb03" height="700" width="1050" ></a>

</div>

A gamma-ray spectrometer (GRS) is a scientific instrument designed to measure and analyze the energy and intensity of gamma rays emitted by radioactive substances. Gamma rays are high-energy electromagnetic radiation, and their specific energies are unique to the elements emitting them, making gamma-ray spectrometers essential tools in many fields. The solution utilizes the [Medusa Radiometrics](https://www.medusa-radiometrics.com/) gamma-ray radiation sensors to detect and analyze signals emitted by soil radionuclides, such as potassium ${\color{red}K-40}$, uranium ${\color{red}U-238}$, thorium ${\color{red}Th-232}$, and cesium ${\color{red}Cs-137}$.


Data was gathered using a [Medusa Radiometrics MS-350 gamma-ray spectrometer](https://shop.sphengineering.com/products/medusa-radiometrics-ms-350-gamma-ray-spectrometer?srsltid=AfmBOorzqGxX6MQYWyiE_ZrGX2jdcraJV8PlK_wWcwK5FoHLrWjMVTDm) over the SPH Engineering's test range.


[Link to the data samples used in this tutorial.](https://app.dronegis.sphengineering.com/project/66cf1d6b997e951db6e43af6/dataSet/66cf1d84997e951db6e43af7/map?shared_url=66d04646997e951db6e4e97f&_gl=1*1w0xv1v*_gcl_au*MTM2MDQ3ODU3Ni4xNzM3MDE2NjEx*_ga*MTA2MjI5MjQ2NC4xNzI5MDYxMzI0*_ga_FXYYM6WQB9*MTc0MzU3Nzc3Ny4zMC4xLjE3NDM1Nzg5MjYuNTguMC4w)<br>
Check the attachment tab for **MS-350_1m_AGL_2024-08-28T09_56_45.zip**. After downloading it, select file **'concentrations.csv'**<br>
<br>
More detailed report about the Medusa MS-350 gamma-ray spectrometrer can be found [**here**](https://www.sphengineering.com/news/new-solution-in-sph-engineering-portfolio-drone-integrated-gamma-ray-radiation-sensor).

***

1. Use the **“Open files”** toolbar button or Drag & Drop the required file for processing.

<img width="701" height="359" alt="image" src="https://github.com/user-attachments/assets/60af931a-adb9-4b31-a788-9a293e386c0d" />

2. Use the **“Select Area”** button to choose desired survey area and click **“Apply Crop”**.

<img width="611" height="614" alt="image" src="https://github.com/user-attachments/assets/63136dd5-d771-45cf-a5c6-90ac540225f7" />"

3. We won't be doing LP-filter for these datasets so the next step is to choose what kind of data do we want to see. By using central option menu for choosing different data, we can select our required radionuclides for gridding but if we don't need to know a specific isotope we can use **'Total'**. For gridding choose settings appropriate to your survey area - start with _cell size_ 1/4th of the spacing between lines and gradually decreasing it, in our case we'll do Cell size 0.1 and Blanking distance 2.5 to cover our survey area. For better visual demonstration, let`s enable hill-shading and smoothing options.

<div align="center">

<img width="347" height="279" alt="image" src="https://github.com/user-attachments/assets/012fcf8d-e515-4782-aae1-9fef27a57ca9" />

<div/>

Note, that soil radionuclides ${\color{red}K-40}$, ${\color{red}U-238}$, ${\color{red}Th-232}$, and ${\color{red}Cs-137}$ are shown in **_Bq/kg_**, where as **'Total'** shows **_ppm_** _(parts per million)_.

<div align="center">

| ${\color{green}Total}$ |
| ------------- |
| <a href="url"><img src="https://github.com/user-attachments/assets/ef8da6e0-1ce3-451d-9310-c339f2843604" height="400" width="900" ></a> |
| ${\color{red}Th-232}$ |
| <a href="url"><img src="https://github.com/user-attachments/assets/83f37de7-522e-4813-9318-f9e2c2819266" height="400" width="900" ></a> |
| ${\color{red}Cs-137}$ |
| <a href="url"><img src="https://github.com/user-attachments/assets/b275569b-2e4c-43f1-b1d9-eb792e18c16c" height="400" width="900" ></a> |
| ${\color{red}K-40}$ |
| <a href="url"><img src="https://github.com/user-attachments/assets/ba2f5aa5-4cc5-40cc-94b6-1735c327918c" height="400" width="900" ></a> |
| ${\color{red}U-238}$ |
| <a href="url"><img src="https://github.com/user-attachments/assets/d5785ad1-eec1-4348-b5e6-f96f3b4fbc31" height="400" width="900" ></a> |

<div align="center">

4. After choosing your required map, you can export it as .tiff file that you can upload to any CAD/GIS software.<br>
_**Note, that this option is only available for licensed software!**_

<div/>

<img width="478" height="178" alt="image" src="https://github.com/user-attachments/assets/50c9b047-70f3-49f5-9b9a-b7c8d167eea7" />

<div/>
<br>
<br>

![image](https://github.com/user-attachments/assets/8e4ec34b-0b7a-451e-9cab-fb45c1ec00f5)