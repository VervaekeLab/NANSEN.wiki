# Roimanager

The Roimanager is an app for visualising and interacting with regions of interest (ROIs) from two-photon calcium imaging data. It provides tools for drawing, editing and classifying ROIs, viewing extracted fluorescence signals, and running autosegmentation algorithms.

You can open the Roimanager as a standalone app or launch it from the Nansen session table (see [Two-photon Quickstart](Tutorial-‐-Two‐photon-Quickstart)).

## App Layout

The Roimanager window is divided into six panels:

| Panel | Location | Description |
|-------|----------|-------------|
| **Controls** | Left column | Settings panel with dropdown tabs for experiment info, ROI display, autosegmentation, signal extraction, and more |
| **Image Display** | Centre top | The main image viewer (Imviewer) showing your imaging data with ROI overlays |
| **Roi Manager** | Right column | A table listing all ROIs with their properties (ID, classification, area, etc.) |
| **Signal Viewer** | Centre bottom | Fluorescence traces for selected ROIs |
| **Roi Image** | Bottom right | Thumbnail view of the currently selected ROI |
| **Toolbar** | Bottom bar | Toggle buttons for showing/hiding the Signal Viewer and Roi Info panels |


<img width="1361" alt="1-roimanager-layout" src="images/roimanager/1-roimanager-layout.png" />


## Navigating the App

### Image Display

The centre panel is an embedded [Imviewer](App-‐-Imviewer) with all its standard navigation controls:

- **Scroll** through frames using the left/right arrow keys (hold Shift for larger steps)
- **Zoom** with `q` (zoom in) and `w` (zoom out)
- **Pan** with `y`, or use Alt+arrow keys when zoomed in
- **Play/pause** the video with `p`
- **Toggle projections:** `n` for average, `m` for maximum, `b` for brightness-enhanced average
- **Adjust brightness** by pressing `c` to show the brightness range slider

ROIs are overlaid on the image. Press **Space** to toggle ROI outline visibility.

### Controls Panel

The left panel contains a tabbed settings editor. Use the dropdown at the top to switch between:

- **Experiment Info** &mdash; Load/save ROIs, open image stacks, set sample rate, select active channel
- **Roi Display** &mdash; Toggle labels, outlines, neuropil masks, interior masking, and colour scheme. Filter ROIs by classification or ROI group
- **Autosegmentation** &mdash; Select and configure autosegmentation methods (EXTRACT, etc.)
- **Roi Curation** &mdash; Access the ROI classifier and set curation parameters
- **Signal Extraction** &mdash; Configure and run signal extraction, save extracted signals
- **DFF Options** &mdash; Configure ΔF/F computation parameters
- **Deconvolution** &mdash; Set deconvolution model and time constants
- **App Layout** &mdash; Adjust row heights and column widths of the panels

<img width="1361" alt="2-controls-roidisplay" src="images/roimanager/2-controls-roidisplay.png" />

### Roi Table

The right panel shows a table with one row per ROI. Click a row to select that ROI in the image and signal viewer. Use arrow keys to navigate up/down through the table. The table supports multi-selection for batch operations.

### Toolbar

The bottom toolbar has toggle buttons for **Signal Viewer** and **Roi Info** (thumbnail panel). Click these to show or hide the corresponding panels.

## Drawing and Editing ROIs

The Roimanager provides five pointer tools for creating and manipulating ROIs. Switch between them using keyboard shortcuts or the toolbar buttons in the Imviewer appbar.

### Pointer Tools

| Key | Tool | Description |
|-----|------|-------------|
| `s` | **Select** (arrow cursor) | Click to select ROIs. Drag to move them. Draw a selection rectangle to select multiple ROIs. Double-click a ROI to zoom in on it. |
| `d` | **Polydraw** (crosshair) | Click to place polygon vertices. Press `f` to finish and create the ROI. Press Escape to cancel. Press Backspace to remove the last vertex. |
| `t` | **Freehand / Trace** (dot cursor) | Click and drag to paint a ROI outline freehand. Press `f` to finish. Press Escape to cancel. |
| `a` | **Autodetect** (magic wand) | Hover over a cell body and click to automatically detect its outline. Use scroll wheel to adjust detection radius. Press `1`&ndash;`5` to switch detection mode. |
| `o` | **Circle** (crosshair) | Click to place a circular ROI. Press `g`/`h` to grow/shrink the radius (hold Shift for finer steps). |

*The screenshot below shows the autodetection tool.*

<img width="1361" alt="3-autodetect" src="images/roimanager/3-autodetect.png" />


### Editing Selected ROIs

Once you have selected one or more ROIs (using the Select tool or the table), you can modify them with keyboard shortcuts:

| Key | Action |
|-----|--------|
| `Arrow keys` | Move selected ROI(s) by 1 pixel. Hold Shift for 5-pixel steps. |
| `g` | **Grow** the selected ROI(s) |
| `h` | **Shrink** the selected ROI(s) |
| `i` | **Improve** the selected ROI(s) using autodetection |
| `Backspace` / `Delete` | **Delete** the selected ROI(s) |
| `Shift+C` | **Connect** (merge outlines of) selected ROIs |
| `Ctrl/Cmd+A` | **Select all** ROIs |
| `Shift+Z` / `Ctrl+Shift+Z` | **Undo / Redo** ROI changes |

### Classifying ROIs

Press a number key while ROIs are selected to assign a classification:

| Key | Classification |
|-----|---------------|
| `0` | Unclassified |
| `1` | Accepted |
| `2` | Rejected |
| `3` | Undecided |

You can also set cell type labels with Shift+key:

- `Shift+E` &mdash; Excitatory
- `Shift+I` &mdash; Inhibitory
- `Shift+X` &mdash; Axon

Use the **Roi Display** tab in the Controls panel to filter which classifications are shown.

*ROI overlay showing ROIs with different classification colours (accepted, rejected, undecided).*

<img width="1361" alt="4-classification" src="images/roimanager/4-classification.png" />

## Viewing Signals

The Signal Viewer panel (bottom centre) displays the fluorescence time series for selected ROIs. Select a ROI in the image or table to see its signal.

### Signal Extraction

Before signals can be viewed, they must be extracted from the image stack. Configure extraction settings in the **Signal Extraction** tab of the Controls panel, then click "Save Signals..." to run extraction.

### ΔF/F and Deconvolution

The **DFF Options** tab lets you configure how raw fluorescence is converted to ΔF/F (change in fluorescence over baseline). The **Deconvolution** tab provides settings for spike inference, including:

- **Model type** &mdash; ar1, ar2, exp2, or autoar
- **Tau rise / Tau decay** &mdash; Time constants (in ms) controlled via sliders

Changes to DFF and deconvolution settings are applied interactively to the signal viewer.

*Signal Viewer panel showing fluorescence traces for 3 selected ROIs, with the ROI thumbnail panel visible on the right.*

<img width="1361" alt="5-signal-extraction" src="images/roimanager/5-signal-extraction.png" />


## Saving and Loading

- **Save ROIs:** `Ctrl+S` (or `Cmd+S` on Mac), or use the Controls panel &rarr; Experiment Info &rarr; SaveRois
- **Load ROIs:** Controls panel &rarr; Experiment Info &rarr; LoadRois
- When closing the app, you will be prompted to save any unsaved changes.

## See Also

- [Imviewer](App-‐-Imviewer) &mdash; The standalone image viewer
- [Roi Classifier](App-‐-Roi-Classifier) &mdash; Dedicated app for ROI classification
- [Keyboard Shortcuts](Keyboard-Shortcuts) &mdash; Full list of shortcuts for all apps
