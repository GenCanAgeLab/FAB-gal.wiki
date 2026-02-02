# Computational pipeline

FAB-gal pipeline is a computational workflow designed for those users willing to apply FAB-gal to a large number of images or/and for users that have computanional skills. Here we provide a Jupyter notebook that enables for a fast and more customable execution of FAB-gal.

# Contents
-[🧩 How does it work?](#How-does-it-work)

-[🛠️ Installation](#Instalation)

-[🚀 Quick start](#Quick-start)

## 🧩 How does it work?

FAB-gal pipeline reads TIFF images containing at least the far-red channel (b-gal channel). Then, it calculates the Corrected Total Fluorescence of the far-red channel after applying a threshold defined by the user using a negative control (unstained cells) and correcting for background flurescence using a background image (no cells or debris). Afterwards, if working with culture cells and if nuclei channel is present, it uses it as input for [BiaPy](https://github.com/BiaPyX/BiaPy), a deep-learning algorithm that segmentates nuclei. Finally, these data are integrated to calculate CTF per nuclei (culture cells) or CTF per area (tissue sections) of each image, and if the relationship between image and biological replicate (e.g. well of a plate or mouse) is provided, also at this level

## 🛠️ Installation

For running FAB-gal pipeline you should download the [Python folder](https://github.com/antotartier/FAB-Gal/tree/main/Python) from the github repository. Then, you should create the necessary environment for FAB-gal using conda, mamba or miniforge.

```Bash
conda env create -f FABGal-env-yml
```

## 🚀 Quick start
Once you have installed FAB-gal environment, open the `FAB-gal.ipynb`

