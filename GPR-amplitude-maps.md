<div align="center">

<a href="url"><img src="https://github.com/user-attachments/assets/f32b0246-fec0-4898-96e0-2b44357e0d7b" height="500" width="500" ></a> 

</div>

GPR amplitude maps display the strength of radar signals reflected from underground surfaces over a specific two-way travel time. By showing variations in signal intensity across a 2D area, these maps help identify and confirm the presence of buried pipes, structures, and other objects. They are a valuable tool in subsurface investigations, providing insights into the composition and layout of underground features.

Here we will use datasets which can be downloaded [here](https://files.ugcs.com/s/3Bbid7CztgZLJgN).<br>
Download and extract 2020-06-03-05-49-37-gpr - processed.zip file.

***


1. Use the **“Open files”** toolbar button or Drag & Drop the required file for processing to UgCS Geohammer window.

![](https://github.com/user-attachments/assets/992ecb71-2632-401c-ab27-e8d7f6281c98)


2. Make sure you have enabled amplitude map layer ![image](https://github.com/user-attachments/assets/b7bdf6c4-1830-4aca-a47c-4f782b2c8e43) and have switched on Autogain function. We can also adjust Contrast slider for better visual presentation.

| ![image](https://github.com/user-attachments/assets/1d478a88-fc31-499f-acd5-2332da697d1c) | ![image](https://github.com/user-attachments/assets/aebc037f-cfe1-4857-885d-f5bbd7ed2e9d) |
| ------------- | ------------- |

3. In central area use ![](https://user-images.githubusercontent.com/21184180/86386341-45c8e280-bc9a-11ea-8ad7-293b0dc7ecb3.png) and ![](https://user-images.githubusercontent.com/21184180/86386430-6abd5580-bc9a-11ea-9261-0bae80f6bb35.png) sliders to place the upper dotted line above anomalies of interest, the lower line below anomalies. You will see amplitude map with your objects:

![image](https://github.com/user-attachments/assets/df9ed321-fb37-4e42-adf4-3db858e4ff2e)

4. If you need to make amplitude map layer points bigger, you can adjust the slider on the right side by the GPR processing menu:

![image](https://github.com/user-attachments/assets/cc4540e8-d39d-43b5-a6f7-715364430f2d)

5. When we have found our area of interest, we can export our amplitude map as a .geotiff file. Click ![](https://user-images.githubusercontent.com/21184180/86387047-47df7100-bc9b-11ea-933b-5d44755d9e03.png), select folder and file name, and click **Save**.

You will have GeoTiff file with your amplitude map. Coordinates are in WGS 84, Web Mercator (EPSG:3857) projection.<br>
Now you can import this file to any GIS/CAD software:

![image](https://github.com/user-attachments/assets/abaf3597-494d-486a-8c3a-2cebea69198a)