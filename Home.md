Welcome to the co_to_h2 wiki!

This package calculates the total molecular gas mass in a given region of a galaxy. It also creates intermediate products, such as maps of stellar mass surface density, metallicity, and the CO-to-H2 conversion factor. It is currently set up to run using moment 0 maps of a CO transition and WISE intensity maps in Bands 1, 3, and 4. It also requires a table of basic galaxy parameters, such as stellar mass, star formation rate, effective radius, and orientation angles. 

Though it is currently only set up to run on the J=2-1 or 1-0 transitions, it can be extended to another transition of choice, given the corresponding line ratio. Additionally, this code implements only three of the mass to light ratios listed in Table 6 and using Equation 24 of [Leroy (2019)] (https://iopscience.iop.org/article/10.3847/1538-4365/ab3925). The mass to light ratio is converted to stellar mass surface density using calibrations given in Equation 2 of [Leroy (2021)](https://iopscience.iop.org/article/10.3847/1538-4365/ac17f3). Finally, the CO-to-H2 conversion factor follows the prescription given in Table 1 of [Leroy and Schinnerer (2024)](https://arxiv.org/abs/2403.19843). Thus, this code could be extended to implement the other three mass to light ratio prescriptions, as well as the older CO-to-H2 conversion factor from [Bolatto (2013)](https://ui.adsabs.harvard.edu/abs/2013ARA%26A..51..207B/abstract) that served as the basis for the one implemented here.

The following packages must be installed in order to run the code:

1. `numpy`
2. `matplotlib`
3. `astropy`
4. `photutils`
5. `reproject`
6. `CO_conversion_factor`