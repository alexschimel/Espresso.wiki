(**WRITING IN PROGRESS**)

# 1. Introduction
## 1.1. Formats supported
## 1.2. Memory/speed limitations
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
