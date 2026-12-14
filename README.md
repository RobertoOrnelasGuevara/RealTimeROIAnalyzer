# Real-Time ROI Analyzer

**A Fiji/ImageJ plugin for real-time fluorescence analysis of multiple Regions of Interest (ROIs) in time-lapse image stacks.**

## Overview

Real-Time ROI Analyzer calculates the mean fluorescence intensity within multiple user-defined ROIs across all frames of an image stack. The fluorescence time series are displayed in a separate window and can be exported as a CSV file.

The plugin automatically detects changes in ROI position and size, allowing fluorescence traces to be updated interactively during image analysis.

## Features

- **Multiple ROI analysis:** Analyze several ROIs simultaneously.
- **Real-time visualization:** Display fluorescence traces for each ROI in a separate window.
- **Color-coded traces:** Each ROI is represented by a different color and identified by its name in the legend.
- **Automatic ROI updates:** Detect changes in ROI geometry approximately every 300 ms.
- **Manual refresh:** Update the analysis using the `Refresh ROIs / traces` button.
- **CSV export:** Export fluorescence measurements for further analysis.
- **Customizable time axis:** Define the acquisition interval to display fluorescence traces as a function of time.

## Requirements and data format

- Fiji for Windows (64-bit), with its `jars` and `plugins` directories.
- A Java JDK. The installer automatically searches for the Java compiler included in the Fiji distribution.
- A single-channel image stack (C=1) containing at least two slices.
- ROIs must be added to the ROI Manager before launching the plugin.

**Important:** Each slice of the image stack is interpreted as one time point. The plugin does not distinguish between Z and T dimensions. Therefore, it should only be used with time-lapse stacks, not conventional Z-stacks. Multi-channel hyperstacks are not supported; select or split a single channel before analysis.

## Installation (Windows)

1. Download and unzip `RealTimeROIAnalyzer_Fiji_v3.zip`. Keep the internal folder structure unchanged.
2. Locate your Fiji installation. The correct folder is `Fiji.app`, containing the `jars` and `plugins` directories.
3. Open the extracted `RealTimeROIAnalyzer_Fiji_v3` folder.
4. Double-click `build.bat`.
5. When prompted, paste the full path to your `Fiji.app` folder and press Enter.

   For example:

   `C:\Users\YourName\Downloads\Fiji.app`

6. The script will compile the Java source code and install the plugin in:

   `Fiji.app\plugins\RealTimeROIAnalyzer_.jar`

7. Once the script displays `SUCCESS: Plugin installed at:`, close Fiji completely and restart it.

The plugin will then be available under:

`Plugins > Real-Time ROI Analyzer`

### Alternative: Installation using Command Prompt

Alternatively, open Command Prompt in the folder containing `build.bat` and run:

```bat
build.bat "C:\Users\YourName\Downloads\Fiji.app"
```

Replace the example path with the actual location of your Fiji installation. Do not use the path to the extracted plugin source folder.

## How to use

1. Open a single-channel TIFF time-lapse stack in Fiji.
2. Draw an ROI using the selection tools.
3. Press `T` to add the ROI to the ROI Manager.
4. Repeat for each additional ROI.
5. Select `Plugins > Real-Time ROI Analyzer`.
6. Enter the pixel size (µm/pixel) and acquisition interval (s).
7. The plugin will calculate and display the fluorescence time series for each ROI.
8. Move or resize ROIs to update the fluorescence traces automatically. The plugin checks for changes approximately every 300 ms. If an update is not detected, use the `Refresh ROIs / traces` button.
9. Click `Export CSV` to save the measurements.

## Output

The exported CSV file contains:

- Frame number.
- Time (seconds).
- Mean fluorescence intensity for each ROI.

The resulting data can be imported into spreadsheet software or statistical analysis tools for further processing.

## Additional information

- **ROI updates:** Automatic updates rely on the ROI Manager's `Update` command. Depending on the Fiji version and how an ROI is edited, the manual refresh button may occasionally be needed.
- **Processing time:** Fluorescence measurements are recalculated across all frames and ROIs whenever an update is triggered. Processing time therefore depends on the stack size and number of ROIs. Wait until the status displays `Ready` before making another edit.

## Author

Roberto Ornelas Guevara
