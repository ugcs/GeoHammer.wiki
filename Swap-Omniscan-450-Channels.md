<div align="center">
<img width="900" height="506" alt="image" src="https://github.com/user-attachments/assets/b35c1679-006c-4319-890b-2b0a955aad62" />
</div>

The [Cerulean OmniScan 450](https://shop.sphengineering.com/products/echonimbus-sss) side-scan sonar records port and starboard as two separate ping streams inside the same SVLOG file. If the sonar was mounted upside-down, or the port/starboard cabling was crossed during a survey, every ping ends up labelled with the wrong side, and the waterfall / imagery come out mirrored left-to-right. The **Swap Omniscan 450 channels** script fixes this directly in the SVLOG file, without needing to re-record or re-process the survey.

Since the script declares the `SVLOG` template, it appears in the _Scripts_ drop-down only for opened Cerulean SVLOG files.

_Note:_ this script only runs on **Windows** — its metadata restricts it to that platform, so it will not appear in the _Scripts_ drop-down on macOS or Linux.
<br>

**Workflow summary.** <br>
An OmniScan 450 SVLOG file is a stream of packets, each carrying a `b'BR'` magic header, a packet id and a checksum. The script walks the file packet by packet and, for every side-scan ping packet it finds:

* **Reads the transducer look-angle** stored in the payload — `+90.0` for starboard, `-90.0` for port.
* **Flips its sign**, which relabels the ping to the opposite side.
* **Recomputes the packet's checksum**, since the payload changed.

Only that one field is touched per ping — the raw sample data is never modified, and packets that are not side-scan pings (navigation, attitude, bathymetry, …) are left completely untouched. The script has no third-party dependencies.

<br>

***

1. Use the "Open files" toolbar button or drag & drop the OmniScan 450 SVLOG file that needs its channels swapped.

<div align="center">

<img width="600" alt="chart" src="https://github.com/user-attachments/assets/3966d8bc-d09a-41b4-8b34-55ab5b4e6c3e" />

</div>

2. In the _Scripts_ panel, choose **Swap Omniscan 450 channels**. The script has no parameters — it always processes the whole file.

<div align="center">

<img width="360" height="132" alt="script" src="https://github.com/user-attachments/assets/61a380ee-7ec1-41b7-9422-87e5e171bcaa" />

</div>

3. Click _"Apply"_.

<br>
<br>

<div align="center">

One small technical note!

Like all GeoHammer scripts, this script works on a temporary copy of the opened file, and the SVLOG file on disk is not changed. The swapped channels are shown in GeoHammer right away, but they are **not saved by _"Save"_**: for SVLOG files _"Save"_ stores only marks and line structure. Use _"Save to..."_ to write a new SVLOG file with the swapped channels (see [Saving the results](https://github.com/ugcs/GeoHammer/wiki/Getting-Started-with-Python-Scripts#saving-the-results)).

There is no _Undo_ for SVLOG files. Running the script a second time simply swaps the channels back.

If the file is damaged, the script stops with _"Sync lost at packet N"_ and the data in GeoHammer stays unchanged.

</div>
