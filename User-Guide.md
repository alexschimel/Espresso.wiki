(**WRITING IN PROGRESS**)

# 1. Introduction
## 1.1. Formats supported

* Kongsberg .all and .wcd pairs (must be in the same folder)
* Kongsberg .kmall and .kmwcd pairs (must be in the same folder)
* Teledyne-Reson .s7k

## 1.2. Memory/speed limitations

To use _Espresso_, you need to first convert the raw data files, and then load those converted files in the software.

Converted files are saved on your drive, in the same location as your raw data, in a `Coffee_files` folder. There is one subfolder per converted file (or per pair of files). You are only limited by your drive capacity here. This may take a lot of space eventually if you convert a lot of data, but you can simply delete the `Coffee_files` folder whenever you need. Or you can delete the individual subfolders for each file you don't want to keep.

Loading converted files in the software takes up space in your system's live memory, so you will be limited by your machine’s RAM capacity about how many files you can load at a time. If you overload the memory, the software will crash.

Conversion takes much longer than loading, so you may find it useful to just convert everything first, when you are not using the software, and then later load whichever files you want to look at.

Last note: as new features are developped for _CoFFee_ and _Espresso_, the format of the converted data (`fData`) may be changed. If there is no more backward compatibility between a new version of _Espresso_ and old converted data, _Espresso_ will no longer recognize converted files as "converted" and you will need to re-convert them.

## 1.3. User folder
# 2. Display organization
## 2.1. Console
## 2.2. Main window
# 3. Menu
# 3.1. `About` menu
# 4. `Data files` tab

The main purpose of the `Data files` tab is to convert raw data files and load them in the software.

