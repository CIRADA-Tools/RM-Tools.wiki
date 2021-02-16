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

The key equations used inside RM-Tools are described in the RM-Tools paper, which will be released soon.


## Stokes I fitting

It is often desirable to normalize the polarized spectra by the total intensity (Stokes I) in order to removal spectral variations associated with the emission and not with the Faraday rotation. Rather than normalizing by the Stokes I channel values, which can have significant noise, RM-Tool fits a model to the Stokes I spectrum and then normalizes Stokes Q and U by the model.

RM-Tools supports two fitting functions. By default, a polynomial in log-log space is used; this is equivalent to fitting a power law with curvature terms. The other option is a linear-space polynomial. Both support polynomials up to 5th order (6 fitting parameters); the order of polynomial can be specified by the user or selected dynamically. Dynamic determination of the best polynomial order is done by trying successively higher orders and stopping when the Akaike Information Criterion (AIC) is minimized. This prevents over-fitting in cases where the signal-to-noise in Stokes I is low.

In the relevant routines (rmsynth1D, rmtools_fitIcube) the user can select the fitting function ('linear' or 'log' polynomials, with 'log' being default), and the order of the polynomial. If the user enters a positive integer, that exact order will be fit; if the user enters a negative integer (n), dynamic order selection will occur up to a maximum of |n|-th order.

To prevent numeric overflow at high frequencies, all the polynomials are based on the ratio of the channel frequencies to a reference frequency, which is initially the mean of all channel frequencies. After RM-synthesis this reference frequency is shifted to be freq0, which is the frequency corresponding to lambdaSq0 in the RM-synthesis.

The equation for the linear polynomial is (using f for frequency and f_ref for reference frequency):

I(f) = a (f/f_ref)^5 + b (f/f_ref)^4 + c (f/f_ref)^3 + d (f/f_ref)^2 + g (f/f_ref) + h

The equation for the logarithmic polynomial can be written two ways:

log10(I(f)) = a log10(f/f_ref)^5 + b log10(f/f_ref)^4 + c log10(f/f_ref)^3 + d log10(f/f_ref)^2 + g log10(f/f_ref) + log10(h)

I(f) = h (f/f_ref)^(a log10(f/f_ref)^4 + b log10(f/f_ref)^3 + c log10(f/f_ref)^2 + d log10(f/f_ref) + g)

In this second form, it is easy to see that the final parameter (h) is the brightness at the reference frequency, and the second-last parameter (g) is the classical spectral index.