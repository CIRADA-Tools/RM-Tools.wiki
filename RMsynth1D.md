# RMSynth1D

The 1D RM synthesis tools are used for performing RM synthesis on single lines of sight. There are two tools that differ only in the inputs: the base version takes a text file as input, while the _fromFITS version extracts values from a single pixel in the supplied FITS files but otherwise functions the same.

## Running
If RMtools has been installed with terminal commands, then RMSynth1D can be invoked from the command line as `rmsynth1d <datafile> <options>`, otherwise it must be invoked as a Python script as `python <RMtools directory>/RMtools1D/do_RMsynth_1D.py <datafile> <options>`.

Invoking with the `-h` flag set will produce the help text with the list of option flags.

### Inputs
RMsynth1D expects the input to be the form of an ASCII text file, with 7 columns: frequency (in Hz), Stokes I, Stokes Q, Stokes U, error in I, error in Q, error in U.* Each row is a single channel. No header is expected.

*: Currently, RMtools assumes the inputs are in Jy or Jy/beam, and converts to mJy internally. Any input units can be used, but be aware that the values will be multiplied by 1000. This behaviour will be removed in a future version.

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
`-w WEIGHTTYPE` Supply a string with a valid weighting option to use that channel weighting scheme. Valid options are 'inverse variance' (default), which weights each channel as the inverse square of the Stokes Q and U error, or 'uniform', which weights each channel equally.  
`-o POLYORD` Supply an integer to set the order of polynomial with which to fit the Stokes I spectrum. Default is 2 (quadratic fit).  
`-i` Ignore the Stokes I spectrum (do not divide Stokes Q and U by the fitted Stokes I spectrum). Default behaviour is to fit and divide the Stokes I spectrum.  
`-b` Use 64-bit float point numbers internally. Default is to use 32-bit numbers.  
`-p` Output the figures to screen. Default is to not produce plots.  
`-v` Verbose model: output the peak-fitting results to the terminal.  
`-S` Save the results to text files.  
`-D` Turn on debugging messages and plots.


### Calling inside a script
If desired, it is possible to import RMsynth1D into Python and run it inside another script. To do this, use the following Python command: `from RMtools_1D.cl_RMsynth_1d import run_rmsynth`. This allows the use of the `run_rmsynth()` function, which behaves identically to the command line version. The data is supplied as an array or list of 7 arrays, corresponding to the columns described above in Inputs. The other options defined by the input parameters/flags can be set as Python variables.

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

### Algorithms