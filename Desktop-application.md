# FAB-Gal desktop application for Windows, macOS and Linux

FABGal is an interactive tool for the analysis of the
senescence-associated X-Gal beta-galactosidase assay recorded using the
natural fluorescence of the X-Gal product indigo in a wide-field
fluorescence microscope, as described in [Tartiere et al](paper%20link).
This tool expects single or multichannel tiff files containing the
fluorescence image of the SABGAL assay, and, optionally, the
fluorescence image of a nuclear marker (e.g. DAPI or Hoeschst). The
interactive interface allows users to set thresholds and other settings
and carry out measurements of individual files or run batch analyses of
multiple images.

## Contents
-[Input files section](#Input files section)
-[Image display section](#Image display section)
-[Side bar panel](#Side bar panel)
-[Single image and batch analysis](#Single image and batch analysis)
-[Results section](#Results section)

## Input files section
To start using this tool, first use the browse button to select a local
folder from your computer containing your image files. The app will scan
the folder and display your image files in the dropdown field “Choose a
file”. Additionally, you can introduce a
[regex](https://www.rdocumentation.org/packages/base/versions/3.6.2/topics/regex)
in the “Filter files (Regex)” field to select a subset of your files
(e.g. \*.tif). To start interacting with your images, select a single
file from the dropdown menu.

## Image display section
Once a file is selected, the individual channels will be shown on the
“display and thresholding section”. By default, if the file has at least
two channels, channel 1 will be considered the nuclei marker and channel
2 will be considered the SABGAL image, but you can change this in the
lateral panel (see bellow). This section also includes sliders to
interactively set a threshold. By default, no threshold is selected and
the original image channels are shown (in grayscale).

Once the user starts moving the sliders, the display will update and
show the positively selected areas (in white over black background).
Users can use the “Auto” button to guess the best threshold using the
otsu method, but fine tuning using the sliders will be required in most
cases.

The following image shows an example after using the auto threshold
options for both channels. As you can see, below the SABGAL image some
statistics are displayed: the intensity value of the pixel under the
cursor, the MFI (mean fluorescence intensity of the whole image) and
Sel_area (percentage of selected area by the threshold). The nuclei
channel does not show any statistics until the user press the “Count and
filter” button in the lateral panel (see below)
<p align="center">
<img src="Help_images/clipboard-3749568750.png" align="center" />
</p>