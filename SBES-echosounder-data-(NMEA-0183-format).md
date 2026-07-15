GeoHammer has basic support for SBES (single-beam echosounders) data (Echologger [ECT400](https://shop.sphengineering.com/collections/echosounders/products/el-ect-400s), [ECT D24](https://shop.sphengineering.com/collections/echosounders/products/el-ect-d24s), [ECT D052](https://shop.sphengineering.com/collections/echosounders/products/el-ect-d052s)), recorded using SkyHub in NMEA 0183 format. That allows quick in-field data validation and lines splitting. Typically, the entire survey (flight) is recorded in a single file, which is inconvenient in many cases. For example, the recommended data processing software (Eye4Software Hydromagic) requires that check line data be stored in a separate file. With GeoHammer, you can split the NMEA 0183 log file into separate files and remove unnecessary portions of the data using the area selection tool or a simple line trimming tool.

Below are simple sequence of steps.

0. Download the data for this exercise.

Link: [EchoLogger D024S demo data](https://app.dronegis.sphengineering.com/api/v1/shared_urls/6a56a9a8d2bde00111bbc93e)

Navigate to "Attachments" section and download file "2026-06-19-08-52-07-echologger-0-NMEA.log".

1. Add an echosounder data file to GeoHammer (using the file open dialog or drag & drop). A typical survey will look like the example below — a survey grid with a check line perpendicular to the direction of the survey lines.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/110a7719-1109-4b74-a635-2cae8c73d99a" />

2. Double-click on the map or in the plot area to select a point on the survey trajectory, then use the "Split the line" icon to break the file. Repeat this operation as many times as you need.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/f7368f1d-2b97-4da8-b36a-d4c67ff1978b" />

3. Double-click the unnecessary segments and delete them.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/3858d556-2210-46e2-a479-e4b477da9df4" />

Hint: use this icon to display just one line in the plot area.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/285bc146-c816-49a3-8080-0ca0a4c1f06c" />

4. Finalize the splitting using the area selection tool and the scissors icon.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/e8b317a2-e660-4670-9bd7-f23e43f7ff12" />

5. Export the data into separate files — one file per line.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/b72c0483-6411-4735-9bea-3cac310243f8" />

6. For data assessment, you can use gridding and also analyze the data in the plot area.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/ef0b8ca5-9086-4b87-8e80-053fdf728da0" />

Note: If you use the save icon to save changes made to the file, the original file will not be modified. Instead, an additional file with the extension .geohammer will be created. That file stores all the information on how you split and deleted the lines. If you want to reverse these operations and see the original trajectory in GeoHammer, simply delete this additional file.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/19cf64ee-5105-48bb-9323-a7227929768c" />



