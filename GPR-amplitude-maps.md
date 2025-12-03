<div align="center">

<a href="url"><img src="https://github.com/user-attachments/assets/f32b0246-fec0-4898-96e0-2b44357e0d7b" height="500" width="500" ></a> 

</div>

GPR amplitude maps display the strength of radar signals reflected from underground surfaces over a specific two-way travel time. By showing variations in signal intensity across a 2D area, these maps help identify and confirm the presence of buried pipes, structures, and other objects. They are a valuable tool in subsurface investigations, providing insights into the composition and layout of underground features.

Here we will use datasets which can be downloaded [here](https://files.ugcs.com/s/3Bbid7CztgZLJgN).<br>
Download and extract 2020-06-03-05-49-37-gpr - processed.zip file.

***


1. Use the **“Open files”** toolbar button or Drag & Drop the required file for processing to UgCS Geohammer window.

<img width="1275" height="939" alt="image" src="https://github.com/user-attachments/assets/ecde8a2d-4c4f-448f-b2af-5a26e05c96ae" />

2. Make sure you have enabled amplitude map layer ![image](https://github.com/user-attachments/assets/b7bdf6c4-1830-4aca-a47c-4f782b2c8e43) and have switched on Autogain function. We can also adjust Contrast slider for better visual presentation.

| <img width="490" height="87" alt="image" src="https://github.com/user-attachments/assets/e2ccca28-599f-415b-ab09-0033ea463730" /> | <img width="320" height="398" alt="image" src="https://github.com/user-attachments/assets/838d8da0-44ea-4ec4-834d-3111d97191f4" /> |
| ------------- | ------------- |

3. In central area use ![](https://user-images.githubusercontent.com/21184180/86386341-45c8e280-bc9a-11ea-8ad7-293b0dc7ecb3.png) and ![](https://user-images.githubusercontent.com/21184180/86386430-6abd5580-bc9a-11ea-9261-0bae80f6bb35.png) sliders to place the upper dotted line above anomalies of interest, the lower line below anomalies. You will see amplitude map with your objects:

<img width="2474" height="450" alt="image" src="https://github.com/user-attachments/assets/ec1b356c-a9a8-4888-b909-b003fdc2a513" />

4. If you need to make amplitude map layer points bigger, you can adjust the slider on the right side by the GPR processing menu:

<img width="351" height="268" alt="image" src="https://github.com/user-attachments/assets/ad2db278-1df6-411f-94be-3e0ce76895cd" />

5. When we have found our area of interest, we can export our amplitude map as a .geotiff file. Click 'Export', select data type, choose folder and file name, and click **Save**.

<div align="center">

<img width="145" height="115" alt="image" src="https://github.com/user-attachments/assets/7c34dd30-3e2d-4f5b-8006-5c78d81b2557" />

</div>

You will have GeoTiff file with your amplitude map. Coordinates are in WGS 84, Web Mercator (EPSG:3857) projection.<br>
Now you can import this file to any GIS/CAD software:

![image](https://github.com/user-attachments/assets/abaf3597-494d-486a-8c3a-2cebea69198a)