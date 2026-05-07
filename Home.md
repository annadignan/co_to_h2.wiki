Welcome to the co_to_h2 wiki!

This package calculates the total molecular gas mass in a given region of a galaxy. It also creates intermediate products, such as maps of stellar mass surface density, metallicity, and the CO-to-H2 conversion factor. It is currently set up to run using moment 0 maps of a CO transition and WISE intensity maps in Bands 1, 3, and 4. It also requires a table of basic galaxy parameters, such as stellar mass, star formation rate, effective radius, and orientation angles. Though it is currently only set up to run on the J=2-1 or 1-0 transitions, it can be extended to another transition of choice, given the corresponding line ratio. 

The following packages must be installed in order to run the code:
`numpy`
`matplotlib`
`astropy`
`photutils`
`reproject`
`CO_conversion_factor`