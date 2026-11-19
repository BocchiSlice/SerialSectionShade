# SerialSectionShade

Volume rendering of stained serial sections in the browser, with shading that leaves the colour and texture of the
sections unchanged.

Serial section images are stacked into an RGB volume and rendered by ray marching. Shading can be switched between
conventional gradient shading, occlusion illumination, and occlusion illumination without the gradient-dependent term
and tone mapping. The last is the default, because it changed the sections least in the accompanying study.

Everything runs locally in the browser in a single HTML file. SerialSectionShade is derived from
[CTBakeGS](https://github.com/BocchiSlice/ctbakegs).

> For research and education only. Not for diagnosis or treatment decisions.

## Use

Open `SerialSectionShade.html` in a recent desktop Chrome or Edge and drop a folder of serial section images onto the
page. The images are stacked in the order of their file names. If the folder contains a `README.txt` that states the
pixel size and the section thickness, these are read from it.

On Windows, the first start can take about a minute while the browser prepares the GPU programs; later starts
are fast.

## Reproducing the measurements

Open `SerialSectionShade.html?batch=1` and drop the folder of one specimen (or a folder that contains one folder per
specimen). Each specimen is measured at in-plane voxel sizes of 3.5, 7, and 14 µm, in the one-section slab and in the
whole-volume display, under 82 shading conditions. One CSV file per run and a `batch_summary.csv` are saved to the
download folder. `?voxs=7,14` and `?cuts=1,0` restrict the voxel sizes and the displays (1, one-section slab; 0, whole
volume).

The section images used in the study are published by the eMouseAtlas project (CC BY 4.0).

## Version

Version 1.0 (2026-11-19)

## Author

Haruki Fukuda

## License

MIT (see `LICENSE`). Third-party components are listed in `THIRD_PARTY_NOTICES.md`.
