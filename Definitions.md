## Background material

The original derivation of RM synthesis as done by [Burn (1966)](https://ui.adsabs.harvard.edu/abs/1966MNRAS.133...67B/abstract), with a more thorough formalization done by [Brentjens & de Bruyn (2005)](https://ui.adsabs.harvard.edu/abs/2005A%26A...441.1217B/abstract). A less mathematical summary, which also discusses the RM-Clean technique, was written by [Heald (2009)](https://ui.adsabs.harvard.edu/abs/2009IAUS..259..591H/abstract).





## Definitions

RM: (Faraday) Rotation Measure, a measurement of the strength of Faraday rotation experienced by emission from a polarized source.  
Faraday depth (FD): a variable describing different amounts of Faraday rotation. Faraday depth is a continuous, independent variable, while RM is a property of a source (specifically, the RM is the Faraday depth that corresponds to the strength of Faraday rotation for that source.  
FDF: Faraday dispersion function, also called a Faraday depth spectrum. A measurement of linear polarization as a function of Faraday depth.  
RMSF: Rotation Measure Spread Function. Equivalent to a point spread function in other Fourier/imaging applications. Shows the response of the algorithm to a delta-function (impulsive) signal. The characteristic width of the RMSF is generally interpreted as the 'resolution', the scale at which signals can be identified separately.  
FWHM: Full-width at Half-Max, a measure of the width of a peaked function like a typical RMSF.  
RM-CLEAN: A deconvolution algorithm that tries to mitigate the effects of the RMSF by replacing it with a cleaner point spread function, typically a Gaussian with the same FWHM as the RMSF.  






## Key Equations