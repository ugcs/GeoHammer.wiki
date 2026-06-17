UgCS GeoHammer can load GSSI DZT files.

Data samples are available [here](https://www.mdpi.com/2306-5729/3/4/40?fbclid=IwAR1N5k17PDLOTEjkP1ihJL3KMbvwpz3sZtWKu_xnMFvyW8mfSIsAoE1oRrY) (scroll down to the ZIP archive https://www.mdpi.com/2306-5729/3/4/40/s1) or [here](https://arcticdata.io/catalog/view/doi%3A10.18739%2FA2CR5NB9R) - (download files **PROJECT006__001.DZT** and **PROJECT006__001.DZG** as samples)

Click on 'Open files..' or drag & drop _.DZT_ file into GeoHammer. If there is no corresponding _.DZG_ file with coordinates, GeoHammer will display profile only:

<img width="2560" height="500" alt="image" src="https://github.com/user-attachments/assets/efb64346-4c80-452b-afea-0823699b29dc" />

If a file with the same name but a .DZG extension (containing coordinates for each trace) is located in the same folder as the .DZT file, GeoHammer will display the corresponding GPS track on the map.

<img width="870" height="708" alt="image" src="https://github.com/user-attachments/assets/dc691737-68d2-4f31-a663-d780707240ac" />

Due to very high contrast that _.DZT_ file comes with, we can reduce it, to make the profile more easily understandable. Using 'Background' menu in processing area, we can set it to a much lower value, e.g., 24 and also apply "Remove Background".

<img width="348" height="319" alt="image" src="https://github.com/user-attachments/assets/44ff989b-5b5f-45eb-9473-1bad9cf4c1f5" />

Just with some simple processing steps we have acquired much better looking radargram, that we can also use for further interpretation:

<img width="2560" height="500" alt="image" src="https://github.com/user-attachments/assets/5349bf13-b79e-434c-b0e8-29d0a8b07ee8" />

<br>
<br>

If a MultiChannel GPR file is uploaded, GeoHammer allows you to choose which individual channel you want to display and work with. MultiChannel GPR data usually comes from systems that record several radar channels at the same time, for example when using multi-antenna GPR equipment (SIR-30, SPIDAR, Stream DP, GeoScope, MALÅ MIRA HDR and more), antenna arrays, or survey setups where different antenna frequencies or receiver positions are recorded in one file. Instead of loading each channel as a separate file, all channels are stored together, and the user can then select the required channel for viewing, interpretation, or further processing in GeoHammer.

<img width="1034" height="534" alt="image" src="https://github.com/user-attachments/assets/9ef7e74e-f509-490b-b7a2-fdda9a5af246" />
