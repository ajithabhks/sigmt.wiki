**[Page under construction]**

# Introduction

SigMT is a python package designed for the processing of the raw magnetotelluric (MT) data to obtain the MT impedance and tipper estimates. It works in an automated way, so that manual time series inspection and editing are not required. Mahalanobis based data selection tool is implemented in the package to avoid the manual editing of time series. The final impedance estimation is done using the robust estimation method. Different data selection tools such as coherency threshold, polarization direction are included in this package. This document is a guide to use the SigMT package. At present, only `.ats' file formats from ADU07 (Metronix Geophysics) is supported.

# Supported file formats

* .ats file format from ADU-07 by Metronix Geophysics. Tested with MFS06e coils. 

# Getting started

The program is written as a project in Spyder IDE with the support of `Anaconda' Python Distribution. I suggest installation of the Anaconda first to start with this package. You can download the latest version of Anaconda for Windows/Linux/Mac from Anaconda website [https://www.anaconda.com/](https://www.anaconda.com/). Anaconda provides all necessary python modules for the scientific computations.

After installation of Anaconda, you can check in Anaconda Navigator (Figure X) whether Spyder is installed or not. If not installed by default, please install Spyder using install button in Anaconda Navigator.

Once Anaconda and Spyder is ready, you can download the SigMT package as zip from GitHub (Figure X). Extract the compressed folder to your local drive. Then open 'Spyder IDE', select Projects and click `Open Project' (Figure X).

Navigate to extracted SigMT project folder and select it. Now you are in SigMT package and all set to start processing your MT data!!