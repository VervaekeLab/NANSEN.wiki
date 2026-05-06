<!-- # This is a hidden header -->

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

Alternatively, download the MLTBX file from [FileExchange](https://www.mathworks.com/matlabcentral/fileexchange/182593?download=true) and install manually.

## Downloading a demo project
After NANSEN is installed, run:
``` matlab
nansen_tutorial
```

Select **`Nansen - Two-photon Quickstart`** in the popup-dialog and wait while the demo project is downloaded and added to NANSEN.

After the project is added, you should see the following window:

![1-nansen-window](images/two_photon_tutorial/1-nansen-window.png)

> [!TIP]
> To learn more about the NANSEN dashboard, check out the [Basic Concepts](https://github.com/VervaekeLab/NANSEN/wiki/Basic-Concepts) and the [Session Table](https://github.com/VervaekeLab/NANSEN/wiki/Session-Table) pages of this Wiki.

## Two-Photon Data Processing with NANSEN
[(Back to top)](#tutorial---two-photon-quickstart) 

This section will describe how to do the following:
1. [Download raw data](#download-raw-data)
2. [Configure and run motion correction](#configure-and-run-motion-correction)
3. [Run auto segmentation](#run-auto-segmentation)
4. [Manually add, edit and remove RoIs](#manually-add-edit-and-remove-rois)
5. [Classify / curate RoIs](#classify--curate-rois)
6. [Extract RoI signals](#extract-roi-signals)
7. [Compute Delta F over F](#compute-delta-f-over-f)
8. [Deconvolve Delta F over F](#deconvolve-delta-f-over-f)

### General tips before you start
 - Always make sure the correct session is **selected (highlighted)** in the session table before running any menu action.
 - When settings panels or pop-up windows are open, close or save them before continuing, as they can block further operations.
 - To check whether NANSEN is busy, look at the status bar at the bottom of the window (**Status: running task "..."**) or the window title bar, which shows **(busy)** or **(idle)**. If the interface appears unresponsive, try closing any previously opened windows (imviewer, RoiManager, etc.) before retrying.

### Download raw data
[(Back to contents)](#two-photon-data-processing-with-nansen)

Select the example session and select **`Data`** &#8594; **`Download Demo Data`** from the menu. This will download a 500MB example file that can be used as a toy example in the steps that follow. A progress bar will appear while downloading, and a task-completed message will appear in MATLAB's command window when it finishes.

![2-download-data](images/two_photon_tutorial/2-download-data.png)

You can now view the example data in the imviewer app by selecting **`Data`** &#8594; **`Open in Viewer`** &#8594; **`Two Photon Raw Images`**. To learn more about the imviewer app, see [this wiki page](https://github.com/VervaekeLab/NANSEN/wiki/App-%E2%80%90-Imviewer)

![3-view-data](images/two_photon_tutorial/3-view-data.png)

> [!NOTE]
> The example images in this tutorial use a custom colormap and adjusted brightness/contrast settings. Right click in the image to open the context menu for changing color maps and use the keyboard shortcut "c" to open sliders for adjusting contrast and brightness.

### Configure and run motion correction
[(Back to contents)](#two-photon-data-processing-with-nansen) 

To run a standard motion-correction workflow, select **`Process`** &#8594; **`Motion Correction`** &#8594; **`Motion Correction (NoRMCorre)`** &#8594; **`Nonrigid (4x4)`** from the menu.

This will initialize motion correction on the raw data using [NoRMCorre](https://github.com/flatironinstitute/NoRMCorre) with preset options that runs non-rigid motion correction by splitting the FOV into a grid of 4 by 4 patches.

The motion correction will start and progress will be displayed in MATLAB's command window. Processing time depends on your system but typically takes 2–5 minutes. When it finishes, you will see the following message in the command window:

```
Task completed: normcorre
```

> [!TIP]
> On some systems this process will start a parallel environment and appear to do nothing for a long time. If you experience this, in MATLAB, go to **`HOME`** &#8594; **`Parallel`** &#8594; **`Select Parallel Environment`** and choose the **Threads** option.

You can then open the newly corrected images by selecting **`Data`** &#8594; **`Open in Viewer`** &#8594; **`Two Photon Motion Corrected`** from the menu. To evaluate the effect of motion correction, place the raw data and the motion-corrected data side by side and create an average projection for each (press the `n` key when the imviewer is in focus). The motion-corrected average projection should appear sharper than the original. You can also scroll through the video to see the result — the motion-corrected video should appear more stable.

![4-compare-motion-corrected](images/two_photon_tutorial/4-compare-motion-corrected.png)


#### Configuring motion correction
It is also possible to interactively explore different motion-correction algorithms and change their parameters. Currently, two methods are included in NANSEN: 
- FlowRegistration
- NoRMCorre

Each of these methods is available in the menu under **`Process`** &#8594; **`Motion Correction`**. To configure parameters, use the [options mode](https://github.com/VervaekeLab/NANSEN/wiki/Keyboard-Shortcuts#menu-options-session-methods) when selecting a method. To activate options mode, select **`Mode`** &#8594; **`Preview (Shift)`** or press Shift once before opening the motion-correction menu. An ellipsis (...) should appear next to the menu items. Then click the desired method (e.g., **`FlowRegistration`** or **`NoRMCorre`** &#8594; **`Nonrigid (4x4)`**). On MATLAB R2025a or later, pressing Shift after the menu is already open will not activate the mode. The raw images will open in the imviewer together with a settings panel where you can change the motion-correction parameters.

*The screenshot below shows the NoRMCorre Options Mode interface. For a full explanation of these settings, see the [NoRMCorre Options Editor](https://github.com/VervaekeLab/NANSEN/wiki/Options-Editor-(NoRMCorre)).*

![5-motion-correction-options](images/two_photon_tutorial/5-motion-correction-options.png)

> [!TIP]
> To get an overview of a method and its parameters, select **`Mode`** &#8594; **`Help (h)`** or press `h` once before opening the method menu. When Help mode is active, **(h)** should appear next to the menu item label.

To learn more about the parameters, please refer to the documentation of each respective method. Some of the options are however specific to NANSEN, in particular the options found under the **`Preview`** tab allows you to test different parameters on a subset of the image frames. This is especially useful for exploring parameters on large image stacks which might need custom parameters for optimal correction.

### Run auto segmentation
[(Back to contents)](#two-photon-data-processing-with-nansen) 

When the data is motion corrected, we can run autosegmentation to identify RoIs for neuronal cell bodies in the image.
Currently three methods for running autosegmentation are included in NANSEN: 
- EXTRACT
- Suite2p (MATLAB version)
- Quicky — a fast, custom NANSEN-built method optimized for Thy1 data from our lab.

In our experience, EXTRACT is a very powerful method for accurately detecting RoIs. Choose **`Process`** &#8594; **`Autosegmentation`** &#8594; **`Extract (Autosegmentation)`** from the menu. As before, progress is displayed in MATLAB's command window. The process should take a few minutes (~2–5 minutes), and when finished you can visualize the results in the [RoiManager app](https://github.com/VervaekeLab/NANSEN/wiki/App-%E2%80%90-Roimanager). To open the RoiManager, choose **`Process`** &#8594; **`Roi Curation`** &#8594; **`Open Roi Manager`** from the menu. A dialog called **Select Roi Set** will appear — select the EXTRACT RoI set to load it into the RoiManager.

<img width="1289" alt="6-roimanager" src="https://github.com/user-attachments/assets/a009f947-bbe8-410b-ae87-33404da7a547">

In the RoiManager it is possible to interactively add, remove and edit RoIs as well as view RoI signals while scrolling through the video. To learn more about the features of the RoiManager, see the RoiManager wiki page.

> [!NOTE]
> The short duration of this demo video may affect segmentation performance, though results should still be impressive. You can expect better performance with longer videos.

To illustrate how NANSEN quickly lets you try out and compare multiple different methods, select **`Process`** &#8594; **`Autosegmentation`** &#8594; **`Quicky (autosegmentation)`** &#8594; **`Soma`** from the menu and open the results in the RoiManager again. When the **Select Roi Set** dialog appears this time, two options will be listed — select the **Quicky** RoI set to view those results.


### Manually add, edit and remove rois
[(Back to contents)](#two-photon-data-processing-with-nansen) 

Use the [RoiManager app](https://github.com/VervaekeLab/NANSEN/wiki/App-%E2%80%90-Roimanager) to manually curate rois after autosegmentation. In RoiManager, you can add missing rois, edit roi boundaries, and remove incorrect rois before proceeding to signal extraction.

For detailed instructions, see the [RoiManager wiki page](https://github.com/VervaekeLab/NANSEN/wiki/App-%E2%80%90-Roimanager).


### Classify / curate rois
[(Back to contents)](#two-photon-data-processing-with-nansen) 

To classify rois, open the [RoiClassifier app](https://github.com/VervaekeLab/NANSEN/wiki/App-%E2%80%90-Roi-Classifier) by selecting  **`Process`** &#8594; **`Roi Curation`** &#8594; **`Open Roi Classifier`**  from the menu (remember to select the session first). The RoiClassifier displays an image of all the identified RoIs in a grid and provides options for sorting according to different criteria as well as multi-selecting and setting a classification state.

In the screenshot below, the first row of RoIs all look good, and they are marked as "Accepted". On the bottom row a few of the RoIs appear to include two cells and they are marked as "Rejected". 
<img width="1285" alt="7-roiclassifier" src="https://github.com/user-attachments/assets/e1fc3a0b-d9ba-4e39-a693-768b606c4ff1">

For step-by-step guidance, see the [RoiClassifier wiki page](https://github.com/VervaekeLab/NANSEN/wiki/App-%E2%80%90-Roi-Classifier).

### Extract roi signals
[(Back to contents)](#two-photon-data-processing-with-nansen) 

As you might have noticed from the previous steps, it is now possible to have multiple sets of rois. Signal extraction is a two-step process:

**Step 1: Select which RoI set to use**

First, we need to select which set of rois to use for signal extraction. With the session selected, choose **`Process`** &#8594; **`Signal Extraction`** &#8594; **`Select Roi For Signal Extraction`** from the menu.

**Step 2: Run signal extraction**

After selecting the RoI set, we can now extract the signals. Select **`Process`** &#8594; **`Signal Extraction`** &#8594; **`Extract Signals`** (again, with the session selected). As we discussed in the section on motion correction, use **`Mode`** &#8594; **`Preview (Shift)`** or press Shift once before opening the signal-extraction menu to open the interactive viewer where parameters can be changed.

### Compute Delta F over F
[(Back to contents)](#two-photon-data-processing-with-nansen)
To compute Delta F over F, select **`Process`** &#8594; **`Signal Extraction`** &#8594; **`Compute Delta F over F`** from the menu (with the session selected). Again, use Help mode (`h`) or Preview mode (Shift) if you want to learn more about the available options or explore the parameters. In the interactive view, you can select individual rois and change the parameters to see how that will influence the result.

![9-dff](https://github.com/user-attachments/assets/3f0a93fb-2fec-4c6b-8231-2c5e1ba2e6c7)

After running the DFF calculator, the signals can also be viewed by selecting **`Data`** &#8594; **`Open in Viewer`** &#8594; **`View Dff`** from the menu.

### Deconvolve Delta F over F
[(Back to contents)](#two-photon-data-processing-with-nansen) 

The final standard step in a calcium-imaging pipeline is deconvolution of Delta F over F signals. At the moment, the only option is the deconvolution from CaImAn, but we hope to add more later. As before, ensure the session is selected, then choose:
**`Process`** &#8594; **`Deconvolution`** &#8594; **`Deconvolution Caiman`**

## Locating Files
The different steps of the pipeline produces intermediate and final results. The files are stored in a session folder, and you can interact directly with the files in the **File Viewer** tab.

![Screenshot 2024-12-13 at 12 25 38](https://github.com/user-attachments/assets/c9c20282-581f-406f-a8da-4e8d7d977179)


## Summary
This tutorial has covered how NANSEN can be used for interactively running a standard two-photon calcium imaging pipeline. It shows how it is possible to fine-tune parameters, select different methods for running individual steps and compare the results in order to find the best settings for the data at hand.

This is just the start though. NANSEN is built around the concept of modularity, and provides templates for defining your own session methods and file-reading routines. The core idea is that you should be able to use NANSEN as an interactive data manager, and combine community developed processing tools with your own custom methods in order to create a highly efficient and customisable data management and analysis platform.
