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

![image](https://github.com/user-attachments/assets/d48755b4-4d75-42d5-82fd-596ba4510e75)

2. Use the **“Select Area”** button to choose desired survey area and click **“Apply Crop”**.

![image](https://github.com/user-attachments/assets/10fa7ef2-8a4f-49c1-b9a8-c0dd48066648)

3. We won't be doing LP-filter for these datasets so the next step is to choose what kind of data do we want to see. By using central option menu for choosing different data, we can select our required radionuclides for gridding but if we don't need to know a specific isotope we can use **'Total'**. For gridding choose settings appropriate to your survey area - start with _cell size_ 1/4th of the spacing between lines and gradually decreasing it, in our case we'll do Cell size 0.1 and Blanking distance 2.5 to cover our survey area.

Note, that soil radionuclides ${\color{red}K-40}$, ${\color{red}U-238}$, ${\color{red}Th-232}$, and ${\color{red}Cs-137}$ are shown in **_Bq/kg_**, where as **'Total'** shows **_ppm_** _(parts per million)_.

<div align="center">

| ${\color{green}Total}$ |
| ------------- |
| <a href="url"><img src="https://github.com/user-attachments/assets/b556e70f-6258-4120-9418-0ab868fe63bb" height="600" width="1100" ></a> |
| ${\color{red}Th-232}$ |
| <a href="url"><img src="https://github.com/user-attachments/assets/6f847681-3515-4ffd-84ab-93bd545a3c60" height="600" width="1100" ></a> |
| ${\color{red}Cs-137}$ |
| <a href="url"><img src="https://github.com/user-attachments/assets/874853e4-62e3-493e-a0a6-2745c818a162" height="600" width="1100" ></a> |
| ${\color{red}K-40}$ |
| <a href="url"><img src="https://github.com/user-attachments/assets/d94fdb95-c673-419b-b40d-4368703a0009" height="600" width="1100" ></a> |
| ${\color{red}U-238}$ |
| <a href="url"><img src="https://github.com/user-attachments/assets/57e227c8-5f2c-449f-b338-092ca4f1b00c" height="600" width="1100" ></a> |

</div>

4. After choosing your required map, you can export it as .tiff file that you can upload to any CAD/GIS software.<br>
_**Note, that this option is only available for licensed software!**_

![image](https://github.com/user-attachments/assets/cb016f3c-ab48-4396-82ee-1c770151b778)

![image](https://github.com/user-attachments/assets/8e4ec34b-0b7a-451e-9cab-fb45c1ec00f5)
