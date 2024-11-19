<!-- # This is a hidden header -->

# Tutorial - Two-photon Quickstart

This tutorial will walk through the steps of:
1. [Installing NANSEN](#installing-nansen)
2. [Downloading a demo project](#downloading-a-demo-project)
3. [Running through a typical Two-Photon data processing pipeline](#two-photon-data-processing-with-nansen)

## Installing NANSEN
Install NANSEN by going to the Addon-Explorer in MATLAB. 
- In the Home menu, select [**`Add-Ons`** &#8594; **`Get Add-Ons`**](https://github.com/openMetadataInitiative/openMINDS_MATLAB#detailed-installation-instructions) (external example)
- Search for NANSEN
- Select "NANSEN - Neuro Analysis Software Ensemble"
- Press the "Add" button

Alternatively, download the MLTBX file from [FileExchange](https://se.mathworks.com/matlabcentral/mlc-downloads/downloads/nansen/6f443523-768e-463b-ad83-274bc37730ec/packages/mltbx) and install manually.

## Downloading a demo project
After NANSEN is installed, run:
``` matlab
nansen_tutorial
```

Select **`Nansen - Two-photon Quickstart`** in the popup-dialog and wait while the demo project is downloaded and added to NANSEN.

After the project is added, you should see the following window:
<img width="1257" alt="1-nansen-window" src="https://github.com/user-attachments/assets/dbea5607-8488-421a-8319-251476583299">

To learn more about the NANSEN session browser, check out the [Basic Concepts](https://github.com/VervaekeLab/NANSEN/wiki/Basic-Concepts) and the [Session Table](https://github.com/VervaekeLab/NANSEN/wiki/Session-Table) pages of this Wiki.

## Two-Photon Data Processing with NANSEN
[(Back to top)](#tutorial---two-photon-quickstart) 

This section will describe how to do the following:
1. [Download raw data](#download-raw-data)
2. [Configure and run motion correction](#configure-and-run-motion-correction)
3. [Run auto segmentation](#run-auto-segmentation)
4. [Manually add, edit and remove rois](#manually-add-edit-and-remove-rois) 
5. [Classify / curate rois](#classify--curate-rois)
6. [Extract roi signals](#extract-roi-signals) 
7. [Compute Delta F over F](#compute-delta-f-over-f) 
8. [Deconvolve Delta F over F](#deconvolve-delta-f-over-f) 


### Download raw data
[(Back to contents)](#two-photon-data-processing-with-nansen) 

Select the example session and select **`Data`** &#8594; **`Download Demo Data`** from the menu. This will download a 500MB example file that can be used as a toy example in the steps that follow.
![2-download-data](https://github.com/user-attachments/assets/0eed4a59-d153-4ffb-9889-9efe9e0ba9bd)

You can now view the example data in the imviewer app by selecting **`Data`** &#8594; **`Open`** &#8594; **`Two Photon Raw Images`**. To learn more about the imviewer app, see [this wiki page](https://github.com/VervaekeLab/NANSEN/wiki/App-%E2%80%90-Imviewer)
![3-view-data](https://github.com/user-attachments/assets/034ae555-13f1-4d40-a014-063936fc7676)

### Configure and run motion correction
[(Back to contents)](#two-photon-data-processing-with-nansen) 

From the menu, select **`Process`** &#8594; **`Motion Correction`** &#8594; **`Motion Correction (NoRMCorre)`** &#8594; **`Nonrigid (4x4)`**

This will initialise motion correction on the raw data using [NoRMCorre](https://github.com/flatironinstitute/NoRMCorre) with preset options that runs non-rigid motion correction by splitting the FOV in grid of 4 by 4 patches.

The motion correction will start and the progress will be displayed in MATLAB's command window. The process should take a few minutes, and when it finishes, you can open the newly corrected images by selecting  **`Data`** &#8594; **`Open`** &#8594; **`Two Photon Motion Corrected`** from the menu. We can now place the raw data and the motion corrected data side by side and create an average projection to visualise the result of motion correction. It is of course also possible to scroll through the video to see the result.

<img width="1245" alt="4-compare-motion-correction" src="https://github.com/user-attachments/assets/eb4d8cbd-5f89-46eb-98e4-eee11ae43ab7">

#### Configuring motion-correction
It is also possible to interactively explore different motion-correction algorithms and parameters. Currently two methods are included in NANSEN: 
- FlowRegistration
- NoRMCorre

Each of these methods are available in the menu under **`Process`** &#8594; **`Motion Correction`**. In order to configure parameters for a method, you can hold down the shift button while browsing the menu. [An ellipsis (...)](https://github.com/VervaekeLab/NANSEN/wiki/Keyboard-Shortcuts#menu-options-session-methods) will appear next to the menu options and when you press one of the options, the raw images will open in the imviewer together with a settings panel where you can change the motion correction parameters:

<img width="1245" alt="5-motion-correction-settings" src="https://github.com/user-attachments/assets/62592d06-78a9-47df-97bf-8654167445a9">

To learn more about the parameters, please refer to the documentation of each respective method. Some of the options are however specific to NANSEN, in particular the options found under the **`Preview`** tab allows you to test different parameters on a subset of the image frames. This is especially useful for exploring parameters on large image stacks which might need custom parameters for optimal correction.

### Run auto segmentation
[(Back to contents)](#two-photon-data-processing-with-nansen) 

When the data is motion-corrected, we can run autosegmentation to identify RoIs for neuronal cell bodies in the image.
Currently three methods for running autosegmenation are included in NANSEN: 
- EXTRACT
- Suite2p (MATLAB version)
- Quicky (A quick and custom nansen builtin that worked well for thy-1 data from our lab)

In our experience, EXTRACT is a very powerful method for accurately detecting rois. To run autosegmentation, select **`Process`** &#8594; **`Autosegmentation`** &#8594; **`Extract (Autosegmentation)`** from the menu. As before, progress is displayed in MATLAB's command window. The process should take a few minutes, and when finished you can visualise the results in the [Roimanager app](https://github.com/VervaekeLab/NANSEN/wiki/App-%E2%80%90-Roimanager) by selecting **`Process`** &#8594; **`Curation`** &#8594; **`Open Roi Manager`** from the menu.

<img width="1289" alt="6-roimanager" src="https://github.com/user-attachments/assets/a009f947-bbe8-410b-ae87-33404da7a547">
In the roimanager it is possible to interactively add, remove and edit rois as well as look at the roi signals while also scrolling through the video. To learn more about the features of the roimanager, see the Roimanager wiki page.

As this is a very short video example, the performance of the method might not be ideal (although still impressive).

To illustrate how NANSEN quickly lets you try out and compare multiple different methods, select **`Process`** &#8594; **`Autosegmentation`** &#8594; **`Quicky (autosegmentation)`** &#8594; **`Soma`** from the menu and open the results in Roimanager again.


### Manually add, edit and remove rois
[(Back to contents)](#two-photon-data-processing-with-nansen) 


### Classify / curate rois
[(Back to contents)](#two-photon-data-processing-with-nansen) 


### Extract roi signals
[(Back to contents)](#two-photon-data-processing-with-nansen) 


### Compute Delta F over F
[(Back to contents)](#two-photon-data-processing-with-nansen) 


### Deconvolve Delta F over F
[(Back to contents)](#two-photon-data-processing-with-nansen) 
