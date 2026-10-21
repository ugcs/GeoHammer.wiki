| <img src="https://github.com/user-attachments/assets/0f80b37b-1d7b-41cf-8086-70583b68558a" height="450" width="500"> | <img src="https://github.com/user-attachments/assets/53dc35a4-73c9-4e6d-9d8f-3405b8c64f80" height="450" width="650"> |
| ----- | ----- |


MagNIMBUS is a lightweight magnetometer system designed for flexible deployment across a range of survey conditions. Depending on operational needs and processing requirements, it can be configured either as a gradiometer or as a single-sensor unit with a foldable mount.

When using gradiometer configuration, this setup streamlines data processing and eliminates the need for a magnetometer base station (when searching for man-made objects). In addition, gradiometric measurements enable magnetic surveys in close proximity to external electromagnetic field sources (e.g., power lines), where single-sensor measurements may be more susceptible to interference.

Currently, MagNIMBUS is the only lightweight magnetometer system on the market that supports a gradiometer configuration. As a result, it offers a distinct operational advantage by both simplifying processing workflows and enabling reliable surveying in environments influenced by external electromagnetic noise.
<br>

Data used in this tutorial can be downloaded [here](https://app.dronegis.sphengineering.com/project/6613ceea57b2fd651d231068/dataSet/664dc45590bdd1186b03323c/globe?shared_url=664dc74790bdd1186b033b53). <br>
Data was gathered using a [MagNIMBUS atomic total-field magnetometer](https://shop.sphengineering.com/products/magnimbus-magnetometer) over the SPH Engineering's test range with buried pipes and barrels.
<br>

| **Category** | **Parameter** | **Description** |
|---|---|---|
| Flight parameters | Flight altitude | 1.5 m (True Terrain Following altimeter) |
| Flight parameters | Magnetometer sensor altitude from ground | 0.5 m (lower QuSpin sensor); 2.0 m (upper QuSpin sensor) |
| Flight parameters | Flight velocity | 5 m/s |
| Hardware | Magnetometer setup | SPH Engineering’s QuSpin Gradiometer setup |
| Hardware | Drone platform | DJI M300 RTK drone |
| Hardware | Onboard computer & navigation | SkyHub onboard computer with True Terrain Following system and RTK GPS |

<br>

***

1. Use the **Open files** toolbar button or drag and drop the required file for processing.

<img width="942" height="602" alt="image" src="https://github.com/user-attachments/assets/b6700a0c-49cc-4b85-a298-6f8c7336906c" />

2. Use the **Select Area** button to choose the desired survey area, then click **Apply Crop**.

<img width="536" height="534" alt="image" src="https://github.com/user-attachments/assets/15b7cbdb-413c-45c8-8b74-d524085c22a9" />

3. In the data processing zone, you can select between the TMI (lower sensor) or TMI_1 (upper sensor). First we will select TMI and apply Low-Pass filter of 50 fiducials. After you have applied the LP-filter to TMI, do the same process with TMI_1.

<img width="351" height="302" alt="image" src="https://github.com/user-attachments/assets/3db2cf49-011b-4a9b-b83f-ec674e5582bd" />

4. After both of the sensors have been filtered, you will end up with two more data columns - TMI_LPF and TMI_1_LPF.

<img width="314" height="335" alt="image" src="https://github.com/user-attachments/assets/505c2276-1cbe-427c-a367-47a3e236f6f8" />

5. In the scripts menu, choose 'Gradient Calculation'. If your data columns (for lower and upper sensor) are the same as the ones we just made, they should automatically be linked: <br>
Lower sensor column - TMI_LPF and Upper sensor column - TMI_1_LPF.

<img width="307" height="225" alt="image" src="https://github.com/user-attachments/assets/70a9aaa7-27a8-41c2-a46a-bf1050256002" />

6. When you have chosen the correct columns, click 'Apply'. The script will automatically download all the required dependencies for it to work.
If everything worked properly, a message in the log will be shown: <br>

> [Gradient calculation] Done <br>
> [Gradient calculation] Script executed successfully.

Now go back to processing area and you will find a new column, called **Gradient**. Check it and remove everything else. Now let's apply gridding to it. <br> For cell size we'll put **0.1** and for the blanking distance **1m**. For smoother interpolation, check 'Enable smoothing' box and click apply.

<img width="306" height="366" alt="image" src="https://github.com/user-attachments/assets/df5adc03-c2c9-4bf0-8f3e-da80880d8b81" />
 <br>
<img width="716" height="594" alt="image" src="https://github.com/user-attachments/assets/20268b88-2f90-40ad-9ba6-436c26fe633f" />

<br>
<br>

<div align="center">

Why it’s useful?

Magnetic signals from buried objects or geology get weaker with distance. The lower sensor “sees” them more strongly than the upper sensor. Subtracting:

</div>

* Enhances shallow/near-surface anomalies (buried metal, UXO, pipelines, near-surface geology)
* Reduces common noise that affects both sensors similarly (diurnal variations, some regional field effects, some platform noise)

<div align="center">

That’s why gradiometers are often better near power lines and other EM-disturbed areas: a lot of unwanted variation shows up in both sensors, and subtraction cancels part of it.

One small technical note!

This script computes a **difference**, not a “per meter” gradient.
If you want the gradient in physical units like nT/m, you’d divide by the vertical separation between sensors:

**(TMI_lower − TMI_upper) / Δz**

If your lower sensor is at 0.5 m and upper at 2.0 m, then Δz=1.5 m.

</div>