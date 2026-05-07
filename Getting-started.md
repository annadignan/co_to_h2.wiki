# Required inputs
The required input files are:
1. Moment 0 map of a CO transition (FITS file)
2. Table containing the following galaxy parameters (.csv format preferred): 
* Star formation rate
* Stellar mass
* Inclination angle
* Position angle
* Distance
* Effective radius. 
3. WISE intensity maps at Bands 1, 3, and 4 (FITS files). There should be two WISE1 maps at 7.5 and 15" resolution. These are available as part of the z=0 Multiwavelength Galaxy Synthesis (z0MGS) project and can be downloaded through the NASA/IPAC Infrared Science Archive.
4. Apertures (coordinates and radii) for calculating total molecular mass in a given region.
 
Examples of these input files for the galaxy NGC 0628 are provided in the `example_inputs` folder. The example parameter table can be downloaded at the [PHANGS website](https://sites.google.com/view/phangs/sample?authuser=0). Similarly, moment 0 maps from the PHANGS-ALMA program can be downloaded through [CANFAR](https://www.canfar.net/storage/list/phangs/RELEASES/PHANGS-ALMA/). The example moment 0 map file given here has been smoothed and regridded. Smoothing was done using the PHANGS-ALMA pipeline, available for installation [here](https://github.com/PhangsTeam/phangs_imaging_scripts). 

# `co_to_h2.py` and `examples_co_to_h2.ipynb`

`co_to_h2.py` is where the main code lives. It is divided into import statements, helper functions, and the Map class. The methods of the Map class perform the majority of the calculations on the input files. These functions and methods are executed in `examples_co_to_h2.ipynb` for both one galaxy and aperture at a time, as well as for multiple galaxies and apertures. Note that because of file size limits, this latter example is merely illustrative and not interactive, i.e., the user must download the notebook and required input files via the links mentioned above (and modify the paths in `examples_co_to_h2.ipynb`) to run these cells.

## More on `co_to_h2.py`

### Helper functions
1. `plotmap` plots a chosen image with custom settings such as colormap, title, and whether to save the resulting image. This is particularly useful for visually inspecting outputs from the Map class.
2. `photometry` performs aperture photometry on a given image (ideally, the total molecular mass map). The results are returned as an `astropy.table.Table,` which can later be saved as a .csv file (as shown in `examples_co_to_h2.ipynb`). One or multiple images and/or apertures can be used. 
3. `calc_m_mol` derives a molecular mass map for the given required inputs and three methods using the methods of the Map class described below. 

### Map class and methods
1. `Map` loads in a FITS file and extracts the data, header, and units for performing operations such as reprojection and calculating various astrophysical quantities. The input does not have to be a proper FITS file; a Map can be created from an output of a method of the Map class (2D array or reshaped `astropy.table.Column`).
2. `add_col` appends a column to a preexisting `astropy.table.Table.` User can specify the input data, name, and desired length if the data is a scalar. This function is used to construct the final tables of (1) total molecular mass and (2) total molecular mass within a given region.
3. `calc_upsilon` calculates the mass to light ratio (Upsilon) based on the 

## More on `examples_co_to_h2.py`
