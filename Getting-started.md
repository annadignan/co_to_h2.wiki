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
 
Examples of these input files for the galaxy NGC 0628 are provided. The example parameter table can be downloaded at the [PHANGS website](https://sites.google.com/view/phangs/sample?authuser=0). Similarly, moment 0 maps from the PHANGS-ALMA program can be downloaded through [CANFAR](https://www.canfar.net/storage/list/phangs/RELEASES/PHANGS-ALMA/). The example moment 0 map file given here has been smoothed and regridded; smoothing was done using the PHANGS-ALMA pipeline, available for installation [here](https://github.com/PhangsTeam/phangs_imaging_scripts). 