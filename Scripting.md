# Use in Jupyter Notebooks and other scripts.

The top level RM-Tools tools have been designed to be importable into Jupyter notebooks or any other scripts, in order to let users set up their own scripts/wrappers/tools. The command line interfaces primarily act as wrappers to read the data from files and to supply it along with the function arguments to the tools.

The RM-Tools package contains 3 Python modules: RMtools\_1D, RMtools\_3D, and RM\_utils. The top level tools can be accessed through the 1D and 3D modules, and the underlying functions are all accessible through the utilities module.

The RM synthesis and RM clean tools can be imported as follows:  
`from RMtools_1D.do_RMsynth_1D import run_rmsynth`  
`from RMtools_1D.do_RMclean_1D import run_rmclean`  
`from RMtools_3D.do_RMsynth_3D import run_rmsynth`  
`from RMtools_3D.do_RMclean_3D import run_rmclean`

To call each of these functions:  
1D RMsynth: `run_rmsynth(data, polyOrd=3, phiMax_radm2=None, dPhi_radm2=None, nSamples=10.0, weightType='variance', fitRMSF=False, noStokesI=False, phiNoise_radm2=1000000.0, nBits=32, showPlots=False, debug=False, verbose=False, log=print, units='Jy/beam', prefixOut='prefixOut', saveFigures=None,fit_function='log')`  
Returns `mDict, aDict` (a dictionary of results, and a dictionary of arrays, respectively).

1D RMclean: `run_rmclean(mDictS, aDict, cutoff, maxIter=1000, gain=0.1, nBits=32, showPlots=False, verbose=False, log=print)`
Returns `mDict, arrdict`
  
3D RMsynth: `run_rmsynth(dataQ, dataU, freqArr_Hz, dataI=None, rmsArr=None, phiMax_radm2=None, dPhi_radm2=None, nSamples=10.0, weightType='uniform', fitRMSF=False, nBits=32, verbose=True, not_rmsf=False, log=print)`  
Returns a list containing: `[FDFcube, phiArr_radm2, RMSFcube, phi2Arr_radm2, fwhmRMSFCube,fitStatArr, lam0Sq_m2, lambdaSqArr_m2]` (the `RMSFcube`, `phi2Arr_radm2`, `fitStatArr`, and `fwhmRMSFCube` are omitted if `not_rmsf=True`.

3D RMclean: `run_rmclean(fitsFDF, fitsRMSF, cutoff, maxIter=1000, gain=0.1, nBits=32, pool=None, chunksize=None, verbose=True, log=print)`  
Returns `cleanFDF, ccArr, iterCountArr, residFDF, head`


Meanings for the individual input parameters are given on their respective wiki pages.