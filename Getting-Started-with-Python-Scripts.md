GeoHammer can run Python scripts directly on the currently opened survey file. Scripts are useful for tasks that are easier to express in Python than in the built-in processing chain — automated anomaly marking, gradient and gradiometer calculations, distance / depth / weight estimation, data correction, and so on. When a script finishes, its results (new columns, marks or filtered values) appear in the chart and on the map straight away.

Scripts live in the `scripts` folder next to the GeoHammer executable. Each script is a pair of files with the same base name: a `.py` file with the code and a small `.json` file that tells GeoHammer how to show the script in the interface.

Scripts need Python 3.8 or newer. Set the interpreter in _Settings → Python Executor Path_.

<br>

***

## Running a script

1. Open a CSV or SEG-Y file in GeoHammer (_"Open files"_ or drag & drop).
2. Select the file in the file list so that its chart is active.
3. In the right-hand processing panel switch to the _"Scripts"_ tab.
4. Pick a script from the _"Select script"_ drop-down.

<img width="352" height="612" alt="Screenshot 2026-04-21 at 11 17 26" src="https://github.com/user-attachments/assets/547044e4-a5cb-4f03-af60-5c29479e4203" />

5. Fill in the parameters shown below the drop-down. Required fields are marked with a `*` next to their label, and the last values you used are pre-filled automatically.
6. Click _"Apply"_ to run the script on the selected file, or _"Apply to All"_ to run it on every loaded file of the same sensor type.

While the script is running, the bottom status bar shows the last lines of its output, and the _Scripts_ panel is locked until it finishes. New or modified columns, marks and traces are reloaded into the chart automatically.

For CSV and GPR files a script run can be undone with _Undo_, like any other edit. One _Undo_ reverts a whole _"Apply to All"_ run on all files. For sonar (SVLOG) and NMEA files there is no undo, so save your file before running a script on them.

