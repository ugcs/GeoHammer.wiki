A magnetometer (or any other sensor) and the GNSS receiver rarely report a measurement at exactly the same moment: the sensor reading is usually a little late or early relative to the position it is assigned to. On a survey flown in parallel lines back and forth, this time lag shifts every anomaly forward along the flight direction, so on neighbouring lines the same anomaly appears displaced in opposite directions. On a map this shows up as a "herringbone" or zig-zag pattern.

The **Auto Time Lag Correction** script estimates the lag from the data itself and writes a corrected copy of the selected series. It declares the `"csv"` wildcard in its templates, so it is available for **any opened CSV file**.

<br>

***

## How it works

1. **Straight segments.** The script finds the dominant survey direction and splits the track into straight segments flown along it, in either direction. Turns, detours and segments much shorter than the longest one are skipped.
2. **Pairs.** Neighbouring segments flown in opposite directions that overlap along the survey direction form pairs.
3. **Matching.** For every candidate shift the series is shifted by that number of measurements, and the along-track gradients of the two segments of each pair are compared. The shift at which the two profiles match best over all pairs is the estimated lag. Shifts of up to about 6 m along the track are tried.
4. **Bias compensation.** The best shift is found separately for the pairs flown "forward-backward" and "backward-forward", and the two are averaged. This cancels the bias that anomalies crossed at an oblique angle add to one orientation.
5. **Result.** The selected series is shifted by the estimated number of measurements and written to a new column `<column>_LAG`, for example `TMI_LAG`. The shift is applied within each survey line: values that would come from outside the line are left empty. The shift follows the same convention as the _Time lag_ filter of the processing panel.

<br>

***

## Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| **Column** | column | `TMI` | Series to estimate the lag on and to correct. |

Latitude, longitude and the line column are taken from the template of the opened file automatically.

<br>

***

## Running the script

1. Open the survey file and select it in the file list.
2. Crop the takeoff and landing if needed. The survey must contain parallel lines flown in opposite directions and at least a few anomalies crossed by neighbouring lines: without anomalies there is nothing to match.
3. In the _"Scripts"_ tab pick **Auto Time Lag Correction**, choose the **Column** (for example `TMI` or an already filtered `TMI_LPF`) and click _"Apply"_.

<div align="center">
<img width="345" height="165" alt="time-lag-scripts-panel" src="https://github.com/user-attachments/assets/050e12f9-c5f5-4634-a98c-5ee225b31d1e" />
</div>

4. The log shows the estimate, for example:

```
Estimated shift: -280 measurements (~-1.11 m along track)
```

5. Select the new `<column>_LAG` series and check the result on the chart and in the grid: the zig-zag of anomalies across lines should be gone.

<div align="center">
<img width="1028" height="200" alt="time-lag-before-after" src="https://github.com/user-attachments/assets/5e057636-53da-4f84-88dc-13da8b17b8a9" />
</div>

_Analytic signal grid of a QuSpin survey before (left) and after (right) the correction. For this example a lag of 250 measurements (about 1 m) was added to the data with the Time lag filter: the large anomaly in the lower part splits in two on neighbouring lines. The script estimated a shift of −280 measurements: the added lag plus about 30 measurements of the survey's own lag._

The new column is not saved to disk until you save the file, and a run can be reverted with _Undo_. Running the script again on the same column replaces the `_LAG` column. Running it on a `_LAG` column itself (for example `TMI_LAG`) also writes the result to `TMI_LAG`.

<br>

***

## Messages

| Message | Meaning |
| --- | --- |
| _"Time lag cannot be determined: no straight segments in the track"_ | The track has no straight parts along a common direction, or no valid positions. |
| _"Time lag cannot be determined: no adjacent segments flown in opposite directions"_ | The lines are all flown in the same direction, or neighbouring lines do not overlap. |
| _"Time lag cannot be determined reliably: no pair has a distinct cost minimum"_ | No shift matches the lines clearly better than the others, usually because the survey has no distinct anomalies. No column is written. |
| _"Warning: only one pair orientation is reliable, oblique anomalies may bias the result"_ | The estimate comes from only one of the two line orientations and may be off by a few measurements. Check the result on the map. |
| _"Column '...' not found in input data"_ | The selected column, or the latitude / longitude column of the template, is missing in the file. |
