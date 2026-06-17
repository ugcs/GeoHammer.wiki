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

<img width="801" height="403" alt="image" src="https://github.com/user-attachments/assets/8505d62b-b524-4939-ba1f-720e847b532c" />

2. Use the **“Select Area”** button to choose desired survey area and click **“Apply Crop”**.

<img width="742" height="691" alt="image" src="https://github.com/user-attachments/assets/1e1f6294-8203-4db4-88eb-85cb43a1ada2" />

3. Next step is to choose what kind of data we want to see. By using central option menu for choosing different data, we can select our required radionuclides for gridding but if we don't need to know a specific isotope we can use **'Total'**. For gridding choose settings appropriate to your survey area - start with _cell size_ 1/4th of the spacing between lines and gradually decreasing it, in our case we'll do Cell size 0.1 and Blanking distance 2.5 to cover our survey area. 

<br>

For individual radiometric grids, a perceptually uniform sequential colour scale, such as Viridis, was used with histogram stretching to improve the visual interpretation of spatial anomalies while avoiding artificial colour-boundary effects.

<div align="center">

<img width="287" height="362" alt="image" src="https://github.com/user-attachments/assets/2b1f379c-af2d-4d00-b0a4-a1af219f7355" />

<div/>

Note, that soil radionuclides ${\color{red}K-40}$, ${\color{red}U-238}$, ${\color{red}Th-232}$, and ${\color{red}Cs-137}$ are shown in **_Bq/kg_**, where as **'Total'** shows **_ppm_** _(parts per million)_.

<div align="center">

| ${\color{green}Total}$ |
| ------------- |
| <img width="580" height="490" alt="image" src="https://github.com/user-attachments/assets/3e68adb8-1011-4843-bcd9-d65baa08d27c" /> |
| ${\color{red}Th-232}$ |
| <img width="580" height="488" alt="image" src="https://github.com/user-attachments/assets/72097fed-a8d7-4e9e-9eed-571f41675761" /> |
| ${\color{red}Cs-137}$ |
| <img width="589" height="487" alt="image" src="https://github.com/user-attachments/assets/bde1ed2d-9ab1-4660-bc11-33b3bf0b01ed" /> |
| ${\color{red}K-40}$ |
| <img width="596" height="496" alt="image" src="https://github.com/user-attachments/assets/1a0c4309-1c50-4c75-ba68-336d14c6d1a0" /> |
| ${\color{red}U-238}$ |
| <img width="580" height="490" alt="image" src="https://github.com/user-attachments/assets/9d245ee9-d7b2-40cc-96f6-cc7b42e0eaf4" /> |

<div align="center">

After choosing your required map, you can export it as .tiff file that you can upload to any CAD/GIS software.<br>
_**Note, that this option is only available for licensed software!**_

<div/>

<img width="374" height="148" alt="image" src="https://github.com/user-attachments/assets/d89b5632-71a0-4b6d-bf94-f8b91afd915f" />

<div/>
<br>
<br>

![image](https://github.com/user-attachments/assets/8e4ec34b-0b7a-451e-9cab-fb45c1ec00f5)