![image](https://github.com/alexschimel/Espresso/assets/8197102/3e64ff84-b1c4-4bcc-8245-3cb4fd0ba5c8)

Click on the Folder button in the top-left to select a folder of raw data. The supported raw data files contained in this folder are then listed in the table below. Alternatively, you can manually edit the folder path at the top and press Enter.

Note that folder listing is not recursive, aka the sub-folders are not explored for raw data.

In the list of files:
* Files in  $\textcolor{gray}{\textsf{normal gray}}$ are not converted yet
* Files in **$\textcolor{black}{\textsf{bold black}}$** are converted but not loaded
* Files in **$\textcolor{green}{\textsf{bold green}}$** are converted and loaded

Select files with the mouse's left button. You can use Ctrl-click and Shift-click to select multiples files. Selected files show in blue. 

Click on the `Convert` button to convert selected files that are not converted yet (i.e. showing in gray). Files already converted will be ignored.

Click on the `Re-Convert` button to convert selected files that are not converted yet (i.e. showing in gray) and reconvert selected files that are already converted (i.e. showing in black).

Click on the `Load` button to load selected converted files (i.e. showing in black). Files not already converted (i.e showing in gray) and files already loaded (i.e. showing in green) will be ignored.

Click on the `Convert, Load & Process` button to convert, load and process selected files. This is a one-click solution to allow overnight operation on large amounts of data. Make sure you set your processing options and parameters as desired before clicking on this button.

# 5. `Loaded lines` tab

The `Loaded lines` tab shows all lines that are currently loaded. From this tab, you can select a line for examination, display/undisplay the lines in the `Map` view, or unload lines.

![image](https://github.com/alexschimel/Espresso/assets/8197102/48dd870d-d0d5-493c-859d-d1ec15f1a82a)

## 5.1. Select a line for examination

Left-click on a line in the list to select this line in the `Map` view. The `WC` and `Stacked WC` views will be updated to show data from this selected line. The selected line is highlighted in blue.

![image](https://github.com/alexschimel/Espresso/assets/8197102/5f91e566-0500-4954-9057-b9ce5b577c80)

## 5.2. Display/undisplay lines

Each line in the list can be set to either "display" or "do not display". This status is indicated by the `Disp` checkbox to the right of the line name.

A non-displayed line has the following characteristics in the `Map` view:
* Its navigation line is greyed out.
* If processed, its gridded data (echo-integrated water-column data, or bathymetry/backscatter data) does not show.
* It is not selectable by clicking on their navigation line (but is still selectable from this tab).

In addition, any processing only applies to displayed lines.

When a line is newly loaded, it is automatically set to be displayed. You can then check/uncheck the `Disp` checkbox of lines you wish to display or not display. 

You can use the mouse's right-click on the list to bring up additional options to modify the lines display status:
* `Display All` 
* `Display None`
* `Inverse Display` (display the currently non-displayed lines, and undisplay the currently displayed lines)

![image](https://github.com/alexschimel/Espresso/assets/8197102/a4c4a03d-1554-4a94-af8b-659e632f5181)

## 5.3. Unload lines

To unload one or several lines, set their status to "Display", right-click on the list, and choose `Unload Displayed Lines`.

## 5.4. Other

You can highlight one or several lines with the mouse's left-click, then righ-click and choose `Zoom to Highlighted lines` to zoom the `Map` view to those lines.

![image](https://github.com/alexschimel/Espresso/assets/8197102/d5bf970b-12b9-47f9-b5b9-8d0afb20493b)

# 6. `Data processing` tab

The `Data processing` tab allows processing the data for the lines currently loaded and [displayed](#52-displayundisplay-lines). Just select the desired processing options and set the processing parameters, then press the `Process lines` button to execute the desired processing.

Processing options are organized into two sections, `Data processing` and `Water-column Gridding`. Check/uncheck the box at the top of either section to include/ignore that entire section when executing the processing.

You can get help about any processing option or parameter by hovering the mouse pointer over the desired option text or parameter field.

![image](https://github.com/alexschimel/Espresso/assets/8197102/3a401c85-29dc-46f5-8dd3-becb8d0e21e6)

# 6.1. `Data processing` options and parameters

| Option/Parameter | Description | Effect |
| --- | --- | --- |
| ![image](https://github.com/alexschimel/Espresso/assets/8197102/81fd7d89-ff6e-43fd-ac4c-82b3f0e27983) | Applies light median filter to the bottom detect in each ping. | ![image](https://github.com/alexschimel/Espresso/assets/8197102/6192be94-eaeb-4265-92a7-067c7cfec494) |
| ![image](https://github.com/alexschimel/Espresso/assets/8197102/28aaeb1b-b558-4ff4-8515-ec355c6762ac) | Grid bathymetry and backscatter data at specified resolution in m. Min: `0.1`. Max: `500`). | IMAGE |
| ![image](https://github.com/alexschimel/Espresso/assets/8197102/82a86948-bdbb-4eb7-82bf-984143c39359) | Mask (remove) data as per parameters in this section. | IMAGE |
| ![image](https://github.com/alexschimel/Espresso/assets/8197102/d971e1e8-6d88-47b2-92ad-699f582a6894) | Mask data from outer beams beyond specified angle in degrees. Set to `Inf` to conserve all data. Min: `5`. Max: `Inf`. | IMAGE |
| ![image](https://github.com/alexschimel/Espresso/assets/8197102/78349144-b923-4701-8139-ee4394467602) | Mask data closest to sonar within specified range in m. Set to `0` to conserve all data. Min: `0`. Max: `Inf`. | IMAGE |
| ![image](https://github.com/alexschimel/Espresso/assets/8197102/c3c6d796-c8d1-4951-98d1-e6fe1caafd1b) | Mask data within a specified range above the estimated bottom echo. Set to `0` to mask exactly the bottom echo and the data below it. Set to a positive value to mask data ABOVE the bottom echo (Max `+Inf`: will mask ALL data). Set to a negative value to mask data BELOW the bottom echo (Min `-Inf`: will CONSERVE all data).  | IMAGE |
| ![image](https://github.com/alexschimel/Espresso/assets/8197102/2ac9c30c-5421-4b80-b6f3-929f6b43e273) | Removes pings presenting bad bottom detect in excess of indicated percentage. Low value: aggressively removing pings if has few bad bottom detect (Min: `0`). High value: only removing pings if most bottom detects failed (Max: `100`). | IMAGE |
| ![image](https://github.com/alexschimel/Espresso/assets/8197102/6895472b-feeb-467b-8e47-616918147f23) | Removes data beyond range of closest bottom detect return. | IMAGE |
| ![image](https://github.com/alexschimel/Espresso/assets/8197102/caf98f07-724b-4fa0-9701-a0af5619c616) | Applies radiometric (dB level) correction. | IMAGE |
| ![image](https://github.com/alexschimel/Espresso/assets/8197102/d9ce73b7-e763-4689-8ea9-45401f9a1c49) | Applies sidelobe artifact filtering algorithm. | IMAGE |

# 7. `Display` tab
# 8. `Mosaicking` tab
# 9. `Map` view
## 9.1. Data displayed

The loaded lines are displayed on the `Map` view with:
* The vessel navigation (in light black).
* The start (circle) and end of line (square).
* The bottom detections for the currently selected ping (bold black).
* The range of pings and beams currently selected for water-column stacking (green polygon).

## 9.2. Interaction modes
# 10. `WC` view

The `WC` views shows data for the selected ping in the `Map` view. Data showed are:
* The original or processed water-column data (whichever is selected in the `Display` tab, `Water Column` panel, `Data` drop-down menu) as seen "looking forward" (i.e. port data on the left, starboard data on the right).
* The corresponding bottom detection (black dots).
* The location of the mouse pointer when released on the `Map` view (vertical dotted black line).
* Features (to complete) 

# 11. `Stacked WC` view

The `Stacked WC` views shows data for the selected stack in the `Map` view. Data showed are:
* The original or processed water-column data (whichever is selected in the `Display` tab, `Water Column` panel, `Data` drop-down menu), stacked in Depth or Range (whichever is selected in the `Display` tab, `Water Column` panel, `Stack` drop-down menu).
* The location of the selected ping (vertical dotted black line). 
* Features (to complete) 

# 12. `Feature List` tab
# 13. Bottom panel

The bottom panel shows:
* The coordinates (in WGS 84) of the mouse pointer.
* The name of the line currently selected.
* The UTM projection for the map.
* The time of the closest ping to the mouse pointer in the line selected.
