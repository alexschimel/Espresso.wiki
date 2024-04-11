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

## 6.1. `Data processing` options and parameters

This section contains all data processing options and parameters, **except** vertical echo-integration. Mostly, this is the place to adjust the water-column data level and mask unwanted parts of the data.

![image](https://github.com/alexschimel/Espresso/assets/8197102/8fb75f66-784b-4ce4-beb5-fe650126eeed)

---

![image](https://github.com/alexschimel/Espresso/assets/8197102/7e5384bc-28d1-4518-ae54-7679801bed2f)  will apply a light median filter to the bottom detect in each ping.

![image](https://github.com/alexschimel/Espresso/assets/8197102/bd9ed15a-56db-488c-b1eb-9714000fa94e)

Notes:
* It is useful to have a smooth bottom detect before masking or gridding data relative to the bottom detect. 

---

![image](https://github.com/alexschimel/Espresso/assets/8197102/1d31ad82-230e-4c94-a070-880e9d542db2)  will grid bathymetry and backscatter data at the specified resolution in meters (Min: `0.1`. Max: `500`). 

![image](https://github.com/alexschimel/Espresso/assets/8197102/fc5ade7f-17c9-47b8-ba22-5fd8abb12eca)

Notes:
* To display the gridded bathymetry and backscatter after the processing was exectued, select the appropriate `Variable` in the `Display` tab, `Map` section. 

---

![image](https://github.com/alexschimel/Espresso/assets/8197102/12b52f5d-4b15-4c91-abe4-3e9d18edb348)  will mask (remove) data as per the parameters in _italics_ in this section.

---

![image](https://github.com/alexschimel/Espresso/assets/8197102/29165da9-cb27-4d8e-b972-4f22a69fec51)  will mask data from outer beams beyond the specified angle in degrees (Min: `5`. Max: `Inf`). Set to `Inf` to ignore this processing option.

![image](https://github.com/alexschimel/Espresso/assets/8197102/934e5d3c-ea61-4bbe-aa96-d78802161c8a)

Notes:
* This is useful to remove noisy outer beams.

---

![image](https://github.com/alexschimel/Espresso/assets/8197102/38e7c4f8-fdb3-41f6-8b42-8a9822255f10)  will mask the data closest to sonar within the specified range in m (Min: `0`. Max: `Inf`). Set to `0` to ignore this processing option. 

![image](https://github.com/alexschimel/Espresso/assets/8197102/84ac0b75-b0f5-41c8-bef4-eff11d8d9dff)

Notes:
* This is useful to remove near-surface bubbles noise.

---

![image](https://github.com/alexschimel/Espresso/assets/8197102/875f898c-86a0-4b53-ab12-b3873207acc2)  will mask data within a specified height in meters above the estimated footprint of the bottom echo (Min: `-Inf`. Max: `Inf`). Set to `-Inf` to ignore this processing option.

![image](https://github.com/alexschimel/Espresso/assets/8197102/a75bf90c-b2c4-4b86-9869-e23e80cf9e64)

Notes:
* Set to `0` to mask exactly the estimated footprint of the bottom echo (and the data below it). 
* Set to some positive value to start the mask ABOVE the estimated footprint of the bottom echo. This is useful when the estimated footprint of the bottom echo is not accurate and some of the highly energetic bottom echo still shows with the default value of `0`.
* It is technically possible to set to some negative value to start the mask BELOW the estimated footprint of the bottom echo.

---

![image](https://github.com/alexschimel/Espresso/assets/8197102/836db53f-96dd-4471-84ab-57f556044b43)  will remove "bad pings", that is, pings with a percentage of invalid soundings in excess of the specified percentage (Min: `0`. Max: `100`). Set to `100` to ignore this processing option.

Notes:
* Set a high value (closer to `100`) for a **light** filtering that only removes the worst pings with a large proportion of invalid soundings.
* Set a low value (closer to `0`) for an **aggressive** filtering that removes pings with even just a small proportion of invalid soundings. Note that it is frequent for outer beams to have some invalid soundings, so you if you set a value too low, you could run the risk of removing all pings. 

---

![image](https://github.com/alexschimel/Espresso/assets/8197102/c596e533-0ba1-4afd-ba1d-14661f77f6ff)  will remove data beyond the "minimum slant range" (that is, the range of the closest bottom detect).

![image](https://github.com/alexschimel/Espresso/assets/8197102/0f19ea45-8911-45e9-b9bb-58b337e194b0)

Notes:
* This is useful as the minimum slant range is the range at which the noisiest part of the water-column data starts.


---

![image](https://github.com/alexschimel/Espresso/assets/8197102/4d546a03-6d84-42be-b53a-9289b0e3aafd)  will apply radiometric corrections to the dB level. Set the desired output to volume backscattering (Sv), surface backscattering (Sa), or Target Strength (TS).

![image](https://github.com/alexschimel/Espresso/assets/8197102/fc9f28e7-2afb-462f-9057-aa3812c35253)

Notes:
* Radiometric correction is only has good as the calibration of the level in the raw data files. If the raw data are not calibrated, the absolute levels calculated here will have an offset compared to the expected output.
* Radiometric corrections can modify significantly the dB level to the point that all data is outside the current colormaps. To adjust the colormap, set the desired min and max values for `Col. scale (dB)` in the `Display` tab, sections `Map` (for the data displayed in the `Map` view) and `Water Column` (for the data displayed in the `WC` view and `Stacked WC` view).

---

![image](https://github.com/alexschimel/Espresso/assets/8197102/0231db0c-58df-49cd-9319-97bfa18afa42)  will apply the "Slant Range Signal Normalization" algorithm to filter sidelobe artifacts.

![image](https://github.com/alexschimel/Espresso/assets/8197102/8d72d441-a2df-43fe-9373-467412872fd0)

Notes:
* The "Slant Range Signal Normalization" algorithm is described in [this research article](https://doi.org/10.3390/rs12091371).
* This filter can modify significantly the dB level. To adjust the colormap, set the desired min and max values for `Col. scale (dB)` in the `Display` tab, sections `Map` (for the data displayed in the `Map` view) and `Water Column` (for the data displayed in the `WC` view and `Stacked WC` view).

## 6.2. `Water-column Gridding` options and parameters

This section contains the options and parameters for vertical echo-integration.

![image](https://github.com/alexschimel/Espresso/assets/8197102/2cc608ee-d010-4e91-8601-a82bea04b38f)

---

![image](https://github.com/alexschimel/Espresso/assets/8197102/6b2af040-7ccd-4dff-bb2e-a18f043fc683)

---

![image](https://github.com/alexschimel/Espresso/assets/8197102/cc054e7c-fe94-4f96-9ea9-b3ed991af3e6)

---

![image](https://github.com/alexschimel/Espresso/assets/8197102/dd9e5145-2db3-4370-83e6-7b6e8c7ad251)

---

![image](https://github.com/alexschimel/Espresso/assets/8197102/75b53675-723d-417b-83cf-2d3b40775ba1)

---

![image](https://github.com/alexschimel/Espresso/assets/8197102/8ca978a1-40d7-4434-a260-e028a9420db9)

---

![image](https://github.com/alexschimel/Espresso/assets/8197102/35d20785-b838-4007-b2d5-11e23b775b21)

---

![image](https://github.com/alexschimel/Espresso/assets/8197102/bf278991-bf69-490b-8ef0-d29c3f7bc8d8)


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
