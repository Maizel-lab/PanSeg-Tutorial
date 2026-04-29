# 3D segmentation and visualisation of tissues at cellular resolution
COS goes FOSS Workshop - 2026-04-30

Alexis Maizel



# Overview

The Goal of this hands-on session is to illustrate how to go from 3D light microscopy images of cells in tissues to segmented cells amenable to inspection and quantification.

This process can be broken down into three steps: 

 - 1) From microscopy images of cells in tissues to segmented cells
 - 2) From segmented cells to 3D cells (meshes)
 - 3) Visualising and quantifying 3D cells

We will illustrate this workflow using  PanSeg (https://github.com/kreshuklab/panseg) and Blender/Morphoblend (https://github.com/AlexisMaizel/MorphoBlend)



# Installation

## Install PanSeg

Follow the [instructions located here](https://github.com/kreshuklab/panseg#installation)



## Install Blender

Blender is a free and open-source 3D creation suite used for modeling, sculpting, animation, rendering, compositing, and video editing. It’s widely used by artists, designers, and developers to create everything from visual effects and games to 3D-printed models and films. It has some very interesting potential for scientific visualisation. 

You can install it for free [here](https://www.blender.org/download/lts/4-2/)



## Install Morphoblend

Morphoblend is a Blender extension for morphometric analysis and interactive data preparation of 3D biological meshes.

Main Features:

* Import + preprocessing, per‑object remeshing/decimation and automatic material assignment to prepare datasets for analysis.
* Convenience tools for sorting objects in subcollections and coloring objects
* Tools to position a reference point interactively in the 3D View used for other analyses (e.g. root layer assignment).
* Can assign anatomical layers (Epidermis, Cortex, Endodermis, Stele) for objects based on radial distance from the chosen reference.
* Mapping of nucleus to cell meshes.
* Quantification: operators and UI to compute morphometrics, collect results in scene properties and clear/export lists. All in real world units.

You can retrieve Morphoblend [from here](https://heibox.uni-heidelberg.de/f/0050e35f4f204630ac67/?dl=1) . 

‼️ Do not unzip the archive. Keep it as it. We will install the extension manually. 



# Slides 

The slides for the introduction [are available here](https://heibox.uni-heidelberg.de/f/0345a5f9c47a44de8158/?dl=1).



# Datasets:

You can retrieve the data that will be used from [here](https://heibox.uni-heidelberg.de/f/3268a23b22e64fd1b523/?dl=1)

‼️ The data is quite large once unzipped (~1.5 Gb)



## Metadata

| Dataset     | Dims (z/y/x) [pix] | Voxel size (z/y/x) [µm] | Microscopy |
| ----------- | ------------------ | ----------------------- | ---------- |
| LateralRoot | 66 / 512 / 512     | 0.38 / 0.21/ 0.21       | Confocal   |
| Ovule       | 356 / 2160 / 216   | 0.48 / 0.063 /  0.063   | Confocal   |
| Root        | 334 / 546 / 608    | 0.4 / 0.24 / 0.24       | Confocal   |
| Drosophila  | 60 / 297 / 590     | 5 / 1 / 1               | Confocal   |
