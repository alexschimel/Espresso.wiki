(**WRITING IN PROGRESS**)

# Introduction

This quick-start guide presents a standard workflow for _Espresso_, using the main tools in the order they are supposed to be used. 

For more information and additional features, see the [User Guide](https://github.com/alexschimel/Espresso/wiki/User-Guide).

The standard workflow is:
1. Choose folder of raw data files
2. Convert files
3. Load converted files
4. Process lines

# Standard workflow

## 1. Choose folder of raw data files

Choose the folder containing the raw data files you want to import by clicking on the folder buttton in the top-left of the `Data files` tab.

![image](https://github.com/alexschimel/Espresso/assets/8197102/fa8024f8-5540-4557-aa8b-ad2903e33c6a)

The supported files in the folder get listed below. The normal-font light gray indicates files that have not been converted yet.

![image](https://github.com/alexschimel/Espresso/assets/8197102/73fa9d96-b585-43e7-a834-a9761d87301e)

## 2. Convert files

Choose the raw data files to convert using the mouse's left click. The selected files are displayed in blue. You can use Ctrl-clik and Shift-click to select multiple files. 

Then click on the `Convert` button to convert the selected files.

![image](https://github.com/alexschimel/Espresso/assets/8197102/8b4fba70-3b24-471a-8eb4-9a1392684931)

You can follow the progress of the conversion process on the accompanying console. In a general manner, you can follow the progress of any process in the accompanying console.

![image](https://github.com/alexschimel/Espresso/assets/8197102/4e1d9f9b-d7ff-4382-9aed-06c1b9bd9ed7)

When the conversion is complete, the converted files now show in the list in bold-font black.

![image](https://github.com/alexschimel/Espresso/assets/8197102/cdb01b7d-2768-42cd-a525-0c1a0ba42235)

## 3. Load converted files

Choose the converted files to load using the mouse's left click. The selected files are displayed in blue. You can use Ctrl-clik and Shift-click to select multiple files. 

Then click on the `Load` button to load the selected files.

![image](https://github.com/alexschimel/Espresso/assets/8197102/daeeec52-84ac-4a32-b01f-7588945bc4b8)

When the loading is complete, the loaded files now show in the list in bold-font green. 

The loaded lines are displayed on the `Map view` on the right with:
* The vessel navigation (in light black).
* The start (circle) and end of line (square).
* The bottom detections for the currently selected ping (bold black).
* The range of pings and beams currently selected for water-column stacking (green polygon).

The `WC` tab in the bottom-left was also updated to show the original water-column data (colours) and the bottom detection (in black) for the selected ping.

The `Stacked WC` tab in the bottom-left was also updated to show the stacked original water-column data (colours) and the currently selected ping (vertical dotted black line).

The `Metadata` panel at the bottom shows:
* The coordinates (in WGS 84) of the mouse pointer.
* The name of the line currently selected.
* The UTM projection for the map.
* The time of the closest ping to the mouse pointer in the line selected.
 
![image](https://github.com/alexschimel/Espresso/assets/8197102/9b95b4e5-a8f9-4ea0-8ae0-6f4d664301ce)

## 4. Process lines

In the `Data processing` tab, select the desired options and set the desired parameters to process the data. Then click on the `Process lines` button to start the processing.

![image](https://github.com/alexschimel/Espresso/assets/8197102/df2336d7-811e-4e12-8750-2f0874493c85)

When the processing is complete, the gridded data is displayed in the `Map View` on the right. You may need to adjust the `Col. scale (dB)` values in the `Map` panel of the `Display` tab for the data to show.

The `WC` and `Stacked WC` views in the bottom-left were also updated to show the processed water-column data. You may need to adjust the `Col. scale (dB)` values in the `Water Column` panel of the `Display` tab for the data to show.

![image](https://github.com/alexschimel/Espresso/assets/8197102/31513303-e9d8-49a2-ae60-1a9a49883849)
