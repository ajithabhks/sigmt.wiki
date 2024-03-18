**[Page under construction]**

# Requirements

Tested with:

* Python: 3.11.5
* numpy: 1.24.3
* pandas: 2.0.3
* matplotlib: 3.7.2
* scipy: 1.11.1
* scikit-learn: 1.3.0

# Introduction

SigMT is a python package designed for the processing of the raw magnetotelluric (MT) data to obtain the MT impedance and tipper estimates. It works in an automated way, so that manual time series inspection and editing are not required. Mahalanobis based data selection tool is implemented in the package to avoid the manual editing of time series. The final impedance estimation is done using the robust estimation method. Different data selection tools such as coherency threshold, polarization direction are included in this package. At present, only `.ats' file formats by Metronix Geophysics is supported.

# Supported file formats

* .ats files by Metronix Geophysics. Works with MFS06e coils. Need to edit calibration function if you are using MFS07e coils. 

# Getting started

The program is written as a project in Spyder IDE with the support of `Anaconda' Python Distribution. I suggest installation of the Anaconda first to start with this package. You can download the latest version of Anaconda for Windows/Linux/Mac from Anaconda website [https://www.anaconda.com/](https://www.anaconda.com/). Anaconda provides all necessary python modules for the scientific computations.

After installation of Anaconda, you can check in Anaconda Navigator (Figure X) whether Spyder is installed or not. If not installed by default, please install Spyder using install button in Anaconda Navigator.

Once Anaconda and Spyder is ready, you can download the SigMT package as zip from GitHub (Figure X). Extract the compressed folder to your local drive. Then open 'Spyder IDE', select Projects and click `Open Project' (Figure X).

Navigate to extracted SigMT project folder and select it. Now you are in SigMT package and all set to start processing your MT data!!

# Overview of the package

The file 'main_script.py' is the file you need to run the package for single site processing. But, if you need to carry out Remote reference, please use 'main_script_RR.py' file.

The files such as mtproc.py, mtprocRR.py, var.py, mahaDist.py, data_sel.py, tipper.py are written to perform different tasks in package and need not to be edited.

I suggest editing of main_script.py, main_script_RR.py and config.py as per your needs. The more description of these files are given below.

First of all, create a project folder and copy all your MT sites in it (as in Figure X).

The measurements should be in the site folder as in Figure X. There should not be any other extra folders inside the site folder.

There are three places, code can be modified in 'main_script.py' and 'main_script_RR.py' files to provide site folder path, decimation and data selection constraints.

First edit is required to provide the sites folder path. Copy the location of folder where sites are kept and copy to the variable 'project_path' as in Figure X.

Second edit is required in case you require decimation. The highlighted portions in Figure X is written to perform decimation. Keep `dflag' 1 if you need to used decimation, else always keep 0. Suppose you need to decimate the data sampled at 32 Hz. If you use [8,4], then the data will be first decimated to 32/8 = 4 Hz, then 4/4 = 1 Hz. So, the output will be 1 Hz. Direct decimation using [32] is not recommended. If you used [8,8,4], the data will be decimated to 0.125 Hz. Similarly, you can decimate to any sampling frequencies.

Third edit is required to control data selection tools. The highlighted portions in Figure X is written to perform data selection. Coherency threshold and polarization direction based selections are included in the package. More detailed description is given in section X.

# Setting of parameters

The user can define parameters such as FFT length, parzen radius, mahalanobis distance for impedance calculation, mahalanobis distance for tipper calculation. The configuration file is shown in the Figure X. Keep FFT_Length and parzen_radius as 0 to choose default values. Or else, provide values as per the need.

# Example
## Running the program

I am showing an example of processing here. Give the sites folder path in 'main_script.py' file and run the code as in the Figure X.

Once we run the program, the names of all sites will be displayed in the console (Figure X). Then enter the site name to be processed and click 'Enter'.

Then all measurements in the selected site will be displayed. Give the measurement number as input. For example, I selected number 16 for the processing in Figure X.

Then some details about the measurement such as sampling frequency, coil numbers, length of time series, window length, and number of windows will be displayed (Figure X). Then the processing will be started.

