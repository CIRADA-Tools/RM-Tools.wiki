# Bandwidth depolarization correction

Bandwidth depolarization occurs due to the combination of Faraday rotation (creating a frequency-dependent polarization angle) and the finite bandwidth of the channels in a radio observation. If the change in polarization angle across a channel is large, the averaging over the channel bandpass causes depolarization. This causes polarized signals to appear weaker than they actually are, leading to underestimates of polarized intensity and possibly non-detection if the signal strength is pushed too low.

An upcoming paper -- Fine, Van Eck, and Pratley (submitted) -- has developed a method for improving signal-to-noise, and recovering the true polarized intensity value, for observations that are strongly affected by bandwidth depolarization. This method, a modified form of RM-synthesis, has been implemented inside RM-Tools as two tools to supplement the conventional rmsynth1d tool.

Currently, these features are only available in the `bwdepol' branch of this Github repository. Users who wish to try these features will need to manually install RM-Tools from that branch. These tools will be integrated into the main RM-Tools branch after the paper has been accepted.

The two tools are:

### rmtools_bwpredict:

This tool predicts the strength of bandwidth depolarization, as a function of Faraday depth. It can be invoked on the command line using the command `rmtools_bwpredict`. Adding the `-h` flag prints the usage information to the terminal. The tool takes as input a single ASCII text file, containing either one or two columns; the first channel must contain channel frequencies in Hz (one per line), the same as the first column of an input file for rmsynth1d. The second column, if supplied, must contain the channel bandwidths in Hz; if it is not supplied, the channel width is assumed to be equal for all channels and has the value equal to the difference between the first two values in the first column. The user can also specify the largest Faraday depth to consider (`-l`) and either the Faraday depth spacing (`-d`) or the number of Faraday depth samples across the predicted RMSF (`-s`); all of these behave identically to how they are specified in rmsynth1d.

The tool produces two output plots: the top is the sensitivity to polarized emission (how much emission remains after bandwidth depolarization) as a function of Faraday depth. This can be used to assess over what Faraday depth range the data is sensitive enough for conventional RM-synthesis -- a value of 0.9 on this curve indicates that a source that should be 10-sigma in polarized intensity would be measured as 9-sigma, a 1-sigma underestimate. The lower curve gives the signal-to-noise curve (how much S:N will be affected by bandwidth depolarization) associated with the modified RM synthesis method of Fine et al. The method is able to improve the signal to noise compared to conventional RM synthesis (the top plot), but only by so much.

Using these plots, users can assess whether their data is possibly significantly affected by bandwidth depolarization in the Faraday depth range of interest, and to what degree the modified method can recover depolarized components.

### rmtools_bwdepol:

This tool computed a modified RM synthesis FDF, accounting for the effects of bandwidth depolarization. This tool functions identically to rmsynth1d, with the following exceptions:  
* The input file can have an extra column, containing the channel bandwidths. If a bandwidth column is not added, the channel width is assumed to be equal for all channels and has the value equal to the difference between the first two values in the first column.
* An extra pair of figures, the same as described in the `rmtools_bwpredict` tool, are plotted if the `-p` flag is set.
* If the `-p` flag is set, the RMSF plotted is the RMSF local to the RM of the strongest peak (since the RMSF becomes RM dependent in this method).

The polarized intensity and fractional polarization reported by this tool are corrected for bandwidth depolarization and represent the true astrophysical values without bandwidth depolarization.