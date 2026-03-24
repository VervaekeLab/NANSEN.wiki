# ROI Classifier

The ROI Classifier is an interactive app for reviewing and classifying regions of interest (ROIs) from calcium imaging data. It displays ROIs as a tiled montage, allowing you to quickly inspect and label each ROI as accepted, rejected, or unresolved.

---

## Opening the App

The ROI Classifier can be launched from the **NANSEN Session Browser** by right-clicking a session and selecting the ROI classification pipeline step, or programmatically:

```matlab
roiclassifier.App(roiGroup)
```

---

## Interface Overview

<!-- Screenshot 1: Full app window showing the tiled montage, toolbar, and scrollbar -->

<img width="1361" alt="1-roiclassifier-overview" src="images/roiclassifier/1-roiclassifier-overview.png" />


The app has three main areas:

- **Toolbar** — controls for classification mode, display filters, image type, and grid layout
- **Tile Grid** — a montage of ROI images, one tile per ROI
- **Scrollbar** — navigate through ROIs when there are more than the grid can show

Each tile shows a small image patch centered on the ROI. The tile border is color-coded by classification state:

| Color | State |
|-------|-------|
| Light gray | Unclassified |
| Green | Accepted |
| Red | Rejected |
| Blue | Unresolved |

---

## Navigating ROIs

### Scrolling through the montage

Use the **scrollbar** on the right or the **mouse scroll wheel** to move through the ROI list. You can also use keyboard shortcuts:

| Key | Action |
|-----|--------|
| `↓` | Move to next row (or next ROI if one is selected) |
| `↑` | Move to previous row (or previous ROI if one is selected) |
| `Shift + ↓` | Next page |
| `Shift + ↑` | Previous page |
| `←` / `→` | Select previous / next ROI |

### Selecting ROIs

Click a tile to select it. The selected ROI is highlighted. You can then classify it or inspect it further.

### Filtering the view

Use the **Show** dropdown in the toolbar to filter which ROIs are displayed:

| Show filter | Description |
|-------------|-------------|
| Unclassified | Only ROIs not yet reviewed |
| Accepted | Only accepted ROIs |
| Rejected | Only rejected ROIs |
| Unresolved | Only unresolved ROIs |
| All | All ROIs regardless of state |

This is useful for quickly reviewing all unclassified ROIs, or for auditing accepted ones.

### Sorting ROIs

Use the **Sort By** dropdown to reorder ROIs by a computed statistic (e.g., area, brightness, eccentricity). This can help you work through ROIs more systematically.

---

## Classifying ROIs

<!-- Screenshot 2: Close-up of the tile grid showing color-coded tiles — some teal (accepted), some red (rejected), one blue (unresolved), a few gray (unclassified). A tile should be visibly selected. -->

<img width="1361" alt="2-classification" src="images/roiclassifier/2-classification.png" />


### Classification modes

The **Classification** dropdown sets which label will be applied when you click a tile:

| Label | Keyboard shortcut |
|-------|------------------|
| Accepted | `1` |
| Rejected | `2` |
| Unresolved | `3` |
| Cycle | `0` (cycles through Accepted → Rejected → Unresolved → Unclassified) |

### Classifying a single ROI

1. Select a tile by clicking it
2. Press `1`, `2`, or `3` to apply a classification — the tile border updates immediately

Or:

1. Set the **Classification** dropdown to the desired label
2. Click tiles to apply that label

### Classifying multiple ROIs at once

Select a classification mode from the **Classification** dropdown, then click through tiles to label them one by one. The most efficient workflow is:

1. Set **Show** to **Unclassified** so only unreviewed ROIs are visible
2. Set **Classification** to **Accepted**
3. Click through ROIs that look good — they will disappear from view as they are classified
4. Switch **Classification** to **Rejected** and repeat for bad ROIs

### Undoing changes

| Action | Shortcut |
|--------|----------|
| Undo | `Cmd+Z` / `Ctrl+Z` |
| Redo | `Cmd+Shift+Z` / `Ctrl+Shift+Z` |

---

## Display Options

### Image type

Use the **Image** dropdown to switch between different image representations of each ROI, such as average fluorescence, max projection, or current frame. Shortcut: `Cmd/Ctrl + 1/2/3...` to switch image types by index.

### ROI outlines

Toggle ROI boundary outlines on and off with:
- The **outline button** in the toolbar
- `Shift+S` or `Space`

Outlines help confirm that the displayed image patch matches the actual ROI boundary.

### Grid and image size

| Control | Purpose |
|---------|---------|
| **Grid Size** dropdown | Number of tiles to show (e.g., 3×3, 5×5) |
| **Image Size** dropdown | Scale of each tile image |

Larger grids let you review more ROIs at once; larger image sizes give more visual detail per ROI.

---

## Saving

Press the **Save** button in the toolbar, or use `Cmd+S` / `Ctrl+S`, to save the current classification to file. Classifications are stored alongside the ROI data and used in downstream analysis steps.

---

## Keyboard Shortcut Reference

| Key | Action |
|-----|--------|
| `1` | Classify as Accepted |
| `2` | Classify as Rejected |
| `3` | Classify as Unresolved |
| `0` | Cycle classification |
| `←` / `→` | Select previous / next ROI |
| `↑` / `↓` | Scroll up / down |
| `Shift + ↑/↓` | Previous / next page |
| `Space` / `Shift+S` | Toggle ROI outlines |
| `Cmd/Ctrl+A` | Select all ROIs |
| `Cmd/Ctrl+S` | Save classification |
| `Cmd/Ctrl+Z` | Undo |
| `Cmd/Ctrl+Shift+Z` | Redo |
| `Shift + 0–3` | Change **Show** filter |
| `Cmd/Ctrl + 1–9` | Switch image type |