The results are **not saved to disk automatically**. See [Saving the results](#saving-the-results).

<br>

***

## Script parameters

Each script defines its own parameters, and every parameter has one of the types below. The type is the value of the `type` field in the script's [metadata](#adding-a-new-script); it decides which field is shown in the _Scripts_ panel and how the value is checked when _"Apply"_ is pressed.

| `type` | Field in the _Scripts_ panel | Passed to the script | Checked on _"Apply"_ |
| --- | --- | --- | --- |
| `STRING` | Text field, for names and free text. | `--<name> <text>` | — |
| `INTEGER` | Numeric field for whole numbers. | `--<name> <number>` | Must be a whole number within `min`/`max`, if set. |
| `DOUBLE` | Numeric field for decimals, e.g. a threshold in nT. | `--<name> <number>` | Must be a number within `min`/`max`, if set. |
| `BOOLEAN` | Check box, for on/off options such as _"Override existing marks"_. | `--<name>` when checked, nothing when unchecked | — |
| `FILE_PATH` | Text field with a _"Select"_ button that opens a file dialog. | `--<name> <path>` | The file must exist. |
| `FOLDER_PATH` | Text field with a _"Select"_ button that opens a folder dialog. When left empty, most scripts save their output next to the input file. | `--<name> <path>` | The folder must exist. |
| `COLUMN_NAME` | Drop-down of the columns of the opened file. | `--<name> <column header>` | — |
| `ENUM` | Drop-down with the fixed list of options from `enum_values`. | `--<name> <option>` | Must be one of `enum_values`. |
| `LINE_INDEX` | Spinner for picking a line of the opened file, with a _"Use selected"_ button. | `--<name> <line index>` | Must be a line of the opened file. |
| `ORIGINAL_PATH` | Never shown. | `--<name> <path of the opened file>` | — |

A field marked with `*` is required: _"Apply"_ stays disabled until it has a value. An optional field that is left empty is still passed to the script, as an empty string (`--<name> ""`).

Some parameters are **hidden**: they have no field in the _Scripts_ panel, and GeoHammer fills in their values for each processed file. These are the column parameters of the [column names](#column-names) section and the `ORIGINAL_PATH` parameter. `ORIGINAL_PATH` receives the absolute path of the file opened in GeoHammer, not the path of its temporary copy, so a script can name its output files after the source file and save them next to it.

**Column selectors** (`COLUMN_NAME`) refresh automatically when you filter or process the data, so new columns like `TMI_LPF` appear as soon as they are created.

**Enum drop-downs** (`ENUM`) select the first option by default; on subsequent runs the previously chosen value is restored.

**Line selectors** (`LINE_INDEX`) fill in whichever line is currently selected on the chart or the map when you press _"Use selected"_. A freshly opened file that has not been split is a single line, index `0`; splitting it into more lines (for example with the map's _"Split Line"_ tool) makes further indices available. The valid range for the opened file is shown next to the field's label, e.g. `Survey line (0-5)`. GeoHammer passes only that line's data to the script — the rest of the file is cropped out of the temporary copy before the script runs — and scripts with this parameter do not write their result back into the opened file, since they act on one line at a time rather than the whole dataset.

<br>

***

## Script visibility

The _Scripts_ drop-down is filtered by the current file's **template**. Each script declares the templates (MagNIMBUS, MagDrone R1/R3/R4, Medusa, SEG-Y, …) it was designed for, and only scripts that match the opened file appear in the list.

A script can also declare the special wildcard `"csv"` in its `templates` array. Scripts marked this way show up for **any CSV file**, regardless of its specific template name — useful for generic tools like decimation or column arithmetic. The wildcard can be combined with specific template names (for example `["csv", "MagNIMBUS"]`) to cover both the generic CSV case and any non-CSV templates the script also supports.

Scripts that declare `operating_systems` are listed only on those systems (for example, the Geosoft export runs only on Windows).

The list is read from the `scripts` folder each time the drop-down is opened, so a script copied into the folder appears without a restart. A script whose `.json` file cannot be read is left out of the list and the problem is written to the log; the other scripts stay available.

If a script you expect to see is missing, open a file of the template it was made for, or add the template (or `"csv"`) to the script's `.json` file. If the drop-down is empty, it usually means the current file has no template associated with it — see [Template Format Specification](https://github.com/ugcs/GeoHammer/wiki/Template-Format-Specification) for how templates are assigned.

<br>

***

## Dependencies

Before each run, GeoHammer checks that every package the script imports is available, and installs the missing ones with `pip`.

The package list is taken from the file `<script name>_requirements.txt` next to the script (for example, `data_decimation_requirements.txt` for `data_decimation.py`). Built-in scripts ship with this file. When the file is missing, GeoHammer creates it from the script's `import` statements with the [pipreqs](https://pypi.org/project/pipreqs/) tool, which is itself installed on first use. To pin package versions for your own script, write this file yourself in the `requirements.txt` format.

A few things worth knowing:

- Dependencies are installed **into the Python interpreter selected in _Settings → Python Executor Path_**, not into GeoHammer itself. When a virtual environment (venv, conda, …) is configured, the packages are placed inside that environment and nothing else on the system is touched.
- An internet connection is only required on the first run. On subsequent runs the packages remain installed and the script starts immediately.
- If all imports of the script already work in the selected Python environment, the installation step is skipped and the installed versions are used.
- If the Python environment is broken — for example, a package is listed as installed but fails to import because of a partial upgrade, a mismatched binary, or a corrupted install — GeoHammer detects this after the regular install step and offers to reinstall the full set of script dependencies from scratch. Confirming the prompt re-runs `pip install` with `--force-reinstall --no-cache-dir`, which replaces every package the script needs with a clean copy and usually clears the issue without any manual intervention.
- If installation fails (for example on a machine without internet), the log explains what happened. Missing libraries can then be installed manually — for example `python -m pip install numpy pandas scipy` — and the script can be re-run.

Most of the built-in scripts rely on **NumPy, Pandas and SciPy**. The RSS processing script additionally uses **ObsPy** for SEG-Y input/output, and some scripts use **pyproj** for coordinate projection.

<br>

***

## Working with your data

Scripts never modify your original file directly. When _"Apply"_ is pressed, GeoHammer makes a temporary copy of the currently opened file and hands that copy to the script. The script reads the copy, writes its results back into it, and only after it finishes does GeoHammer reload the modified copy into the chart.

Under the hood, every run follows the same pipeline:

1. **Dependency check.** GeoHammer makes sure every package the script imports is available in the configured Python environment. Missing packages are installed with `pip` from the script's requirements file; broken environments trigger the force-reinstall flow described in _Dependencies_.
2. **Temporary copy.** The currently opened file is saved to a fresh temporary file in the system temp directory. The file keeps the original extension, but a random number is appended to its name (for example, `data.sgy` becomes `data5512567481075673675.sgy`), so a script cannot rely on the name of the file it receives; use an `ORIGINAL_PATH` parameter to get the name of the opened file. This copy — not the original — is the one the script will see. For CSV files the copy holds the data as it is in GeoHammer, with all unsaved edits. For GPR files (SEG-Y, DZT) the copy is the file **as it is on disk**: edits kept only in GeoHammer, such as marks or cropping, are not in it.
3. **Command build.** GeoHammer assembles a command line of the form `<python> <scripts/script.py> <temp file> [--key value | --flag]`, where each parameter value from the _Scripts_ panel and each hidden parameter is appended as `--name value`, and each boolean option is appended as a bare `--flag` only when it is checked.
4. **Process launch.** The command is executed as a separate Python process. Its standard output is streamed to the bottom status bar, and the _Scripts_ panel stays locked until the process exits. Cancelling the run interrupts the process and aborts the pipeline.
5. **Reload on success.** When the process exits with code 0, GeoHammer reads the temporary file back and replaces the in-memory copy of the opened file with its contents, refreshing the chart, map and column list. If the exit code is non-zero, the temporary file is discarded and an error dialog with the last lines of output is shown.
6. **Cleanup.** The temporary file is deleted once its contents have been reloaded (or immediately, on failure).

As a result:

- If a script crashes, the file on disk is left untouched.
- A script cannot modify any file in the project other than the copy it was given.
- The changes that appear in the chart after a successful run are **not saved to disk automatically**. See [Saving the results](#saving-the-results).

Some scripts additionally write separate output files directly to disk: the distance / depth / weight estimation scripts write a _targets_ CSV, the MBES Patch Test route script writes a KML route, the RSS processing script writes a processed CSV. These files appear as soon as the script completes and are named after the opened file. They are not reverted by _Undo_, and an existing file with the same name is overwritten.

### Saving the results

How to keep the results of a script depends on the file type:

| File type | _"Save"_ | _"Save to..."_ |
| --- | --- | --- |
| CSV | Rewrites the file with the script results. | Writes the results to a new file. |
| GPR (SEG-Y, DZT), sonar (SVLOG), NMEA | Saves only the GeoHammer sidecar file (`<file name>.geohammer`) with marks, line structure and view settings. The data changed by the script **is not saved**. | Writes a new file with the script results. |

So after running a script that changes the data of a GPR, sonar or NMEA file, use _"Save to..."_ to keep the result.

### Input CSV files

Built-in scripts that read a CSV file require the **header on the first line**. A script stops with an error, and leaves the data unchanged, when the file starts with comment lines (`%` or `#`), with a line that is not the header (for example `Raw track data`), or has no header line at all. The column separator (comma, semicolon, tab, …) is detected from the file.

### Column names

Different templates name the same data differently: latitude may be `Latitude` in one CSV and `lat` in another. To let a script find the right column in any file, declare a `COLUMN_NAME` parameter with a `semantic` instead of a fixed column name. For each processed file GeoHammer passes the header of the column that has this role in the file's template:

```json
{
  "name": "latitude-column",
  "type": "COLUMN_NAME",
  "semantic": "Latitude"
}
```

For a template that maps latitude to `lat`, the script receives `--latitude-column lat`. With _"Apply to All"_, every file gets the header from its own template.

| `semantic` | Column |
| --- | --- |
| `Latitude` | Latitude |
| `Longitude` | Longitude |
| `Altitude` | Altitude |
| `Altitude AGL` | Altitude above ground level |
| `TMI` | Total magnetic intensity |
| `Line` | Survey line number |
| `Mark` | Marks |

When the file has no column with this role (always for GPR files), the script receives the `semantic` value itself, for example `Latitude`. That is also the default header to use when the script is run from the command line.

A parameter with `semantic` is hidden by default: GeoHammer fills it in and the user does not see it. Add `"visible": true` to show it as a column drop-down instead; the column with that role is then preselected, and the user can pick another one.

<br>

***

## Adding a new script

A custom script can be added to GeoHammer without rebuilding the application.

1. Place `my_script.py` in the `scripts/` folder next to GeoHammer. The script must accept the input file as its first argument and any other inputs as `--name value` or `--flag`, then write the result back to the same file path. A non-zero exit code (for example `sys.exit("Error: ...")`) marks the run as failed, and the message is shown in the error dialog.

   ```python
   # my_script.py
   import argparse
   import pandas as pd  # import every package you use: requirements are built from this file's imports only
   from script_utils import read_input_csv

   parser = argparse.ArgumentParser()
   parser.add_argument("file_path")
   parser.add_argument("--column", required=True)
   parser.add_argument("--threshold", type=float, required=True)
   parser.add_argument("--window", type=int, required=True)
   parser.add_argument("--algorithm", required=True)
   parser.add_argument("--clear-marks", action="store_true")
   parser.add_argument("--latitude-column", default="Latitude")
   args = parser.parse_args()

   # checks that the header is on the first line and detects the separator
   df, separator = read_input_csv(args.file_path)
   latitudes = df[args.latitude_column]
   # ... process df ...
   df.to_csv(args.file_path, sep=separator, index=False)
   ```

2. Create a matching `my_script.json` in the same folder. It tells GeoHammer how the script should appear in the interface:

   ```json
   {
     "filename": "my_script.py",
     "display_name": "My custom script",
     "parameters": [
       {
         "name": "column",
         "display_name": "Column name",
         "type": "COLUMN_NAME",
         "default_value": "TMI",
         "required": true
       },
       {
         "name": "threshold",
         "display_name": "Threshold (nT)",
         "type": "DOUBLE",
         "default_value": 5.0,
         "required": true
       },
       {
         "name": "window",
         "display_name": "Window size",
         "type": "INTEGER",
         "default_value": 10,
         "min": 2,
         "max": 500,
         "required": true
       },
       {
         "name": "algorithm",
         "display_name": "Algorithm",
         "type": "ENUM",
         "enum_values": ["MEDIAN", "MEAN", "INTERPOLATED"],
         "default_value": "MEDIAN",
         "required": true
       },
       {
         "name": "clear-marks",
         "display_name": "Override existing marks",
         "type": "BOOLEAN",
         "default_value": false,
         "required": false
       },
       {
         "name": "latitude-column",
         "type": "COLUMN_NAME",
         "semantic": "Latitude"
       }
     ],
     "templates": ["csv", "MagNIMBUS"]
   }
   ```

   The last parameter, `latitude-column`, is hidden: GeoHammer passes the latitude column of each processed file (see [Column names](#column-names)).

   The top-level fields of the metadata file are:

   | Field | Type | Required | Description |
   | --- | --- | --- | --- |
   | `filename` | string | yes | Name of the `.py` file in the same `scripts/` folder. Must match exactly, including the extension. |
   | `display_name` | string | yes | Text shown in the _"Select script"_ drop-down and as the title of the parameters block. |
   | `parameters` | array | yes | Ordered list of parameter definitions. The order here is the order used in the _Scripts_ panel. An empty array is allowed for scripts that take no options. |
   | `templates` | array of strings | yes | File templates the script applies to (for example `MagNIMBUS`, `MagDrone R3`, `Medusa`). Use `sgy` for SEG-Y files, or the wildcard `csv` to make the script available for **any CSV file** regardless of its specific template. The wildcard can be combined with template names (e.g. `["csv", "MagNIMBUS"]`). A script only appears in the drop-down when the opened file matches at least one of these entries. |
   | `operating_systems` | array of strings | no | Operating systems the script runs on: any of `win`, `mac`, `linux`. On other systems the script is hidden from the drop-down. When omitted or empty, the script is available on all systems. |

   Each entry in `parameters` is an object with the following fields:

   | Field | Type | Required | Description |
   | --- | --- | --- | --- |
   | `name` | string | yes | Command-line flag name. GeoHammer passes the value as `--<name> <value>` (or just `--<name>` for boolean flags), so this should match the argument name declared in the Python script. |
   | `display_name` | string | no (defaults to `name`) | Label shown next to the field in the _Scripts_ panel. Not needed for hidden parameters. |
   | `type` | enum | yes | One of `STRING`, `INTEGER`, `DOUBLE`, `BOOLEAN`, `FILE_PATH`, `FOLDER_PATH`, `COLUMN_NAME`, `ENUM`, `LINE_INDEX`, `ORIGINAL_PATH`. Controls which UI control is rendered (text field, numeric field, check box, file / folder picker, column drop-down, fixed-list drop-down, or line spinner) and how the value is validated. See [Script parameters](#script-parameters). |
   | `default_value` | same type as `type` | no | Initial value shown the first time the script is opened. Subsequent runs pre-fill the field with the last value you used instead. For `ENUM` parameters, the value must be one of `enum_values`; if it is missing or unknown, the first entry in `enum_values` is used as the default. Ignored for `LINE_INDEX`, whose value always comes from the spinner. Not allowed together with `semantic`. A hidden parameter without `semantic` always receives its `default_value`. |
   | `required` | boolean | no (defaults to `false`) | When `true`, the field label is suffixed with `*` and _"Apply"_ stays disabled until the field has a value. |
   | `enum_values` | array of strings | required for `ENUM` | List of allowed string options for an `ENUM` parameter. Rendered as a drop-down in the _Scripts_ panel. The selected value is passed to the script as `--<name> <value>`. Ignored for non-`ENUM` types. |
   | `semantic` | string | no | Only for `COLUMN_NAME`. The role of the column: one of `Latitude`, `Longitude`, `Altitude`, `Altitude AGL`, `TMI`, `Line`, `Mark`. GeoHammer passes the header of the column with this role in each processed file. See [Column names](#column-names). |
   | `visible` | boolean | no | Whether the parameter is shown in the _Scripts_ panel. Defaults to `false` for parameters with `semantic` and for `ORIGINAL_PATH`, and to `true` for all others. `ORIGINAL_PATH` cannot be visible. A hidden parameter that is `required` and has no `semantic` must have a `default_value`. |
   | `min` | number | no | Lower bound for `INTEGER` and `DOUBLE` parameters. When set, _"Apply"_ rejects values below this bound with an error message. The allowed range is shown as a hint next to the field. |
   | `max` | number | no | Upper bound for `INTEGER` and `DOUBLE` parameters. When set, _"Apply"_ rejects values above this bound with an error message. The allowed range is shown as a hint next to the field. |

3. Open a file of the template listed in the metadata — the new script appears in the drop-down and is ready to use. A restart of GeoHammer is not required. If the `.json` file has an error, the script does not appear in the list; the reason is written to the GeoHammer log.

_Tip:_ Shared helpers live in `script_utils.py` in the same folder and can be imported from any script: `read_input_csv` reads the input CSV with the header check described in [Input CSV files](#input-csv-files), `detect_separator` returns the column separator of a file.

<br>

***

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| _"Python executable not found"_ | Open _Settings_ and make sure _Python Executor Path_ points to a valid Python interpreter. |
| _"Python version ... is not supported"_ | Scripts need Python 3.8 or newer. Install a newer Python and select it in _Settings → Python Executor Path_. |
| Script fails with `ModuleNotFoundError` | The required library is missing from the selected Python environment. Re-run the script (GeoHammer will try to install again) or install the library manually with `python -m pip install <package>`. |
| The _Scripts_ drop-down is empty | The opened file has no matching template. Open a file of a supported sensor, or add the template to the script's `.json`. |
| Script exits with an error | The error dialog shows the last lines of the script output, which usually point at the cause. The full log is visible in the bottom status bar while the script is running. |
| _"... the header must be on the first line"_ | The CSV file starts with comment lines or other lines before the header, or has no header. See [Input CSV files](#input-csv-files). |
| _"... is not supported on this operating system"_ | The script declares `operating_systems` that do not include the current system. |
| The script results are gone after reopening a GPR, SVLOG or NMEA file | _"Save"_ stores only marks and view settings for these files. Use _"Save to..."_, see [Saving the results](#saving-the-results). |
| A new script does not appear in the drop-down | Make sure `my_script.py` and `my_script.json` live in the same `scripts/` folder, the `filename` in the JSON matches the `.py` file name, and the current file's template is listed under `templates`. A `.json` file with an error is skipped; the GeoHammer log names the file and the problem. |
