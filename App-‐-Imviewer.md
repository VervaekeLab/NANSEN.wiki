# Imviewer

The Imviewer is an app for visualising images and videos. It is inspired by ImageJ / Fiji and provides a user-friendly viewer for 3D, 4D and 5D image stacks in MATLAB. It supports virtual (memory-efficient) loading, multi-channel and multi-plane data, and an extensible plugin system.

## Opening the Imviewer

You can open the Imviewer from the MATLAB command window:

```matlab
% Open a file browser to select a TIFF or AVI file
imviewer.App

% Open a specific file
imviewer.App('/path/to/recording.tif')

% Open a variable from the workspace (e.g. a 3D array)
imviewer.App(imageData)

% Open an existing ImageStack object
imviewer.App(myImageStack)

% Open an empty viewer (accepts drag-and-drop)
imviewer.App([])
```

You can also open the Imviewer from the Nansen session table by running an action that opens a session's image data.

## App Layout

The Imviewer window has the following components:

| Component | Location | Description |
|-----------|----------|-------------|
| **Image Display** | Centre | The main image axes showing the current frame |
| **Image Toolbar** | Top-left overlay | Brightness, zoom and pan tools (hover to reveal, or pin) |
| **App Toolbar** | Top-right overlay | Load frames, plugins, settings, maximize and help |
| **Playback Bar** | Bottom | Frame slider, play/pause, playback speed, and channel indicators |
| **Info Field** | Bottom-left | Current frame number, image resolution, and cursor coordinates |
| **Thumbnail Panel** | Left side (toggle) | Quick-access thumbnails for projection and filter modes |

<!-- screenshot: imviewer-layout -->
*Imviewer window with an image loaded, showing the image toolbar pinned, the playback bar at the bottom, and the opened thumbnail panel on the left side.*

<picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/imviewer/imviewer_illustration_dark.png">
    <source media="(prefers-color-scheme: light)" srcset="images/imviewer/imviewer_illustration_light.png">
    <img alt="imviewer-overview" src="images/imviewer/imviewer_illustration_light.png" title="Imviewer-overview">
</picture>

## Navigating Images

### Frame Navigation

| Action | Control |
|--------|---------|
| Next frame | Right arrow or scroll down |
| Previous frame | Left arrow or scroll up |
| Jump 5 frames forward | Shift + Right arrow |
| Jump 5 frames back | Shift + Left arrow |
| Play / pause | `p` |
| Increase playback speed (2x) | Shift + `` ` `` (backtick) |
| Decrease playback speed (2x) | `` ` `` (backtick) |

### Zooming and Panning

| Action | Control |
|--------|---------|
| Zoom in | `z`, or Shift + scroll up |
| Zoom out | `Z` (Shift+z), or Shift + scroll down |
| Pan image | Ctrl/Alt + arrow keys |
| Jump to quadrant (top-left, top-right, bottom-left, bottom-right) | Shift + `1` / `2` / `3` / `4` |
| Reset zoom (fit to window) | Shift + `0` |
| Grow window | Up arrow |
| Shrink window | Down arrow |
| Maximize window | Shift + Up arrow |
| Restore window | Shift + Down arrow |

The Image Toolbar (top-left) also provides dedicated **Zoom In**, **Zoom Out** and **Pan** pointer tools that you can activate by clicking.

When zoomed in, a small zoom outline appears in the corner of the image showing your current viewport relative to the full image.

<!-- screenshot: imviewer-zoomed -->
<div align="center"><img src="images/imviewer/2-imviewer-zoom.png" alt="2-imviewer-zoomed" width="500px" style="max-width: 500px;"></div>

## Brightness and Contrast

Press `c` to show the brightness slider overlay. Each channel gets its own range slider with **Low** and **High** handles for adjusting the display limits.

| Action | Control |
|--------|---------|
| Toggle brightness slider | `c` |
| Auto-adjust limits | Click the **Auto** button on the slider |

The brightness controls affect only the display &mdash; the underlying data is not modified.

### Colormaps

Right-click the image and select **Set Colormap** to choose from a range of colormaps including Viridis, Magma, Gray, Copper, Bone, and many others from the cmocean and ColorBrewer families.

## Image Display Modes

The Imviewer supports several ways to view your data beyond single-frame display.

### Projections

| Key | Projection |
|-----|-----------|
| `n` | Average projection of all frames |
| `m` | Maximum projection of all frames |
| `b` | Brightness-enhanced average (with CLAHE filtering) |

These projections are computed on demand and cached. Press the same key again to return to single-frame view.

### Binning

Hold Shift when pressing `n` or `m` to toggle moving-average or moving-maximum binning, which averages or takes the maximum across a sliding window of frames centred on the current frame. The bin size is configurable in settings (default: 9 frames).

### Volume Display (Multi-Plane Data)

For volumetric image stacks with multiple z-planes, the Imviewer offers three display modes (configurable via settings or right-click menu):

- **Single Plane** &mdash; Show one plane at a time
- **Plane Projection** &mdash; Project across planes
- **Plane Montage** &mdash; Tile all planes in a grid

## Multi-Channel Data

When viewing multi-channel image stacks, the Imviewer displays channels as colour overlays. Channel indicators appear in the playback bar at the bottom.

| Action | Control |
|--------|---------|
| Select channel 1&ndash;4 | `1` / `2` / `3` / `4` |
| Show all channels | `0` |
| Toggle individual channel on/off | Alt + `1` / `2` / `3` / `4` |
| Toggle all channels | Alt + `0` |

Each channel has its own brightness slider and default colour assignment. Right-click a channel indicator in the playback bar to change its display colour.

<!-- screenshot: imviewer-multichannel -->
<div align="center"><img src="images/imviewer/3-imviewer-dual-channel.png" alt="3-imviewer-dual-channel"  width="500px" style="max-width: 500px;"></div>

