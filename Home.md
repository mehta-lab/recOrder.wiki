<p align="center">

<img src="https://github.com/mehta-lab/recOrder/blob/main/docs/images/recOrder_logo_web.png" width=60% height=60%>

</p>

# recOrder
This package offers a comprehensive pipeline, command line interface, and napari plugins for quantitative label-free microscopy.  An overview of the imaging technique and recOrder features can be seen from a presentation by Cameron Foltz at SPIE ABC in Nov. 2021:

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.5676199.svg)](https://doi.org/10.5281/zenodo.5676199)

In this repo you will find python tools and UI that allow the user to calibrate microscope hardware, acquire multi-modal data, reconstruct density and anisotropy, and visualize the data.

The acquisition, calibration, background correction, reconstruction, and applications of QLIPP are described in the following [E-Life Paper](https://elifesciences.org/articles/55502):

``` Syuan-Ming Guo, Li-Hao Yeh, Jenny Folkesson, Ivan E Ivanov, Anitha P Krishnan, Matthew G Keefe, Ezzat Hashemi, David Shin, Bryant B Chhun, Nathan H Cho, Manuel D Leonetti, May H Han, Tomasz J Nowakowski, Shalin B Mehta, "Revealing architectural order with quantitative label-free imaging and deep learning," eLife 2020;9:e55502 DOI: 10.7554/eLife.55502 (2020).```



recOrder is to be used alongside the QLIPP module, whose design has been optimized to fit on a conventional widefield microscope (Panel A below).  The QLIPP module allows for the collection of label-free information consisting of the intrinsic anisotropy of the sample and its relative phase (density).  All of these measurements are collected through compensated, polarization diverse illumination and quantitatively recovered through recOrder's computational reconstruction pipeline.  The overall structure of recOrder can be visualized below in Panel B, highlighting the two different usage modes and their features: graphical user interface (GUI) through napari and command line interfact (CLI).

<p align="center">

<img src="https://github.com/mehta-lab/recOrder/blob/main/docs/images/recOrder_Fig1_Overview.png" width=95% height=95%>

</p>

## Dataset

[Slides](https://doi.org/10.5281/zenodo.5135889) and [dataset](https://doi.org/10.5281/zenodo.5178487) shared during a workshop on QLIPP and recOrder can be found on Zenodo.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.5178487.svg)](https://doi.org/10.5281/zenodo.5178487)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.5135889.svg)](https://doi.org/10.5281/zenodo.5135889)



## Installation

### Create a new conda environment
Install conda package management system by installing anaconda or miniconda ([link](https://conda.io/)). 

1) Creating a conda environment dedicated to `recOrder` will avoid version conflicts among packages required by `recOrder` and packages required by other python software.
>```buildoutcfg
>conda create -n <your-environment-name> python=3.7
>conda activate <your-environment-name> (or source activate <your-environment-name>)
>```

2) Then, install jupyter notebook with
>```buildoutcfg
>conda install jupyter
>```

### Install `recOrder` and required packages
Install the git version control system git : [link](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

1) Use git to clone this repository to your current directory:
>```buildoutcfg
>git clone https://github.com/mehta-lab/recOrder.git
>```

2) Then, you can install dependencies via pip (python index package) <br>

>    If you are running recOrder on your own machine, <br>
>
>    a) navigate to the cloned repository:
>
>    ```buildoutcfg
>    cd recOrder
>    ```
>    <br>
>    b) install recOrder and dependencies:
>
>    ```buildoutcfg
>    pip install -e .
>    ```
>    <br>
>    b) install napari:
>
>    ```buildoutcfg
>    pip install 'napari[all]'
>    ```
>    <br>

*`recOrder` supports NVIDIA GPU computation through cupy package, please follow [here](https://github.com/cupy/cupy) for installation (check cupy is properly installed by ```import cupy```). To enable gpu processing, set ```use_gpu: True``` when writing the config file for reconstruction.*

## Development Tools

We recommend installing recOrder in editable mode with the command `pip install -e .` command when in the recOrder folder.  Developers may also use QT designer to make edits to the GUI elements.  QT designer download can be found [here](https://build-system.fman.io/qt-designer-download).  The raw .ui file which contains the editable GUI elements in qt designer is found under `./recOrder/plugin/qt_designer/recOrder_calibration_v5.ui`.  You can convert this .ui file to a python file (necessary to run) with the `pyuic5` command:

> pyuic -x /path/to/ui_file.ui -o /path/to/ui_python_file.py

