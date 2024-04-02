(**WRITING IN PROGRESS**)

# 1. Introduction
## 1.1. Formats supported

* Kongsberg .all and .wcd pairs (must be in the same folder)
* Kongsberg .kmall and .kmwcd pairs (must be in the same folder)
* Teledyne-Reson .s7k

## 1.2. Memory/speed limitations

To use _Espresso_, you need to first convert the raw data files, and then load those converted files in the software.

Converted files are saved on your drive, in the same location as your raw data, in a `Coffee_files` folder. There is one subfolder per converted file (or per pair of files). You are only limited by your drive capacity here. This may take a lot of space eventually if you convert a lot of data, but you can simply delete the `Coffee_files` folder whenever you need. Or you can delete the individual subfolders for each file you don't want to keep.

Loading converted files in the software takes up space in your system's live memory, so you will be limited by your machine’s RAM capacity about how many files you can load at a time.

Conversion takes much longer than loading, so you may find it useful to just convert everything first, when you are not using the software, and then later load whichever files you want to look at.

Last note: as new features are developped for _CoFFee_ and _Espresso_, the format of the converted data (`fData`) may be changed. If there is no more backward compatibility between a new version of _Espresso_ and old converted data, _Espresso_ will no longer recognize converted files as "converted" and you will need to re-convert them.

## 1.3. User folder
# 2. Display organization
## 2.1. Console
## 2.2. Main window
# 3. Menu
# 3.1. `About` menu
# 4. `Data files` tab
# 5. `Loaded lines` tab
# 6. `Data processing` tab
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
