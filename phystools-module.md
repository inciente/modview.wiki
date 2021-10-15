This module includes several functions and classes whose methods incorporate physical laws and mathematical tools used in oceanography.

# class internal_wave
Instances of this class represent internal waves with a fixed frequency (omega) and wavenumbers (kx, ky, kz). Methods incorporate basic laws used to compute solutions of their propagation through geophysical flows. To achieve this, the dispersion relationship of internal waves is represented symbolically using the package sympy. This and other equations programmed into the class to be evaluated when solving analysis problems. 

Current development focuses on adding the theory laid out by Kunze (1985) on the interaction between near-inertial wave fields and geostrophic shear. 

