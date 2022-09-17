## Organizing Data from Experiments
When we talk about an experiment, we refer to the whole experiment (typically one or more mice are involved). The experiment can contain many sessions and one session can (but does not have to) consist of several trials.
An experiment is thus structured as follows:

*Experiment* </br>
&ensp;&ensp;&ensp;&ensp;*Session* </br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;*Trials* </br>

### The sessionID
Every session should be assigned a unique sessionID. In practice, this means that **all** files which are saved during an experiment should have a sessionID in its filename. The sessionID consists of a mouse number, a date and a session number, on the following form:

&ensp;&ensp;&ensp;&ensp; *mMOUSENUM-YYYYMMDD-SESSIONNUMBER*</br>
&ensp;&ensp;&ensp;&ensp; Example: **m1207-20180918-03**. 

The mouse number is a four digit number and each lab member has been given a number series (see "Mouse numbering system" below). Since no consensus has been reached, the session number can either increment thoughout the experiment or reset every day.

### Mouse Numbering System
Each mouse is given a unique ID which refers to its experimenter. </br>
0000-series: Eivind Hennestad</br>
1000-series: Andreas Lande</br>
2000-series: Solveig Brochmann</br>
3000-series: Malte Bieler</br>
4000-series: Anna Chambers</br>
5000-series: Michele Gianatti</br>
6000-series: Christoffer Berge </br>
7000-series: Máté Neubrandt</br>
8000-series: Nora Lenkey</br>
9000-series: FREE </br>
10000-series: FREE </br>
11000-series: FREE </br>

#### What happens if I inherit a mouse from someone else?
If you inherit a mouse some one has used for an experiment before, the mouseNumber is to be used in your recordings as well. This makes it easier for us to know the history of each physical mouse.

### File Naming

A general rule on filenaming is to start each filename with the sessionID, and then add a very short description of what the file contains. To give a better overview you can also add other relevant information like day number, channel number etc. At last, use underscore as a separator. Here are a few examples: 

&ensp;&ensp;&ensp;&ensp; m1207-20180918-03_day001_daqdata.tdms </br>
&ensp;&ensp;&ensp;&ensp; m1207-20180918-03_day001_ch2_rois.mat </br>
   
### Folder Structure

Organizing raw data according to date makes it easy to copy and backup files from day to day. SciScan saves imaging data according to date, and it is a good idea to design your own LabVIEW program to save data in the same way.

&ensp;&ensp;&ensp;&ensp; Example: D:\imaging_data\2018_05_29\your_sessiondata_here


## Data Recording and Data Import   
   
### Behavioral Setup
All signals which are recorded in LabView on your control PC can be written to a single TDMS file. The TDMS format is also powerful for saving metadata, and it is **STRONGLY** recommended to setup LabView to automatically generate metadata about the session your are recording, i.e. recording start / stop time and when the animal was put in place on the wheel. See *sData_template.m* > sData.sessionInfo for required metadata fields. If you record videos or data from other sources than a DAQ/Arduino, these can be saved to separate files.

#### Importing TDMS Files to Matlab
See ```loadTDMSdata``` for an example of how to load data from a TDMS file containing multichannel signals.

### SciScan
*Recordings*: For imaging experiments, a recording obtained from SciScan on OS1 or OS2 will generate a folder that starts with the current data and time, followed by a user-input session name. This user-input name HAS to start as such:</br>
*m1207-20180918-03*</br>
The resulting folders and files produced by SciScan will then look like this:</br>
*20180918_12_53_42_m1207-20180918-03*. </br>

*Zstacks*: For saving zstacks of your recording, add _zstack after the session name, such that each folder and file will be named like:</br>
*20180918_12_53_42_m1207-20180918-03_zstack*.

*Overview_images*: If you save overview images using the ThorCam, the files should be named:
*m1207-20180918-03_cam*.

#### Importing SciScan Files to Matlab
There are three useful functions for loading SciScan files into MATLAB. ```loadSciScanStack``` can be used for loading images, ```getSciScanMetaData```to load imaing metadata, and ```loadMeanZStack``` to load a zstack where each plane is averaged over frames. Type ```help nameOfFunction```in the MATLAB command line to see input options for the respective functions.

## sData
sData is a common MATLAB struct nomenclature used in the lab. It is short for sessionData and contains all preprocessed data as well as metadata from a recording session. The rational behind having sData as a MATLAB struct class is for simplicity when including data for publishing and for ease of use. 

See *sData_template.m* for the nomenclature used. If you are recording a signal that hasn't yet been recorded in the lab, this should be added to the sData template. Notice that you should only add new fields if you have something of what we can refer to as "recorded" data. See below. You suggest a new field by making a GitHub commit - and there after Eivind and Andreas will start a heated debate with you about whether the chosen name for a struct field is the most appropriate one ( ;-) ). 

You are only **required** to add the new fields to the following sData fields:</br>
sData.mouseInfo</br>
sData.sessionInfo</br>
sData.imdata</br>
sData.daqdata</br>
sData.ephysdata</br>
(or potentially if you have a new field we should add to sData).

You should **not** add new fields to the following sData fields:</br>
sData.behavior</br>
sData.trials</br>
sData.stats</br>

We might change this practice later, but in essence if we were to add all fields we make in behavior, trials and stats we would not be doing much else than adding fields.

### Tips on writing functions
Because all data is stored within sData, a good tips is to use sData as the only input and / or output to functions. Extract the variables that you need in the begining of the function for easier changes in the future if needed. Here is an example:

```
function sData = calc_lickRate(sData)

% Get relevant field from sData
lick_signal = sData.daqdata.lickSignal;

% PARAMETERS
window_size = 5; % bins

% Init vars
lick_rate = [];

% Calculate lick rate
% ...

% Add new variable to sData
sData.behavior.lickRate = lick_rate;
 
end
```