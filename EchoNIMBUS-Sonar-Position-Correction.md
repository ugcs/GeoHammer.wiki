On the EchoNIMBUS system the [Cerulean Surveyor 240-16](https://github.com/ugcs/GeoHammer/wiki/Cerulean-Surveyor-240%E2%80%9016-MBES) sonar head hangs on a two-link arm behind and below the GNSS antenna of the drone. During the flight the sonar driver logs the position of the sonar head, not of the antenna: the antenna position plus the arm offset computed from the drone heading and the sonar pitch and roll. The accuracy of these positions is limited by the real-time GNSS solution of the drone.

The **EchoNIMBUS sonar position correction** script recalculates the logged sonar positions in an SVLOG file from more accurate drone positions: a PPK solution or the SkyHub position log. It uses the same arm geometry as the sonar driver.

The script is available for SVLOG files and has no third-party dependencies. It works only with files recorded by EchoNIMBUS (Cerulean Surveyor 240-16): the file must contain the sonar attitude reports.

<br>

***

## Position file

The **Position file** parameter takes one of:

| Format | Recognized by | Requirements |
| --- | --- | --- |
| RTKLIB / Emlid `.pos` (PPK solution) | first line starts with `%` | Time in `GPST` or `UTC`; latitude and longitude in degrees (`latitude(deg)`, `longitude(deg)`). Heights must be ellipsoidal heights of the antenna itself: do not apply an antenna height or a geoid model in the PPK software. |
| SkyHub `position.csv` | first line starts with `Elapsed,` | Columns `Elapsed`, `Latitude`, `Longitude`, `Ellipsoidal Height`. |

The position file must belong to the same flight: it has to overlap the SVLOG file in time.

<br>

***

## How it works

For every position record (`$GPGGA`) logged by the driver in the SVLOG file, the script:

1. Takes the time of the record and the drone heading and sonar attitude logged at that moment.
2. Interpolates the antenna position from the position file at that time, the same way as the GeoHammer [Geotagger](https://github.com/ugcs/GeoHammer/wiki/The-use-of-Geotagging-function) does.
3. Adds the arm offset and writes the new sonar head position and altitude into the record.

A logged position is **kept unchanged** when:

- the position file has no data at that time: before its start, after its end, or in a gap longer than 2 s;
- the position file solution is worse than the logged one, for example a PPK float solution over a logged RTK fixed position. For `.pos` files the fix quality of the record is updated from the PPK solution; `position.csv` carries no quality, so the logged quality is kept.

The log reports how many positions were recalculated and how many were kept for each reason, for example:

```
Drone positions from flight_01.pos
Position file: 5123 positions
Recalculated 4980 of 5120 positions
Kept 140 positions unchanged: no data in the position file (outside its time range or in a gap over 2 s)
```

<br>

***

## Running the script

1. Open the EchoNIMBUS SVLOG file and select it in the file list.
2. In the _"Scripts"_ tab pick **EchoNIMBUS sonar position correction**.
3. Click _"Select"_ next to **Position file** and choose the `.pos` file or the `position.csv` of the flight.
4. Click _"Apply"_. The corrected track is shown on the map right away.

The SVLOG file on disk is not changed. To keep the corrected positions, write a new file with _"Save to..."_: for SVLOG files _"Save"_ stores only marks and line structure (see [Saving the results](https://github.com/ugcs/GeoHammer/wiki/Getting-Started-with-Python-Scripts#saving-the-results)). There is no _Undo_ for SVLOG files; to go back, reopen the original file.

<br>

***

## Messages

| Message | Meaning |
| --- | --- |
| _"Choose the position file: a PPK .pos or the flight position.csv"_ | The **Position file** parameter is empty. |
| _"Unknown position file format: ..."_ | The file is neither a RTKLIB/Emlid `.pos` nor a SkyHub `position.csv`. |
| _"Only .pos files with latitude/longitude in degrees are supported"_ | The `.pos` file has positions in another form (for example ECEF or NEU). Export it with latitude and longitude in degrees. |
| _"Not a SkyHub position.csv: no '...' column"_ | A required column is missing in `position.csv`. |
| _"The position file does not overlap the file in time. Check that the position file belongs to this flight"_ | The position file and the SVLOG file cover different time ranges. |
| _"No $GPGGA positions in the file"_, _"No $GPZDA dates in the file"_, _"No $GPHDT headings in the file"_ | The SVLOG file lacks the position, date or heading records the script needs. |
| _"No sonar attitude reports (packet 504) in the file"_ | The file was not recorded by a Cerulean Surveyor 240-16 sonar (for example an OmniScan 450 file). |
| _"Kept ... positions unchanged: the position file solution is worse than the logged one"_ | Some PPK positions have a worse fix than the logged ones and were not used. |
