The 1D RM synthesis tools are used for performing RM synthesis on single lines of sight. There are two tools that differ only in the inputs: the base version takes a text file as input, while the _fromFITS version extracts values from a single pixel in the supplied FITS files but otherwise functions the same.

## Running
If RMtools has been installed with terminal commands, then RMSynth1D can be invoked from the command line as `rmsynth1d <datafile> <options>`, otherwise it must be invoked as a Python script as `python <RMtools directory>/RMtools1D/do_RMsynth_1D.py <datafile> <options>`.

Invoking with the `-h` flag set will produce the help text with the list of option flags.

### Inputs
RMsynth1D expects the input to be the form of an ASCII text file, with 7 columns: frequency (in Hz), Stokes I, Stokes Q, Stokes U, error in I, error in Q, error in U. Each row is a single channel. No header is expected.

If no Stokes I data is available, RMsynth1D will also accept a file with 5 columns: frequency (in Hz), Stokes Q, Stokes U, error in Q, error in U.

### Outputs
If no output options are selected, _no outputs are produced_. Setting the `-p` flag will activate the plots: Figure 1 shows the input data: the Stokes I spectrum (top left), the Stokes q, u, and polarized intensity spectra (bottom left), the polarization angle spectrum (top right), and Stokes q/u plane (bottom right). Figure 2 shows the RMSF (top panel) and the dirty Faraday dispersion function (FDF, bottom panel). The plots can be saved manually.

Setting the `-v` verbose flag will print the results of fitting the strongest peak (details given in the Algorithms section below) to the terminal.

