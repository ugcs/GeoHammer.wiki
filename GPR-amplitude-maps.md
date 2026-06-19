<div align="center">

<a href="url"><img src="https://github.com/user-attachments/assets/f32b0246-fec0-4898-96e0-2b44357e0d7b" height="500" width="500" ></a> 

</div>

GPR amplitude maps show the strength of radar signal reflections from subsurface features within a selected two-way travel time range. By displaying variations in signal intensity across a 2D area, these maps help identify and confirm buried pipes, structures, and other underground objects. They are a useful tool for subsurface investigations, as they provide a clearer understanding of the composition and spatial layout of underground features.

Here we will use datasets which can be downloaded [here](https://files.ugcs.com/s/3Bbid7CztgZLJgN).<br>
Download and extract 2020-06-03-05-49-37-gpr - processed.zip file.

***
1. Use the **Open files** toolbar button, or drag and drop the file you want to process directly into the GeoHammer window.

<img width="804" height="698" alt="image" src="https://github.com/user-attachments/assets/7e6b6955-efe2-48fc-95f3-29d39c6da504" />

2. Make sure the amplitude map layer ![image](https://github.com/user-attachments/assets/b7bdf6c4-1830-4aca-a47c-4f782b2c8e43) is enabled and the Autogain function is switched on. You can also adjust the Contrast slider to improve the visual presentation.

| <img width="496" height="42" alt="image" src="https://github.com/user-attachments/assets/913d336c-b688-4f77-ad3d-4e04fddc2007" /> | <img width="347" height="378" alt="image" src="https://github.com/user-attachments/assets/f407fd2b-6da0-46e1-b1a6-977c38466ba2" /> |
| ------------- | ------------- |

3. In the central area, use the blue triangle sliders to position the upper dotted line above the anomalies of interest and the lower dotted line below them. The amplitude map will then display the selected objects:

<img width="1034" height="869" alt="image" src="https://github.com/user-attachments/assets/4df5ee46-d949-4e34-bf9a-842e041ffbb5" />

Note that using only the slider will change the position for all currently imported GPR profiles. To adjust them independently, press and hold the **CTRL** key while moving the slider. This can be useful when one GPR profile is slightly shifted compared to the others. Instead of moving all imported profiles at once, you can adjust only the selected profile so that its amplitude map aligns correctly with the survey area.

<img width="528" height="407" alt="image" src="https://github.com/user-attachments/assets/ba3e4173-94bb-4f3b-9ae1-b202fd297bb0" />


4. If you need to increase the size of the amplitude map layer points, adjust the slider on the right side of the GPR processing menu:

<img width="350" height="255" alt="image" src="https://github.com/user-attachments/assets/80a0f301-2920-4177-8d40-542ecf21937b" />

5. Once the area of interest has been identified, export the amplitude map as a `.geotiff` file. Click **Export**, select the data type, choose the destination folder and file name, then click **Save**.

<div align="center">

<img width="498" height="162" alt="image" src="https://github.com/user-attachments/assets/8a222fe8-331c-4e4b-bd31-e0b3d6e6e0e5" />

</div>

The exported GeoTIFF file will contain your amplitude map. The coordinates are in the WGS 84 / Web Mercator projection (EPSG:3857).<br>
You can now import this file into any GIS/CAD software:

![image](https://github.com/user-attachments/assets/abaf3597-494d-486a-8c3a-2cebea69198a)