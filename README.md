# CFT Visualization: Cryo-Fluorescence Tomography Viewer

**Open the viewer: https://chenjiebio.github.io/cryo-fluorescence-tomography-viewer/**

A single-file, browser-based viewer for cryo-fluorescence tomography (CFT) stacks.
Everything runs locally in your browser. Your data is never uploaded.

## Features
- Orthogonal views (XY / XZ / YZ), four-panel layout and a 3D maximum-intensity projection
- Two fluorescence channels plus RGB white light, with LUTs, intensity range and gamma
- Overlay, side-by-side and tile display; light and dark themes; white or black canvas
- Editable animal and channel names, flip and align animals in the same image
- Zoom area (drag a box, or press Z), double-click to zoom in, wheel and pan, smooth or raw-voxel display
- Scale bar, channel legend, ROI polygons
- Export images (PNG) and rotating or scrolling videos (MP4 / WebM)
- Organ quantification: outline an organ on a few slices, the region is interpolated in 3D,
  then mean fluorescence and volume are computed per channel. Report as a grouped log-scale
  bar chart (PNG / CSV). Outlines can be saved and loaded as JSON.

## Use
Open `index.html` in a recent Chrome, Edge or Firefox (or serve the folder, for example with GitHub Pages).
Click **Open files** and select the TIFF stacks.

## Input format
- Fluorescence: uncompressed ImageJ TIFF stacks, 16-bit grayscale
- RGB: uncompressed ImageJ TIFF stack, 8-bit RGB
- Optional `study_detail.json` for voxel size
- Large stacks (more than about 1.4 GB per file, for example the original-size scans) open a
  "Large dataset" window. Choose a downsample factor and, optionally, a region (X, Y and Z in
  original pixels). The files are read slice by slice and shrunk on the fly, so a 30 to 43 GB stack
  fits in browser memory. Nothing is uploaded. Default is x5 over the whole field, which reads about
  20 GB from disk in about 1.5 minutes on a fast drive.
- To look closely at one organ, use **Dataset, Load region** to reload the area on screen at a
  higher resolution (x1 or x2) from the same files.

## Limits
- Compressed TIFFs are not supported
- Organ values are mean raw intensities inside the interpolated region. They are only as accurate
  as the outlines you draw.

## License
MIT
