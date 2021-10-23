This module features a set of functions and classes useful in describing ocean dynamics. It relies on sympy's symbolic math capabilities and other functions in the modview/mapper module. 

## Internal wave class
Instances of this class represent internal waves. They are characterized by a frequency, wavenumber vector, and starting position. Methods featured inside this class allow to verify the consistency of internal wave characteristics. Functions like the dispersion relation and group velocity help solve problems of ray tracing. 

## Geostrophic field class
Instances of this class are defined by grids of conservative temperature (self.CT) and salinity (self.SAL). The class can also take sea surface height objects to compute absolute geostrophic velocities without assuming a level of no motion. 