## Context Menu

Right-click the image to access the full context menu:

| Menu Item | Description |
|-----------|-------------|
| **Set Colormap** | Choose display colormap |
| **Show Scalebar** | Toggle a spatial scalebar overlay |
| **Edit Stack Properties** | Edit image stack metadata (pixel size, sample rate, dimension order) |
| **Calculate Projection** | Compute projections (average, max, etc.) |
| **Filter Images** | Apply spatial filters to the displayed image |
| **Downsample Stack** | Create a spatially downsampled copy (mean or max binning) |
| **Align Images** | Open alignment plugins (NoRMCorre, FlowRegistration) |
| **Open Roimanager** | Launch the [ROI Manager](App-‐-Roimanager) plugin |
| **Open RoiClassifier** | Launch the [ROI Classifier](App-‐-Roi-Classifier) plugin |
| **Link to Another Viewer** | Synchronise frame number with another open viewer |
| **Load Images** | Load additional frames into memory |
| **Save / Export** | Save or export the current image or the full stack |

## Virtual vs In-Memory Stacks

By default, the Imviewer loads image stacks in **virtual mode** &mdash; only the frames you request are read from disk, keeping memory usage low. This is indicated visually in the playback bar.

You can load frames into memory for faster playback using the **Load Frames** button in the app toolbar or **Load Images** in the context menu. Settings control how many frames are loaded and whether they replace the virtual stack or are added alongside it:

- **Dynamic cache** &mdash; Automatically caches recently viewed frames (default: 1000 frames)
- **Load to memory** &mdash; Explicitly load a range of frames with options to add to memory, replace the stack, or open in a new window

## Drag and Drop

The Imviewer supports drag-and-drop in two ways:

1. **Drop files** onto an empty Imviewer window to open them
2. **Drag the current image** from one Imviewer instance to another (via the thumbnail in the corner)

You can also paste files from the clipboard with Ctrl+V / Cmd+V.

## Plugins

The Imviewer has a plugin architecture that extends its functionality. Access plugins from the **Plugin** button in the app toolbar or the right-click context menu.

### Available Plugins

| Plugin | Description |
|--------|-------------|
| [**ROI Manager**](App-‐-Roimanager) | Draw, edit and manage regions of interest. Includes tools for polygon drawing, freehand tracing, autodetection and classification. |
| [**ROI Classifier**](App-‐-Roi-Classifier) | Dedicated interface for classifying ROIs as accepted, rejected or undecided. |
| **ROI Signal Video** | Create videos with ROI signal traces overlaid on the imaging data. |
| **NoRMCorre** | Non-rigid motion correction for image alignment. |
| **FlowRegistration** | Optical flow-based image registration. |

<!-- screenshot: imviewer-with-rois -->

*Imviewer with the ROI Manager plugin active, showing ROI outlines overlaid on an average projection image.*
<div align="center"><img src="images/imviewer/4-imviewer-roimanager.png" alt="4-imviewer-roimanager" width="500px" style="max-width: 500px;"></div>

## Linking Viewers

You can synchronise the frame position of two or more viewer windows. Right-click and select **Link to Another Viewer** to link the current Imviewer to another open instance. A blinking green indicator shows that the viewers are linked.

This is useful for comparing raw and processed recordings, or for viewing the same data alongside a signal viewer.

## Settings

Click the **Settings** button (gear icon) in the app toolbar to open the settings editor. Settings are organised into four groups:

| Group | Key Settings |
|-------|-------------|
| **Image Display** | Colormap, brightness limits, auto-adjustment tolerance, volume display mode, moving bin size |
| **Virtual Data** | Dynamic cache on/off, cache size, number of frames to load, load target |
| **Interaction** | Scroll sensitivity, zoom factor, pan factor, touchpad jitter correction |
| **App Layout** | Show/hide header and footer, image toolbar location, window scale factors |

Settings are saved automatically when you close the viewer and restored the next time you open it.

## Keyboard Shortcut Reference

| Key | Action |
|-----|--------|
| `p` | Play / pause |
| Left / Right arrow | Previous / next frame |
| Shift + Left / Right | Jump 5 frames |
| Up / Down arrow | Grow / shrink window |
| Shift + Up / Down | Maximize / restore window |
| `z` / `Z` | Zoom in / out |
| Shift + scroll | Zoom in / out |
| Ctrl/Alt + arrows | Pan image |
| Shift + `1`&ndash;`4` | Jump to image quadrant |
| Shift + `0` | Reset zoom |
| `1`&ndash;`4` | Select channel |
| `0` | Show all channels |
| Alt + `1`&ndash;`4` | Toggle channel |
| `n` | Average projection |
| `m` | Maximum projection |
| `b` | Brightness-enhanced average |
| `c` | Toggle brightness slider |
| `u` | Refresh image display |
| `` ` `` / Shift + `` ` `` | Slower / faster playback |
| Ctrl/Cmd + Z | Undo |
| Ctrl/Cmd + Shift + Z | Redo |
| Ctrl/Cmd + V | Paste file from clipboard |

<!-- screenshot: imviewer-projections -->
*Side-by-side comparison showing the average projection (`n`) and maximum projection (`m`) modes.*
![5-imviewer_avg-max](images/imviewer/5-imviewer_avg-max.png)


## See Also

- [ROI Manager](App-‐-Roimanager) &mdash; ROI creation and management plugin
- [ROI Classifier](App-‐-Roi-Classifier) &mdash; Dedicated ROI classification app
- [ImageStack](ImageStack) &mdash; The data structure underlying image data in Nansen
- [Keyboard Shortcuts](Keyboard-Shortcuts) &mdash; Full shortcut reference for all apps
