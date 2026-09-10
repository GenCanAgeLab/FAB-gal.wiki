FAβ-gal is an interactive tool for the analysis of the senescence-associated X-Gal beta-galactosidase assay recorded using the natural fluorescence of the X-Gal product indigo in a wide-field fluorescence microscope, as described in [Tartiere et al](https://www.nature.com/articles/s41514-026-00501-7). This tool expects single or multichannel tiff files containing the fluorescence image of the SA-β-gal assay, and, optionally, the fluorescence image of a nuclear marker (e.g. DAPI or Hoechst). The interactive interface allows users to set thresholds and other settings and carry out measurements of individual files or run batch analyses of multiple images. This application is designed for running FAβ-gal in a reduced number of images, if you want to use our method in a large set of images (more than 50) you may consider using the [Computational pipeline] that we have designed for this purpose.

- [⬇️ Download](#️-download)
- [📝 User guide](#-user-guide)
  - [Input files section](#input-files-section)
  - [Image display section](#image-display-section)
  - [Side bar panel](#side-bar-panel)
  - [Single image and batch analysis](#single-image-and-batch-analysis)
  - [Results section](#results-section)
- [🚀 Quick start](#-quick-start)
  - [β-gal background fluorescence calculation](#β-gal-background-fluorescence-calculation)
  - [Threshold adjustment](#threshold-adjustment)
  - [Execution](#execution)

## ⬇️ Download
First of all download and install [R and RStudio](https://posit.co/download/rstudio-desktop/) if you do not have them already installed in your computer. Then, download [FAβ-gal repository](https://github.com/GenCanAgeLab/FAB-gal):

```
git clone GenCanAgeLab/FAB-gal
````
Then, simply open the Shiny R project. R will then install the `renv` package. After that, run `renv::restore()` to install all dependencies needed to run FAB-gal. After that, click in **Run app** to open the Shiny.

If preferred, there is also a Docker image available with the Shiny app. First, install [Docker Desktop](https://www.docker.com/products/docker-desktop/) or daemon-free container tools like [Podman Desktop](https://podman.io). To download the Docker image, just use:

```
docker pull ghcr.io/gencanagelab/fab-gal:latest
````

And then:

````
docker run \
-p 3838:3838 \
-v FOLDER_PATH:/home/ \
ghcr.io/gencanagelab/fab-gal:latest
````
Change `FOLDER_PATH` to an absolute path to a folder you wish to mount in the Docker (eg. input images folder, home folder). After running the command, just open `http://localhost:3838` in a web browser to open the app.

## 📝 User guide

Here we describe the different functionalities of FAβ-gal app

### Input files section
<p align="center">
<img src="Help_images/input_section.png"/>
</p>

To start using this tool, first use the browse button to select a local folder from your computer containing your image files. The app will scan the folder and display your image files in the dropdown field “Choose a file”. Additionally, you can introduce a [regex](https://www.rdocumentation.org/packages/base/versions/3.6.2/topics/regex) in the “Filter files (Regex)” field to select a subset of your files (e.g. \*.tif). To start interacting with your images, select a single file from the dropdown menu.

### Image display section
<p align="center">
<img src="Help_images/display_section.png"/>
</p>

Once a file is selected, the individual channels will be shown on the “display and thresholding section”. By default, if the file has at least two channels, channel 1 will be considered the nuclei marker and channel 2 will be considered the SA-β-gal image, but you can change this in the lateral panel (see bellow).

The left image is dedicated to the nuclei channel (if present), while the right panel is for the SA-β-gal channel. Below the SA-β-gal image, some descriptive statistics of the displayed area are shown: the mean fluorescence intensity (MFI) and the percentage of the positively selected area (Sel_Area) by the current threshold settings (default to the whole histogram, so 100% at the beginning). The nuclei panel will also show the number of detected nuclei once the user set a threshold and click "Count and filter".


The user can zoom on the images using a rectangular selection. The zoom selection will apply to both channels and can be reset by clicking on any of the "Reset" buttons below the images. 


On top of each image there is an slider to interactively set a threshold of intensities to call positive areas. By default, no threshold is selected and the original image channels are shown (in grayscale).Once the user starts moving the sliders, the display will update and show the positively selected areas (in white over black background).Users can use the “Auto” button to guess the best threshold using the otsu method, but fine tuning using the sliders will be required in most cases.

The following image shows an example after using the auto threshold options for both channels. 

<p align="center">
<img src="Help_images/display_section_th.png" align="center" />
</p>

### Side bar panel
<p align="center">
<img src="Help_images/sidebarpanel.png" align="center" />
</p>
The first section of the sidebar panel is the channel selection. The app will show you dropdown menus to select the channel for the nuclei and SA-β-gal images.

Next comes the section for **Nuclei segmentation**. The **“subtract background”** option can be very useful. It applies the ImageJ rolling-ball algorithm that helps when images have different density of nuclei or there is cytoplasmic halo. You will notice that if you enable this option, the thresholding will require further adjustment.

Once you have set the nuclei options and a proper threshold, press **“Count and filter”** to run the nuclei segmentation previsualization. The nuclei will display now with color labels to help distinguish individual objects, and the number of detected nuclei will be displayed bellow the nuclei image.

Sometimes there are nuclei clumps or small fragments detected as nuclei. Use the Area (number of pixels) slider to filter out those artifacts. You will see that the nuclei count update in real time. Finally, by default, incomplete cells in the edges of the image can be filtered out, if you enable the **“Remove on edges”** check option.

This image below represents the result after click “Count and filter”. If you modify the threshold or press reset, the app will display again the thresholded (black and white) image (just for speeding up interactivity). Press again “Count and filter” to see the segmentation previsualization. 

<p align="center">
<img src="Help_images/display_section_sg.png" align="center" />
</p>

Finally, the last section of the sidebar panel is dedicated for analysis options. In the first field, **“Pixel Area (in microns^2)”**, you can introduce the pixel area in squared microns, if you know it. You can also use the **“Get”** button to try to extract it from the image metadata, but it does not always work, since each writer populate the metadata differently. If that does not work, you can use FIJI-ImageJ and find the pixel width and height under Image\>properties. The pixel area is the product of the pixel’s width and height.

Another important field in this section is the “**Background MFI (mean fluorescence intensity)**”. This value (default to none) is subtracted from the total fluorescence intensity of your experimental images to calculate the corrected total intensity (CTF). The MFI is shown below the image, but as a helper, the **“Get”** button extract the MFI from the current SA-β-gal channel loaded in the app. You have two options to find the background MFI. You can use a background image (a picture taken with the same settings in an area without cells and debris) to find this value. Or you can zoom in the app to an area without cells and click the "Get" button or write down the MFI displayed below the image. 

### Single image and batch analysis
<p align="center">
<img src="Help_images/Measure_section.png" align="center" />
</p>

Once you have your settings set, you can click on **“Measure”** to process the current image. A result table will be shown bellow the image display section. You can now select another file from the dropdown and press **“Measure”** again to run the same settings. The measurement will be added to the previous results. If you want to clear the table, use the reset button.

If you are happy with the results, you can click on **“Run for all images”** and the app will start measuring all files with the current settings.

### Results section
<p align="center">
<img src="Help_images/Results_measure.png" align="center" />
</p>

If you use the “Measure” or “Run for all images” buttons, a result table will be displayed at the bottom of the app. The fields are:

|  |  |
|------------------------------------|------------------------------------|
| File | Filename |
| NimagePx | Total number of pixels of your image |
| Area | Image area in squared micrometers (if pixel size was provided) |
| NposPx | Number of positive (selected) pixels for the SA-β-gal channel |
| RawIntDen | Sum of pixel intensities of positive pixels for SA-β-gal staining |
| Bckg_MFI | Background MFI used in the calculation (supplied by the user) |
| CTFperAreaPixel | Corrected total fluorescence per area (in pixels) |
| CTFperAreaUnit | Corrected total fluorescence per area (in squared micrometers) |
| Nuclei_Count | Number of detected nuclei |
| CTFperNuclei | Average Corrected total fluorescence per nucleous |
| Status | Success if no errors have been detected. Otherwise the error message of the app. |

$$
\begin{aligned}
\text{CTF per nuclei}
&=
\frac{\sum \text{RawIntDen} - \sum \text{NposPx} \times \text{Bckg MFI}}
{\sum \text{Nuclei Count}}
\end{aligned}
$$

$$
\begin{aligned}
\text{CTF per area}
&=
\frac{\sum \text{RawIntDen} - \sum \text{NposPx} \times \text{Bckg MFI}}
{\sum \text{Area}}
\end{aligned}
$$

⚠️ NOTE ⚠️: the columns with physical size information (Area and CTFperAreaUnit) will be computed only if pixel area was obtained from image metadata or manually introduced. Otherwise, these columns will appear as NA.


## 🚀 Quick start
First of all open the `Shiny` folder with RStudio and open the `app.R` file. Then, press the `Run App` button in the top right corner of the `app.R` window, this will open the app.

<p align="center">
<img src="Help_images/RStudio.png" align="center" />
</p>


Once you have opened the app select the directory were you store the images that you want to analyze.

### β-gal background fluorescence calculation
Before you start to analyze your experimental image, you should measure background intensity. You can easily do it using the app, loading a background image (an image taken with the same settings but with no cells or debris), or zooming to an area without cells or artifacts, and using the **“Get”** button next to the background input field to automatically capture the background MFI. However, background MFI can also be entered manually using the input field.

### Threshold adjustment
After setting the background MFI you should load your negative control image, that is an image of cells with nuclear staining but not stained with X-gal. You should use this image to adjust the β-gal threshold, but you can also use it to adjust your nuclei threshold. The β-gal threshold is used to correct cell autofluorescence, that is to distinguish the positive signal, so after loading your negative control image you should set it to a value that makes the percentage of selected area close to 0 (this value is displayed below the image).

⚠️ **NOTE** ⚠️: is not desirable to achieve 0 in your negative control because usually this implies setting a threshold that is too restrictive and will make you lose information. It is advisable to use also a positive control to determine a reasonable threshold and avoid this problem.

### Execution
Once you have set nuclei and β-gal thresholds you just have to click on **“Measure”** to run FAβ-gal in your current image or click on **“Run for all images”** and save your results

