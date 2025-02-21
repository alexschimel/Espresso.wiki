(**WRITING IN PROGRESS**)

# 1. Introduction
## 1.1. Formats supported

_Espresso_ supports the following **Multibeam Sonar** data formats:

* Kongsberg .all/.wcd format
* Kongsberg .kmall/.kmwcd format
* Teledyne-Reson .s7k format

Note: _Espresso_ does NOT support data from any other sonar types, such as single-beam sonar, split-beam sonar (SIMRAD ES60, EK80, etc.), or sidescan sonar (Klein, StarFish, etc.). For single-beam and split-beam sonar data, you may try the free and open-source software ESP3, available at [this link](https://sourceforge.net/projects/esp3/).

## 1.2. Support of Kongsberg's paired data format

Kongsberg data is recorded in an .all (or .kmall) file, with water-column datagrams usually being recorded in a corresponding .wcd (or .kmwcd) file. Ideally, provide the full pair of files. They must be in the same folder for _Espresso_ to pair them. _Espresso_ may be able to work with just the .all file (in case it also contains the WCD datagrams, otherwise it will still work to display and grid the bathymetry and maybe the backscatter data), or just with the .wcd file (in case it contains all necessary datagrams).

## 1.3. Public data

If you do not have data available, find some available:
* On open-data repositories. For example, a Kongsberg EM 2040C dataset acquired over an artificial patch of kelp is available at [this link](https://www.seanoe.org/data/00614/72579/). This is the data that was used in [this research article](https://doi.org/10.3390/rs12091371).
* NGU may offer upon request a Kongsberg EM 710 dataset with gas flares. Contact shyam.chand@ngu.no for information and request.
* Sonar manufacturers may gladly offer you to download test data.

## 1.4. Memory/speed limitations

To use _Espresso_, you need to first convert the raw data files, and then load those converted files in the software.

Converted files are saved on your drive, in the same location as your raw data, in a `Coffee_files` folder. There is one subfolder per converted file (or per pair of files). You are only limited by your drive capacity here. This may take a lot of space eventually if you convert a lot of data, but you can simply delete the `Coffee_files` folder whenever you need. Or you can delete the individual subfolders for each file you don't want to keep.

Loading converted files in the software takes up space in your system's live memory, so you will be limited by your machine’s RAM capacity about how many files you can load at a time. If you overload the memory, the software will crash.

Conversion takes much longer than loading, so you may find it useful to just convert everything first, when you are not using the software, and then later load whichever files you want to look at.

Last note: as new features are developed for _CoFFee_ and _Espresso_, the format of the converted data (`fData`) may be changed. If there is no more backward compatibility between a new version of _Espresso_ and old converted data, _Espresso_ will no longer recognize converted files as "converted" and you will need to re-convert them.

## 1.5. User folder

# 2. Display organization
## 2.1. Console

![image](https://github.com/alexschimel/Espresso/assets/8197102/2e716d36-1468-420f-b9f2-29a0faa233e6)

## 2.2. Main window

![image](https://github.com/user-attachments/assets/5a3047db-dd73-4533-a135-35c3a496aa02)

# 3. Menu

![image](https://github.com/user-attachments/assets/c33a9942-0fa5-4b03-b44f-13d9524e3e81)

# 3.1. `Tools` menu

The `Tools` menu allows access to additional data processing tools that do not require an interface, such as batch processing

![image](https://github.com/user-attachments/assets/bcfe29b7-c90d-4068-bdb8-5ebafbffc6ff)

# 3.1.1. `Batch stacked WC export` tool 

The `Batch stacked WC export` tool creates and saves screenshots of stacked WC views for an entire folder of raw data. This allows generating views of the contents of a dataset outside of _Espresso_ for initial exploration. [Video tutorial here](https://youtu.be/59va0ktB_g4?si=nw8PLYPgxBbItlju).

![image](https://github.com/user-attachments/assets/ab6d9437-0ad9-498e-9345-daa27acd00f0)

For each compatible raw data file in the folder specified in the `Data files` tab, the `Batch stacked WC export` tool will:
1. Convert the raw data (if necessary) and load the converted data,
2. Process it according to the parameters set in the `Data processing` tab, 
3. Stack the WCD according to the parameters set in the `Water Column` panel of the `Display` tab for the first block of pings,
4. Display the stacked WCD view in a larger window, take a screenshot and save it on the drive as a png file,
5. Repeat the process for all blocks of pings in the file

Crucially, the tool uses the parameters currently set in _Espresso_, rather than allowing the user to modify them in the tool window itself. This is because you should first find suitable parameters for a dataset by looking at their effect on one file in _Espresso_. The tool window then lists the set parameters for a last check before proceeding.

![image](https://github.com/user-attachments/assets/2d3af71d-2feb-4054-b089-869001219459)

By default, if the files were not converted before running the tool, the tool will delete the converted files it had to produce. This is to avoid building up converted data on the hard-drive. In the tool window, check the box to override this default behavior and keep the converted files instead.

# 3.2. `About` menu

![image](https://github.com/alexschimel/Espresso/assets/8197102/ac350804-857e-4419-bd34-9f1886c714e8)

# 4. `Data files` tab

The main purpose of the `Data files` tab is to convert raw data files and load them in the software.

![image](https://github.com/alexschimel/Espresso/assets/8197102/3e64ff84-b1c4-4bcc-8245-3cb4fd0ba5c8)

## 4.1. Usage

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

## 4.2. About conversion

Native multibeam data are encoded in proprietary (usually, binary) formats, which the manufacturer usually describes in a versioned document. _Espresso_ uses [_CoFFee_](https://github.com/alexschimel/CoFFee) functions to convert these original data into its own, MATLAB-friendly format, called `fData`. You can find more information about how the conversion works, how it is implemented, and what is the `fData` format in the section "1. Converting raw data" of [the _CoFFee_ wiki](https://github.com/alexschimel/CoFFee/wiki). 

If you want even more information on conversion, you can look at the code of the relevant _CoFFee_ functions. All conversion code in _CoFFee_ is in [this folder](https://github.com/alexschimel/CoFFee/tree/master/read_data_files).

Converted files are saved on your drive, in the same location as your raw data, in a `Coffee_files` folder. There is one subfolder per converted file (or per pair of files). This may take a lot of space eventually if you convert a lot of data, but you can simply delete the `Coffee_files` folder whenever you need. Or you can delete the individual subfolders for each file you don't want to keep.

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

The `Data processing` tab allows processing and gridding the water-column data in the lines currently loaded and displayed.

_Data Processing_ and _Water-column Gridding_ are distinct processing steps:

1. Starting from the **original** water-column data, _Data Processing_ is a sequence of processing steps to prepare the data before gridding:

    1. **Masking**: Removing water-column data from further processing.
    2. **Radiometric correction**: Adjusting the water-column data level.
    3. **Sidelobe artefacts filtering**: Filtering the water-column data level to attenuate noise and artefacts.

The result of this sequence is the **processed** water-column data.

2. Starting from the **processed** water-column data, _Water-column Gridding_ is a single processing step to select parts of the data and average it into one or several grids.

![image](https://github.com/alexschimel/Espresso/assets/8197102/2bda6fd8-4459-4736-a5da-773753952823)

The parameters for this 2-step processing sequence are defined in the `Data processing` tab. Just select the desired processing options and set the processing parameters, then press the `Process lines` button to execute the desired processing with the desired parameters on all lines currently loaded and displayed.

![image](https://github.com/alexschimel/Espresso/assets/8197102/3a401c85-29dc-46f5-8dd3-becb8d0e21e6)

Notes: 
* Processing options are organized into the two separate sections `Data processing` and `Water-column Gridding`. You need to check/uncheck the box at the top of either section to include/ignore that entire section when executing the processing. As a result, you have the additional options to:

  1. Only process (or re-process) the original water-column data, without gridding it (to test and visualize the effect of various data processing parameters, before committing to gridding the data) , or 
  2. Only grid the currently processed data, without reprocessing it beforehand (to test and visualize the effect of various data gridding parameters, once you have obtained a suitable processed dataset).

* You can get help about any processing option or parameter by hovering the mouse pointer over the desired option text or parameter field.

![image](https://github.com/alexschimel/Espresso/assets/8197102/de986bbf-d665-455b-acbe-656056df7794)

## 6.1. `Data processing` options and parameters

This section contains the data processing options and parameters to prepare the data before it is to be gridded. In sequence, the water-column data can be 1) masked, then 2) radiometrically corrected, and finally 3) filtered.

![image](https://github.com/alexschimel/Espresso/assets/8197102/fcdb6669-6252-4092-9eb4-c4fd45bd7359)

For a processing step to be applied, click the corresponding checkbox and inform the parameter(s), if any. Remember that the `Data Processing` checkbox at the top of this section must also be checked for this part of the processing to be included.

![image](https://github.com/alexschimel/Espresso/assets/8197102/8fb75f66-784b-4ce4-beb5-fe650126eeed)

There are also two additional processing options that can be applied from this section:
* Bottom detection filtering 
* Bathymetry and backscatter data gridding.

### 6.1.1 Filter bottom detection

![image](https://github.com/alexschimel/Espresso/assets/8197102/7e5384bc-28d1-4518-ae54-7679801bed2f)  will apply a light filtering to the bottom detections in the entire line.

![image](https://github.com/alexschimel/Espresso/assets/8197102/bd9ed15a-56db-488c-b1eb-9714000fa94e)

Notes:
* It is recommended to use this step to smooth the bottom detect, if you intend to mask the bottom echo or create bottom-referenced grids. 
* The current bottom filtering algorithm is a 7x7 median filter operating in pings and beams. Aka, for the bottom detect in beam B of ping P, it takes the median value of the 49 bottom detects in the 7 beams B-3 to B+3, in the 7 pings P-3 to P+3. Bottom detects on the edges uses correspondingly less data.

### 6.1.2 Grid bathymetry and backscatter

![image](https://github.com/alexschimel/Espresso/assets/8197102/1d31ad82-230e-4c94-a070-880e9d542db2)  will grid bathymetry and backscatter data at the specified resolution in meters (Min: `0.1`. Max: `500`). 

![image](https://github.com/alexschimel/Espresso/assets/8197102/fc5ade7f-17c9-47b8-ba22-5fd8abb12eca)

Notes:
* To display the gridded bathymetry and backscatter after the processing was executed, select the appropriate `Variable` in the `Display` tab, `Map` section. 

### 6.1.3 Masking

![image](https://github.com/alexschimel/Espresso/assets/8197102/12b52f5d-4b15-4c91-abe4-3e9d18edb348)  will mask (remove) data as per the parameters in _italics_ in this section.

All these masks are cumulative.

#### 6.1.3.1 Masking outer beams

![image](https://github.com/alexschimel/Espresso/assets/8197102/29165da9-cb27-4d8e-b972-4f22a69fec51)  will mask data from outer beams beyond the specified angle in degrees (Min: `5`. Max: `Inf`). Set to `Inf` to ignore this processing option.

![image](https://github.com/alexschimel/Espresso/assets/8197102/934e5d3c-ea61-4bbe-aa96-d78802161c8a)

Notes:
* This is useful to remove noisy outer beams.

#### 6.1.3.2 Masking close range

![image](https://github.com/alexschimel/Espresso/assets/8197102/38e7c4f8-fdb3-41f6-8b42-8a9822255f10)  will mask the data closest to sonar within the specified range in m (Min: `0`. Max: `Inf`). Set to `0` to ignore this processing option. 

![image](https://github.com/alexschimel/Espresso/assets/8197102/84ac0b75-b0f5-41c8-bef4-eff11d8d9dff)

Notes:
* This is useful to remove near-surface bubbles noise.

#### 6.1.3.3 Masking the bottom echo

![image](https://github.com/alexschimel/Espresso/assets/8197102/875f898c-86a0-4b53-ab12-b3873207acc2)  will mask data within a specified height in meters above the estimated footprint of the bottom echo (Min: `-Inf`. Max: `Inf`). Set to `-Inf` to ignore this processing option.

![image](https://github.com/alexschimel/Espresso/assets/8197102/a75bf90c-b2c4-4b86-9869-e23e80cf9e64)

Notes:
* Set to `0` to mask exactly the estimated footprint of the bottom echo (and the data below it). 
* Set to some positive value to start the mask ABOVE the estimated footprint of the bottom echo. This is useful when the estimated footprint of the bottom echo is not accurate and some of the highly energetic bottom echo still shows with the default value of `0`.
* It is technically possible to set to some negative value to start the mask BELOW the estimated footprint of the bottom echo.

#### 6.1.3.4 Masking bad pings

![image](https://github.com/alexschimel/Espresso/assets/8197102/836db53f-96dd-4471-84ab-57f556044b43)  will remove "bad pings", defines as all pings with a percentage of "invalid" soundings in excess of the specified percentage (Min: `0`. Max: `100`).

The raw data includes information for every bottom detection to indicate if that detection was "valid" or "invalid". "Invalid" bottom detections are usually when the bottom-detector algorithm failed, or produced a low quality result. This usually occurs with bad quality data (e.g. too much noise) and typically affect the beams at sectors' edges. 

This parameter is the percentage of "invalid" bottom detections in a ping at which point the ping is considered "bad" and is removed from the data. For example, if your data have 256 beams per pings:
* A value of `5` means that any ping with at least 13 "invalid" bottom detects (256*5% = 12.8) will be considered bad and be filtered out.
* A value of `50` means that any ping with at least 129 "invalid" bottom detects (256*50% = 128)  will be considered bad and be filtered out.
* A value of `95` means that any ping with at least 244 "invalid" bottom detects (256*95% = 243.2)  will be considered bad and be filtered out.
* A value of `100` means that only pings where all 256 beams are "invalid" bottom detects will be considered bad and be filtered out.

The typical use of this parameter is to just leave the default `100` value unless you can see that the gridded data is occasionally bad. If so, then decrease this parameter, re-grid, and check if the bad pings have been successfully ignored in the gridding. Continue decreasing this value until you are happy you have cleared out the bad data. Note that it is frequent for outer beams to have a few invalid soundings without it affecting the data overall, so you if you set a value too low, you could run the risk of removing perfectly acceptable pings.

In summary:
* Set a high value (closer to `100`) for a **light** filtering that only removes the worst pings with a large proportion of invalid soundings.
* Set a low value (closer to `0`) for an **aggressive** filtering that removes pings with even just a small proportion of invalid soundings.

#### 6.1.3.5 Masking beyond minimum slant range

![image](https://github.com/alexschimel/Espresso/assets/8197102/c596e533-0ba1-4afd-ba1d-14661f77f6ff)  will remove data beyond the "minimum slant range" (that is, the range of the closest bottom detect).

![image](https://github.com/alexschimel/Espresso/assets/8197102/0f19ea45-8911-45e9-b9bb-58b337e194b0)

Notes:
* This is useful as the minimum slant range is the range at which the noisiest part of the water-column data usually starts. So you may want to use this as an alternative to the sidelobe artefacts filtering.

### 6.1.4 Radiometric correction

![image](https://github.com/alexschimel/Espresso/assets/8197102/4d546a03-6d84-42be-b53a-9289b0e3aafd)  will apply radiometric corrections to the dB level. Set the desired output to volume backscattering strength (S<sub>v</sub>), surface backscattering strength (S<sub>a</sub>), or target strength (TS).

![image](https://github.com/alexschimel/Espresso/assets/8197102/fc9f28e7-2afb-462f-9057-aa3812c35253)

Notes:
* See [Maclennan et al. 2002](https://doi.org/10.1006/jmsc.2001.1158) for definitions of these acoustic properties.
* Radiometric corrections are implemented to the best of our knowledge, but most information necessary to retrieve the absolute levels are missing from the raw data. As a result, the levels outputted here will have a constant offset compared to a level obtained from calibration.
* Radiometric corrections can modify significantly the dB level to the point that data is outside the extent of the display colour scales. To adjust the display colour scales, set the desired min and max values for `Col. scale (dB)` in the `Display` tab, sections `Map` (for the data displayed in the `Map` view) and `Water Column` (for the data displayed in the `WC` view and `Stacked WC` view).

### 6.1.5 Sidelobe artefacts filtering

![image](https://github.com/alexschimel/Espresso/assets/8197102/0231db0c-58df-49cd-9319-97bfa18afa42)  will apply the "Slant Range Signal Normalization" algorithm to filter sidelobe artifacts.

![image](https://github.com/alexschimel/Espresso/assets/8197102/8d72d441-a2df-43fe-9373-467412872fd0)

Notes:
* The "Slant Range Signal Normalization" algorithm is described in [Schimel et al. 2020](https://doi.org/10.3390/rs12091371).
* This filter can modify significantly the dB level to the point that data is outside the extent of the display colour scales. To adjust the display colour scales, set the desired min and max values for `Col. scale (dB)` in the `Display` tab, sections `Map` (for the data displayed in the `Map` view) and `Water Column` (for the data displayed in the `WC` view and `Stacked WC` view).

## 6.2. `Water-column Gridding` options and parameters

This section contains the data processing options and parameters to grid the water-column data (i.e. vertical echo-integration).

![image](https://github.com/alexschimel/Espresso/assets/8197102/44c4c1ae-ddf8-4dbd-ad38-e77490f947de)

Inform the parameter(s) for your intended gridding. Remember that the `Water-column Gridding` checkbox at the top of this section must also be checked for this part of the processing to be included.

![image](https://github.com/alexschimel/Espresso/assets/8197102/2cc608ee-d010-4e91-8601-a82bea04b38f)

The options for gridding are the following.

---

![image](https://github.com/alexschimel/Espresso/assets/8197102/6b2af040-7ccd-4dff-bb2e-a18f043fc683)  defines the horizontal resolution (that is, in Easting and Northing) of the water-column grid(s) in meters (Min: `0.1`. Max: `100`).

**Important note**: Finer resolution grids will have finer details but they come at a cost: 
* First, if the files' dimensions in Easting and Northing are large, you are effectively requesting to create a very large grid of data, and your machine may not have sufficient memory to handle this. This would typically return memory errors.  
* Next, the large grid size means the processing can be much longer.
* Finally, if the density of data is not sufficient for your reqested fine resolution, your grid might have a lot of holes in it.

---

![image](https://github.com/alexschimel/Espresso/assets/8197102/dd9e5145-2db3-4370-83e6-7b6e8c7ad251)  defines the vertical reference of the water-column grid(s): `Sonar`, or `Bottom`. 
* **Sonar-referenced** gridding considers the data's vertical position as "depth below sonar". Use this option if you intend to parameterize the gridding based on the depth of the data, while ignoring its position relative to the bottom.
* **Bottom-referenced** gridding considers the data's vertical position as "height above bottom". Use this option if you intend to parameterize the gridding based on the data's height above the bottom, while ignoring its depth.

![image](https://github.com/alexschimel/Espresso/assets/8197102/400ce03e-708c-44b2-ba3d-be16220322d6)

Notes: 
* Bottom-referenced gridding takes longer than Sonar-referenced gridding (because the software needs to calculate each sample's height above the bottom).
* If you do not intend to parameterize the gridding based on its vertical location (that is, you want to do a 2D grid for the totality of the water-column data that remains after masking), then the output grid will be the same whether you call for a Sonar-reference gridding or a Bottom-reference gridding. In that case, use Sonar-referenced gridding since it's faster.

---

![image](https://github.com/alexschimel/Espresso/assets/8197102/cc054e7c-fe94-4f96-9ea9-b3ed991af3e6)  defines the decimation factors in samples (first field) and beams (second field) to reduce the quantity of data considered in the gridding. Decimation by a factor of `N` means we're conserving only 1 value every `N` values, and discarding the others. This is used to speed up processing.

Use a value of `1` to NOT decimate data.

Notes:
* Higher decimation factors result in faster gridding but an increasing number of holes in fine-resolution grids. So typically, you want to decimate data if processing large files, large sets of files, or wanting to produce large grids with coarse resolution. Conversely, use low (or no) decimation if processing small files, small sets of files, or wanting to produce small grids with fine resolution.
* Water-column data has typically many more samples per beam than beams per ping, so decimate preferably in samples rather than in beams.

---

![image](https://github.com/alexschimel/Espresso/assets/8197102/75b53675-723d-417b-83cf-2d3b40775ba1)  defines the water-column data to be gridded: `Processed` or `Original`. `Processed` means the data after the masking, radiometrical correction and filtering that may have been applied. `Original` means the data without any processing applied (except radiometric correction).

---

![image](https://github.com/alexschimel/Espresso/assets/8197102/5ef2566a-3d99-4331-91cb-9ac2917812cf)  will create **one** Easting-Northing grid of echo-integrated data, with parameters to limit the data to incorporate depending on their vertical location. The vertical-limiting parameters are defined relative to the vertical reference set above. 

For example :
* ![image](https://github.com/alexschimel/Espresso/assets/8197102/f8f7b2c8-4d17-4289-8913-b19e5ed3b4fc) and ![image](https://github.com/alexschimel/Espresso/assets/8197102/b8c9ad6b-9987-4245-a1b0-b4aa3f9ec315)  will create a grid only from the data located at a depth of between 10 and 20 m below the sonar.
* ![image](https://github.com/alexschimel/Espresso/assets/8197102/13a408cb-b126-477d-b817-c012b60691bc) and ![image](https://github.com/alexschimel/Espresso/assets/8197102/7f0f9065-09c4-40b6-a6bd-4520e91aae62)  will create a grid only from the data located within 1 m in height above the bottom.
* ![image](https://github.com/alexschimel/Espresso/assets/8197102/f8f7b2c8-4d17-4289-8913-b19e5ed3b4fc) and ![image](https://github.com/alexschimel/Espresso/assets/8197102/35334508-cd61-4a5c-9fc0-d130dc3a09ff)  will create a grid from all data **except** that located within 5 m in depth from the sonar.

![image](https://github.com/alexschimel/Espresso/assets/8197102/903cda19-b980-4b50-8523-ac5f53df188c)

---

![image](https://github.com/alexschimel/Espresso/assets/8197102/65e5bf1e-d94c-494c-8a79-a9667e81f387)  will create **several** Easting-Northing grids of echo-integrated data, layered in the vertical dimension, each of them with the parameterized vertical thickness. These grids are also defined relative to the vertical reference set above. 

For example :
* ![image](https://github.com/alexschimel/Espresso/assets/8197102/f8f7b2c8-4d17-4289-8913-b19e5ed3b4fc) and 
![image](https://github.com/alexschimel/Espresso/assets/8197102/3caa6fe0-475a-450c-b102-9506858821d5)  will create sonar-referenced grids for each 1m interval in depth below sonar (that is, 0–1m, 1–2m, 2–3m, and so on until the deepest data has been reached).
* ![image](https://github.com/alexschimel/Espresso/assets/8197102/13a408cb-b126-477d-b817-c012b60691bc) and ![image](https://github.com/alexschimel/Espresso/assets/8197102/cfdc76a8-caff-4143-8f72-be2d2a258d9c)  will create bottom-referenced grids for each 5m interval in height above bottom (that is, 0–5m, 5–10m, 10–15m, and so on until the highest data has been reached).

![image](https://github.com/alexschimel/Espresso/assets/8197102/40f609a1-99f9-4e53-9142-704021beec76)

# 7. `Display` tab

![image](https://github.com/alexschimel/Espresso/assets/8197102/d702cbc9-02b5-4077-be50-020b8392bf19)

# 8. `Mosaicking` tab

![image](https://github.com/alexschimel/Espresso/assets/8197102/d80dfe5a-533a-4958-bb2b-ecc0ce5c5e68)

# 9. `Map` view

![image](https://github.com/alexschimel/Espresso/assets/8197102/90d37e6f-4ba8-4c78-8452-d148c021879c)

## 9.1. Interaction modes

There are two modes of user interaction with the views:
* _Normal mode_ is used to modify the views (pan, change pings, etc.).
* _Geo-picking mode_ is used to create new features. 

Switch interaction modes with the two buttons in the top-right corner of the `Map` view:

![image](https://github.com/alexschimel/Espresso/assets/8197102/bd485780-6e16-4309-88bb-d6ee42cec70e)

Which mode is currently active is indicated:
* By which button is highlighted (blue).
* By the shape of the pointer: Normal mode has an Arrow-shaped pointer, while Geo-picking mode has a Cross-shaped pointer.

### 9.1.1 User interactions in Normal mode

  * Left-click anywhere **on the navigation line** to change the active ping to the click location.
  * Left-click-and-hold **on the active ping**, move the pointer, and release, to change the active ping and the WC vertical indicator to the release location.
  * Left-click-and-hold **anywhere else**, and move the pointer, to pan around the `Map` view.
  * Press the Up or Down arrows on the keyboard to move the active ping by one ping forward or backward along the line.

Notes: 
  * When changing the active ping (by any method), if the new active ping is **outside** the range of pings currently selected for water-column stacking (green polygon), then this range has to be updated and the water-column stacking has to be recalculated. This recalculation implies a lag in view update. To reduce this lag, change to an active ping **within** the range of pings currently selected for water-column stacking (green polygon), or reduce the range of pings (in the `Display` tab, `Water Column` section, `Pings` field) to reduce the stacking recomputation time.

### 9.1.2 User interactions in Geo-picking mode

On the `Map` view:
* Right-click anywhere to create a new point feature.
* Left-click anywhere to start a new polygon feature, then... 
  * Right-click to cancel immediately, or left-click to add a new vertex, then...
  * Add more vertices with more left-clicks, then...
  * Complete the polygon either with a right-click (no last vertex added) or a double-left-click (one last vertex added).

![image](https://github.com/alexschimel/Espresso/assets/8197102/5232c46e-643d-473c-acab-b9fb6b66c743)

On the `WC` or `Stacked WC` views:
* Right-click anywhere to create a new point feature.
* On the `WC` view or the `Stacked WC` view, left-click-and-hold anywhere to start a new rectangle (polygon) feature, then....
  * Move the pointer and release to complete the feature.

![image](https://github.com/alexschimel/Espresso/assets/8197102/5e6782d8-799d-4bd2-ad1e-81432be0faed)

Notes:
* A completed point feature shows as a black star. 
* A completed polygon feature shows as a black polygon with transparent gray background.
* A completed polygon feature shows as a rectangle in the `WC` and `Stacked WC` views, since these represent cross-sections of the polygon. 
* Completed features come with a label composed of the feature's `ID` number and `Class`. If a `Description` is later added to the feature, this description will also be displayed in the label in parentheses. See the section of the `Feature List` tab for more information about these properties of features.
* Features selected in the the `Feature List` tab become red in the views. 

# 10. `WC` view

The `WC` views shows data for the selected ping in the `Map` view. Data showed are:
* The original or processed water-column data (whichever is selected in the `Display` tab, `Water Column` panel, `Data` drop-down menu) as seen "looking forward" (i.e. port data on the left, starboard data on the right).
* The corresponding bottom detection (black dots).
* The location of the mouse pointer when released on the `Map` view (vertical dotted black line).
* Features (to complete) 

![image](https://github.com/alexschimel/Espresso/assets/8197102/401ee4f3-9f4f-4898-97cd-a2c37b490f07)

# 11. `Stacked WC` view

The `Stacked WC` views shows data for the selected stack in the `Map` view. Data showed are:
* The original or processed water-column data (whichever is selected in the `Display` tab, `Water Column` panel, `Data` drop-down menu), stacked in Depth or Range (whichever is selected in the `Display` tab, `Water Column` panel, `Stack` drop-down menu).
* The location of the selected ping (vertical dotted black line). 
* Features (to complete) 

![image](https://github.com/alexschimel/Espresso/assets/8197102/fde5d33f-0ad1-4dee-88d3-4a237400c19e)

# 12. `Feature List` tab

The `Feature List` tab is where you can view the list of point or polygon features you have imported or geo-picked, and their properties. From here, you can import or export features, or edit their properties.

Every completed feature (point, or polygon) immediately shows as a separate line in the `Feature List` tab, with default or empty property values.

![image](https://github.com/alexschimel/Espresso/assets/8197102/e842025e-ad2f-43d6-b8e1-f4a19a8d81ae)

## 12.1 Select features

You can select any feature by left-clicking on the corresponding row in the tab. Selected features are highlighted in blue in the `Feature List` tab and are displayed in red in the `Map`, `WC`, and `Stacked WC` views. 

You can select several features using the Ctrl/Left-click or Shift/Left-click commands. 

![image](https://github.com/alexschimel/Espresso/assets/8197102/e3b04b1c-60b9-4db2-8f09-e988f3054179)

## 12.2 Delete features

Select the features you want to delete, then righ-click and choose `Delete Selected Feature(s)` to delete them.

![image](https://github.com/alexschimel/Espresso/assets/8197102/0815f344-8a1b-429c-b6aa-8031205bc477)

![image](https://github.com/alexschimel/Espresso/assets/8197102/c2944cb5-058f-483c-899a-199675dcf137)

## 12.3 Feature properties

Features have the following properties, showing as columns in the `Feature List` tab:
* `ID`: Unique ID number given at creation. This field cannot be edited.
* `Class`: The class of the feature, among several categorical options. Default to the first value in the list.
* `Description`: Free text field. Empty by default
* `Type`: Point or polygon. This field cannot be edited. 
* `Min depth` and `Max depth`: Depth boundaries of the feature. Defined if the feature was geo-picked in the `WC` and `Stacked WC` views, or default to 0 and 10 000, respectively, if the feature was geo-picked in the `Map` view. 

You can left-click on the desired editable property of the desired feature to edit it. 

Note: 
* A feature's `ID` and `Class` (and `Description`, if one exists) are included in the label of that feature displayed in the `Map`, `WC`, and `Stacked WC` views.  

![image](https://github.com/alexschimel/Espresso/assets/8197102/b6fa4671-3612-4ee5-b4c0-27682080d4bd)

## 12.4 Default feature classes, and how to edit them

The classes available by default are:

| Name | Description |
| --- | ---|
| unidentified | Default class upon feature creation |
| Man-made - Cray pot/float | |
| Man-made - Shipwreck | |
|Man-made - Pipeline | |
|Hard pinnacles | |
|Biomass/fish | |
|Turbulence / air bubbles | |
|Kelp - short|less than 1m above seafloor |
|Kelp - tall|more than 1m above seafloor |
|Kelp - mixed sizes | |
|Seeps - Solitary (a) | |
|Seeps - Field of seeps (b)|6 to 8 seeps well-spaced and distinct |
|Seeps - Field of seeps (b, extreme)|as above, extreme example |
|Seeps - Seep Field (c)|multiple seeps, individually indistinct |
|Seeps - Seep Field (c, extreme)|as above, but with few primary seeps |
|Seeps - Dominant seep (Class 1)|strong signature, persistent through MORE than two-thirds of the water-column |
|Seeps - Minor seep (Class 2)|strong signature, persistent through LESS than two-thirds of the water-column |
|Seeps - Dominant diffuse seep (Class 3)|diffuse signature, persistent through MORE than two-thirds of the water-column |
|Seeps - Minor diffuse seep (Class 4)|diffuse signature, persistent through LESS than two-thirds of the water-column |

This list of class is defined in a text file in JSON format located in the user folder and called `feature_classes.json`. 

You can modify this file to create your own set of classes. But you need to make sure that:
* _Espresso_ is not running, with no features remaining from the last open _Espresso_ session, before you modify this file. 
* Your list is in a similar JSON format as the original. 

If you want to revert to the original list of classes, you can simply delete this file. `Espresso` will re-create the original file the next time it launches.

## 12.5 About feature min and max depth

The `Min depth` and `Max depth` properties of a feature are reflected in the feature's vertical position in the `WC` and `Stacked WC` views:
* A point feature is located at the average depth between `Min depth` and `Max depth`.
* A polygon feature, which shows in those views as a rectangle, has its top edge at `Min depth` and its bottom edge at `Max depth`.

When a feature is geo-picked on the `WC` and `Stacked WC` views, the corresponding `Min depth` and `Max depth` values are set automatically. But a feature geo-picked on the `Map` view does not have depth information, so the default values of 0 and 10 000, respectively, are recorded. You can later edit those values manually, and the locations of the features on the `WC` and `Stacked WC` views will be updated.

![image](https://github.com/alexschimel/Espresso/assets/8197102/10ba3294-b320-4a93-b32c-0442677b4c41)

## 12.6 Importing features

Right-click anywhere in the table and choose `Import Lat/Long as Point Feature(s)` to allow importing point features from a csv file. The software will accept series of coordinates in a csv file with columns "Lat" and "Long" for WGS 84 Latitude and Longitude coordinates, respectively. Other columns will be ignored (I think?).

![image](https://github.com/alexschimel/Espresso/assets/8197102/7d4b31d5-1c76-4eb0-9dca-7d11f419a3f6)

## 12.7 Exporting features

Select the feature(s) you want to export, then righ-click and choose `Export Selected Feature(s)` to export them:

![image](https://github.com/alexschimel/Espresso/assets/8197102/d325c0e8-eed9-4b44-b413-deb9c1f4d891)

You will then be prompted for a folder where to export the feature(s). The default folder is the `export` subfolder in the _Espresso_ user folder:

![image](https://github.com/alexschimel/Espresso/assets/8197102/81af9039-8294-40cc-a8ab-b2f545bf9b0b)

Each feature is exported as an individual point or polygon shapefile:

![image](https://github.com/alexschimel/Espresso/assets/8197102/db26de43-336f-4d79-a437-0d89e5d33dae)

A time-tagged csv file is also created, containing the properties for each feature exported. 

It also includes the following additional properties, for each feature exported:
* `Lat` and `Lon`: Coordinates (WGS 84) of the feature. For a point, this is the exact location of the feature. For a polygon, this is the average location of the vertices composing the feature.
* `Zone`: UTM zone.
* `Files`: Raw data file(s) overlapping the feature location.
* `PingStart` and `PingEnd`: Start and end pings of the feature in the overlapping raw data file(s). For a point feature, ping start and ping end are equal.
* `BottomDepth`: Bottom depth at the vertical of the feature location (or average location for a polygon) in the overlapping raw data file(s).
* `DateTimeStart` and `DateTimeEnd`: Date and time corresponding to the start and end pings in the raw data file(s).

![image](https://github.com/alexschimel/Espresso/assets/8197102/fe66324d-f6d6-4421-899a-9117f4ca9614)

Note that if the feature overlaps several files, then all overlapping files are listed in `Files`, separated by a semicolon. Multiple values, separated by a semicolon, are then also provided for `PingStart`, `PingEnd`, `BottomDepth`, `DateTimeStart` and `DateTimeEnd`, that is, one for each file in the same order as the files listed in `Files`.

# 13. Bottom panel

The bottom panel shows:
* The coordinates (in WGS 84) of the mouse pointer.
* The name of the line currently selected.
* The UTM projection for the map.
* The time of the closest ping to the mouse pointer in the line selected.

![image](https://github.com/alexschimel/Espresso/assets/8197102/6801476c-2db3-47fc-bec9-9733fc920875)