Setting the `-S` save arrays flag will create several files with the results of RM synthesis. Each file has the same root name as the input file, with a suffix appended:
* _FDFdirty.dat: a text file of the dirty FDF with 3 columns: Faraday depth, Q, and U
* _RMSF.dat: a similar text file for the RMSF.
* _RMsynth.dat: a text file with a list of outputs of the FDF and peak fitting, in a `\<parameter\>=\<value\>' format
* _RMsynth.json: a text file containing the same values as above, in a Javascript Object Notation (JSON) format (looks like a Python dictionary)
* _weight.dat: a text file containing the calculated channels weights, with two columns: frequency and weight

### Parameters/Options
`-h` Print the help documentation to the terminal.  
`-t` Fit a Gaussian to the RMSF [False]. By default, the RMSF is determined by measuring the width of the half power level in the RMSF. This option will fit a Gaussian to the main lobe, and derive the FWHM from the Gaussian fit.  
`-l PHIMAX` Supply a number to set the range of Faraday depths over which to calculate the FDF. The resulting FDF will go from -PHIMAX rad/m^2 to +PHIMAX rad/m^2. By default, RMtools will calculate the 50% bandwidth depolarization threshold (using the equation from Brentjens & de Bruyn 2005) and will set the PHIMAX to the larger of this value or 600 rad/m^2.  
`-d DPHI` Supply a number to set the sample spacing in Faraday depth, in rad/m^2. The FDF will be calculated in steps of this size, symmetrically around zero out to +/-PHIMAX. If PHIMAX is not a multiple of DPHI then PHIMAX will be decreased to the nearest multiple. The default value is determined by the `-s` flag below.  
`-s NSAMPLES` Supply a number to set the sample spacing DPHI to correspond to NSAMPLES points per RMSF FWHM. This value will be ignored if the `-d` flag is used to manually set the sample spacing. The default behaviour is to have 10 samples across the FWHM (a high oversampling ratio).  
`-w WEIGHTTYPE` Supply a string with a valid weighting option to use that channel weighting scheme. Valid options are 'variance' (default), which weights each channel as the inverse square of the Stokes Q and U error, or 'uniform', which weights each channel equally.  
`-o POLYORD` Supply an integer to set the order of polynomial with which to fit the Stokes I spectrum. Default is 2 (quadratic fit).  
`-i` Ignore the Stokes I spectrum (do not divide Stokes Q and U by the fitted Stokes I spectrum). Default behaviour is to fit and divide the Stokes I spectrum.  
`-b` Use 64-bit float point numbers internally. Default is to use 32-bit numbers.  
`-p` Output the figures to screen. Default is to not produce plots.  
`-v` Verbose model: output the peak-fitting results to the terminal.  
`-S` Save the results to text files.  
`-D` Turn on debugging messages and plots.  
`-U Units` Supply a string with the name of the units (e.g., 'Jy/beam','K','mJy'). Used in the axis labels of the plots, and the text of the verbose outputs. Defaults to Jy/beam.


### Calling inside a script
If desired, it is possible to import RMsynth1D into Python and run it inside another script. To do this, use the following Python command: `from RMtools_1D.do_RMsynth_1D import run_rmsynth`. This allows the use of the `run_rmsynth()` function, which behaves identically to the command line version. The data is supplied as an array or list of 7 arrays, corresponding to the columns described above in Inputs. The other options defined by the input parameters/flags can be set as Python variables.

## Using the _fromFITS version
RMsynth1D_fromFITS is a prototype of a variant of RMsynth1D that operates directly on FITS files, rather than requiring the user to write out a text file. The main inputs and outputs are the same as the base version, except as documented here.

Instead of a single text file for input, it expect the following input parameters:
* Stokes Q cube file name
* Stokes U cube file name
* x coordinate of desired pixel
* y coordinate of desired pixel

The x and y coordinates are assumed to be in pixel units, 1-indexed (following FITS convention), unless the `-c` flag is set. The `-c` sky-coordinates flag treats the supplied x and y coordinates as being sky coordinates (in whatever sky frame the files use) in decimal degrees. Sexigessimal coordinates are not yet supported.

There is also a `-I STOKESI_FITS` flag for the user to supply a Stokes I file. If supplied, the Stokes I spectrum is pulled from the same pixel; otherwise Stokes I is ignored.

At this time, no uncertainty values can be supplied for this version. The code inputs an arbitrary error of 10^-3 flux units, so the outputs errors are not meaningful. If a user desires a version that can input uncertainty maps they should put in a feature request on GitHub.

## Algorithms

### RM Synthesis:

RM-tools RM synthesis uses a non-grided discrete Fourier transform to compute the FDF. The advantage of this is that it automatically handles non-uniform sampling in wavelength^2 (which occurs because sampling is usually uniform in frequency) as well as gaps in sampling (which can come from combining data at different bands) without any artifacts introduced by re-griding the data. The cost of this is that FFT algorithms cannot be used, making the computation somewhat more expensive.

Weighting of the input data can be applied, with two options being available currently: uniform and inverse variance. Uniform weighting (or no weights) treats every channel equally. This gives the smallest RMSF possible with a given set of data, at the cost of producing slightly noisier FDFs. Inverse variance weighting down-weights noisy channels, producing FDFs with lower noise at the cost of RMSF width. Inverse variance also requires that the noise be estimated accurately in order to produce optimum results. If all channels have the same noise levels then this is equivalent to uniform weighting.

Since the FDF is computed at discrete values, the spacing between computed samples and the distance in Faraday depth over which to sample must be defined. The default values for the maximum Faraday depth and Faraday depth sampling are calculated from Equations 61 and 63 of Brentjens & de Bruyn (2005) which give simple predictions for the FWHM of the RMSF, and the Faraday depth at which bandwidth depolarization become significant. The FWHM of the RMSF is estimated to be approximately 2*sqrt(3)/(wavelength^2_max - wavelength^2_min), using the maximum and minimum wavelengths of the input data. If a sampling size is not set by the user (with the `-d` flag), it then it will default to a fraction of the estimated FWHM; specifically it is set to FWHM/NSAMPLES, where NSAMPLES is the value set by the `-s` flag (defaults to 10). The default values produce FDFs that are heavily oversampled, which is mildly helpful for analysis but takes longer to compute, so lower oversampling values (coarser sampling) can often be used without sacrificing quality of the result.

Stokes I removal.

### Peak fitting:
RMsynth1D also implements a peak fitting algorithm to determine the RM and polarized intensity of a source with a precision better than the sampling size. This algorithm only identifies the brightest peak present, and does not search for or characterize any other structure in the FDF. The peak is identified by searching the FDF for the highest polarized intensity.* That sample and the two adjacent to it are extracted and a parabola is fitted to those 3 points. The horizontal and vertical coordinates of the top of the parabola are extracted and taken to the the RM and peak polarized flux respectively. Stokes Q and U values for the peak (which are used to calculate the polarization angle) are extracted by interpolating between the two nearest samples to the fitted Faraday depth of the peak.

*: The two edge samples are not included in the search for the brightest peak, as this would cause the next step to fail.


### Noise and error estimation:
The noise in the RM spectrum is determined two ways. First, the theoretical noise expected in the spectrum is calculated based on the noise in the frequency channels and the weighting scheme used. The full equations for how this is calculated are in the (upcoming) RM-Tools paper.

The measured noise in the Faraday depth spectrum is computed as follows. First, the Faraday depth range within two RMSF FWHM on each side of the peak location is masked (giving a total masked area of 4 FWHM, if the peak is not near the edge of the computed spectrum). If the unmasked part of the spectrum is less than 30% of the computed spectrum, then the entire spectrum is used to calculated the noise, otherwise only the unmasked spectrum is used. 

Two noise estimates are produced: one using the median absolute deviation from the median (MADFM), and the other is the straight root-mean-square (RMS). The noise is calculated from the MADFM is corrected to be equivalent to a Gaussian sigma. Since the Faraday depth spectrum is not deconvolved, the presence of (presumably small) side- lobes outside the masked region is expected to cause both noise estimate to be slightly higher than the true noise, however the MADFM is expected to be more outlier resistant.

The noise in the spectrum is used to derive errors in other calculated quantities. By default, the theoretical noise is used. Since the measured noise is not expected to be fully reliable in the presence of uncleaned signal, it is not directly used. Most of the error equations are linear in the noise, so user can use the ratio of measured noise to theoretical noise to rescale the uncertainties on derived quantities if desired.

The uncertainty in the reported polarized intensity is equal to the noise in the RM spectrum. Uncertainties in the RM, polarization angle at lam0Sq_m2 (see below), and de-rotated polarization angle are computed using equations 51 - 53 from Brentjens & de Bruyn 2005.

### Output values:
All the results of the source characterization and peak fitting are stored in a dictionary, and are saved to a text file and a JSON file if the `-S` flag is set. These are the values that are produced:  

dFDFcorMAD: Estimated noise in the Faraday depth spectrum, computed using the median deviation from the median (MADFM) of polarized intensity in the spectrum as described above, and then correcting to be equivalent to a Gaussian sigma.  
dFDFrms: As above, but simply taking the root-mean-square instead of MADFM.  
phiPeakPIchan_rm2: Faraday depth of the sample with the highest polarized intensity. Accuracy is limited by the spacing between samples (set by the `-d` flag).  
dPhiPeakPIchan_rm2: Error in Faraday depth. Does not account for quantization error.  
ampPeakPIchan: Highest polarized intensity of any sample in the Faraday depth spectrum.  
ampPeakPIchanEff: As above, but corrected for polarization bias if snrPIchan > 5. Correction formula is PI_eff = sqrt(PI^2 - 2.3\*dFDFth^2).  
dAmpPeakPIchan: Error in polarized intensity, equal to dFDFth.  
snrPIchan: Signal to noise ratio in the (peak sample) polarized intensity. Calculated as the ratio of polarized intensity (without bias correction) to theoretical noise.  
indxPeakPIchan  
peakFDFimagChan: Stokes U value of the peak sample.  
peakFDFrealChan: Stokes Q values of the peak sample.  
polAngleChan_deg: polarization angle at the peak sample Faraday depth, calculated from the Q and U values above, at a reference wavelength squared of lam0Sq_m2. 
dPolAngleChan_deg: Error in the polarization angle above.  
polAngle0Chan_deg: Derotated polarization angle (i.e. the angle at the point of emission), calculated by subtracting phiPeakPIchan_rm2\*lam0Sq_m2 from the polarization angle above.  
dPolAngle0Chan_deg: Error in above.  
phiPeakPIfit_rm2: Faraday depth found by fitting the peak.  
dPhiPeakPIfit_rm2: Error in peak Faraday depth.  
ampPeakPIfit: Polarized intensity found by fitting the peak, without bias correction.  
ampPeakPIfitEff: As above, but corrected for polarization bias if snrPIfit > 5. Correction formula is PI_eff = sqrt(PI^2 - 2.3\*dFDFth^2).  
dAmpPeakPIfit: Error in polarized intensity, equal to dFDFth.  
snrPIfit: Signal to noise ratio in the (fitted) polarized intensity. Calculated as the ratio of polarized intensity (without bias correction) to theoretical noise.  
indxPeakPIfit  
peakFDFimagFit: Stokes U value at the fitted Faraday depth of the peak, calculated by interpolating between adjacent samples.  
peakFDFrealFit: Stokes Q value at the fitted Faraday depth of the peak, calculated by interpolating between adjacent samples.  
polAngleFit_deg: polarization angle at the fitted Faraday depth of the peak, calculated from the Q and U values above, at a reference wavelength squared of lam0Sq_m2.  
dPolAngleFit_deg: Error in the polarization angle above.  
polAngle0Fit_deg: Derotated polarization angle (i.e. the angle at the point of emission), calculated by subtracting phiPeakPIfit_rm2\*lam0Sq_m2 from the polarization angle above.   
dPolAngle0Fit_deg: Error in above.   
Ifreq0: Stokes I value of the polynomial fit at the reference frequency freq0_Hz. Used to convert all internal fractional polarizations into fluxes.   
polyCoeffs: coefficients of the polynomial fit to Stokes I (from highest order to lowest).  
IfitStat: code returned by Stokes I polynomial fit code. Positive numbers indicate success and negative numbers or zero indicate failure. 
IfitChiSqRed: reduced chi-squared value of the polynomial fit to the Stokes I spectrum.  
lam0Sq_m2: The weighted average of the wavelength squared values of the channels used in the RM synthesis. As per Brentjens & de Bruyn (2005). this minimizes polarization angle swings between samples, so all angles in the Faraday depth spectrum correspond to this value of wavelength squared.  
freq0_Hz: Frequency corresponding to lam0Sq_m2, this is the reference frequency for the Stokes I, Q, and U values.   
fwhmRMSF: the full width at half max of the RMSF, by default computed from the theoretical formula in Brentjens & de Bruyn 2005, or found from a Gaussian fit if the `-t` flag is enabled.  
dQU: typical noise in each channel.  
dFDFth: theoretical noise in the Faraday depth spectrum, based on the channel errors.  
units: Physical units of the polarized intensity and Stokes parameters.  
min_freq: lowest frequency used in the RM synthesis (i.e. with non-zero weight)   
max_freq: highest frequency used in the RM synthesis.  
N_channels: Number of channels used in the RM synthesis.  
median_channel_width: typical channel width, calculated by assuming that most channels are adjacent to each other (i.e. gaps between channels are relatively few).  
fracPol: fractional polarization of the peak, equal to the ratio of ampPeakPIfit to Ifreq0 (and thus is not bias corrected).    
sigmaAddQ  The sigmaAdd parameters are a metric of Faraday complexity, by looking at how much variance in the Stokes Q/U spectra is not accounted for by a Faraday thin model. This is calculated, with errors, separately for Stokes Q and U.
dSigmaAddMinusQ  
dSigmaAddPlusQ  
sigmaAddU  
dSigmaAddMinusU  
dSigmaAddPlusU  

