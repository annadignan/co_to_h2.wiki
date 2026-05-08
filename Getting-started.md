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
3. `calc_upsilon` calculates the mass to light ratio (Upsilon) using Equation 24 for three of the prescriptions listed in Table 6 of Leroy (2019): GSWLC specific star formation rate, WISE3-to-WISE1 color, and WISE4-to-WISE1 color. The quantity is calculated for each pixel of an input image and stored as an attribute of the Map class. 
4. `calc_sig_star` calculates the stellar mass surface density using Equation 2 in Leroy (2021). The quantity is calculated for each pixel of an input image and stored as an attribute of the Map class. 
5. `deproject` calculates a grid of deprojected radii and projected angles for each pixel of an input image, assuming a disk geometry. This code was written by Adam Leroy and can be found [here](https://github.com/akleroy/aklpyutils/utils_deproject.py). 
6. `predict_logOH_SAMI19` predicts the gas phase abundance 12+log(O/H) from the global stellar mass of a galaxy according to the mass-metallicity relations reported in [Sanchez (2019)(https://academic.oup.com/mnras/article/484/3/3042/5280047). Note that this value is at the effective radius of the galaxy. This code was written by Jiayi Sun and can be found [here](https://github.com/astrojysun/COConversionFactor/CO_conversion_factor/metallicity.py).
7. `extrapolate_logOH_radially` takes the gas phase abundance from `predict_logOH_SAMI19` and extends it to specified radii (assuming a fixed gradient) using the deprojected values from `deproject`. This code was written by Jiayi Sun and can be found [here](https://github.com/astrojysun/COConversionFactor/CO_conversion_factor/metallicity.py).
8. `calc_metallicity` calculates the metallicity scaled to a solar value for each radius in a grid. The quantity is stored as an attribute of the Map class. 
9. `calc_alpha_co` calculates the CO-to-H2 conversion factor per Table 1 of [Leroy and Schinnerer (2024)](https://arxiv.org/abs/2403.19843). This method relies on metallicity-dependent and "starburst emissivity" terms, which use the outputs from `calc_metallicity` and `calc_sig_star`, respectively. The quantity is calculated per pixel and stored as an attribute of the Map class. 
10. `make_alpha_co_map` saves the results of `calc_alpha_co` as a FITS file. 
11. `m_mol` calculates the total molecular mass using Table 1 of Leroy and Schinnerer (2024)](https://arxiv.org/abs/2403.19843). The quantity is calculated per pixel and stored as an attribute of the Map class. 

## More on `examples_co_to_h2.ipynb`
This tutorial-style notebook is organized as follows:
1. Import required packages, including `co_to_h2.py`.
2. Read in the example parameter table from PHANGS. Users have the option to filter by specific targets of their choice. 
3. For NGC 0628, save the required input parameters from the table as variables to pass in as arguments later.
4. For NGC 0628, read in the CO moment 0 and WISE maps, which should be available as files under `example_inputs`.
5. For one galaxy and one or more user-specified apertures, create the total molecular mass maps (saved as a table) for each of the three mass to light ratio methods, perform photometry on the maps, and return the results as a table.  
6. Example for extending the code to multiple galaxies and apertures. Note that this requires a .csv file of the region information.
7. Test whether `calc_alpha_co` returns a constant conversion factor given a constant metallicity and stellar mass surface density (it does!).
8. Compare the three generated stellar mass maps for NGC 0628 to the stellar mass map created from Spitzer/IRAC 3.6 micron images using a constant mass to light ratio of 0.6 solar masses per solar luminosity. Note that this Spitzer stellar mass map is only available through access to the PHANGS Google Drive.
9. Compare the three generated conversion factor maps for NGC 0628 to the conversion factor map created by Jiayi Sun using the methods described here.
10. Compare to the mean conversion factor values as reported by [Sandstrom (2013)](https://iopscience.iop.org/article/10.1088/0004-637X/777/1/5). Note that this requires having run the code on multiple galaxies.