After completing the processing, figure showing apparent resistivity and phase curves, coherency values and tipper data will be plotted and can be seen in 'Plots' section (Figure X).

## Creating EDI file

The data is processed band wise. After completing processing for all measurements, the data should be joined to create the EDI files. One site may have many measurements. So, we have to save data in text files.

Create a folder anywhere. For example, a folder named `Outputs' (as in Figure X). Inside that folder, make a folder with site name. Create a folder named 'bands' inside site folder (Figure X).

Now come to Spyder and open 'write2file.py' script. Give the path to bands folder in the variable 'f'. Give sampling frequency as file name. For example '4096Hz.txt'. Select all script lines using 'Ctrl+A' and right click. Select 'Run section or current line' (Figure X).

Now save header information to a file in site output folder. It is required for EDI file creation. Open 'write2edi-header.py' file and give path to sites folder (output) in variable 'f'. Select all lines, right click and select 'Run section or current line' (Figure X).

After executing processing for a measurement, always close `Console' (Figure X).

Similarly, I processed for 1024 Hz measurement and save data in bands folder of KL33A. Now the measurement data can be seen in the folder (Figure X). Create a text file named 'all.txt'.

Copy the data from 4096Hz.txt file and 1024Hz.txt file to all.txt as in Figure X. Always keep higher frequency data in the top.

Now, again go to Spyder and open 'write2edi-data.py' file. Give file path to 'all.txt' and path of sites folder in variables 'edifilname' and 'f' (Figure X).

Now, two files are existing in sites folder (Figure X). Copy data in the file KL33A-DATA.edi to the end of header information in KL33A-HEADER.edi file (Figure X). Please correct `NFREQ' variable with actual number of frequencies in the data (Figure X). Now, KL33A-HEADER.edi is a standard EDI file ready to use.

## Data selection tools

In Figure X, we can see the data selection tools part of package. If ctflag is 1, the coherency threshold will be activated. The coherency threshold value can be provide in 'CohTre' variable. You can see the coherency values for each target frequency using the 'plot-coherency.py' script. Give Z_all = bandavg.get('Zxy_single') to see coherency of xy component and Z_all = bandavg.get('Zyx_single') for yx component. Once you run the script, coherency plots will be displayed for each target frequency as in Figure X. By analyzing the values in the figure, you can set a coherency threshold value. In this latest update of the SigMT, we have added the adaptive coherency threshold selection. That means, you have to define at least how much data should left after applying coherency threshold. So, you have to give the minimum percentage of data required in the variable 'minpercent'.

I will explain how it works. Let's consider a dataset comprising 100 time windows. Among these, only 10 exhibit a coherency value greater than 0.9. So, if we set 'CohTre=0.9' and 'minpercent=20', the program will autonomously decrement the 'CohTre' value by 0.01 until reaches a threshold where at least 20 time windows having that 'CohTre' value. In essence, this ensures that 20% ('minpercent') of the total data is available, preventing the program from terminating due to an insufficient number of time windows for subsequent computations.

As similar in the case of coherency threshold, run scripts in 'plot-pd.py' to plot polarization directions for each time window for all target frequencies (Figure X). The top panel in the plot shows magnetic polarization directions and bottom panel shows electric polarization directions. Analyzing the plots, we can identify the polarized segments. Polarization directions can be selected in two ways. 

We can select a range of polarization direction to be discarded in the case 1. If we give 'pdflag = 1', 'pdlim = [-10,10]', and 'alpha = alpha_degE', all time windows with electric polarization direction values from -10 to 10 will be discarded. Use either magnetic polarization direction ('alpha_degH') or electric polarization direction (`alpha_degE') at a time (as in Figure X). Keep 'pdflag = 0', when polarization direction based selection is not required.

Next is to mask time windows, give a range of time windows to be discarded in this case. In the example (Figure X), the time windows between 0 and 40 (`timewindow_limits = [0,40]') will be discarded from processing.

`mwflag' should be 1 to perform the tasks.

Once data selection constraints are set, just run a part of code as highlighted (to end of the script) in Figure X.

## Remote reference

The remote reference can be done similar as above example. But run 'main_script_RR.py' file. First you have to enter the site you need to process and enter the measurement number. Then enter the remote site name and measurement number.