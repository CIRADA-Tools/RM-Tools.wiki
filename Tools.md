## 1D additional tools

make_freq_file.py: makes a frequency file from a FITS file, assuming that the channels are equally spaced and described accurately by the FITS header. Detailed documentation forthcoming.

calculate_RMSF.py: Estimates the RMSF properties for a given frequency sampling. Detailed documentation forthcoming.

mk_test_ascii_data.py: Creates an example/test dataset. Detailed documentation forthcoming.

***

## 3D additional tools
Since the memory footprint of 3D RM synthesis can be quite large, it can be the case that trying to run rmsynth3d and rmclean3d on very large cubes can overfill the available RAM, forcing the system to use swap memory (hard disk) which is considerably slower. Since each pixel is effectively processed independently, it can be better to break large files into smaller chunks (with a smaller number of image-plane pixels), running RM synthesis on each chunk, and assembling the output products back into larger files.

We have written two convenience scripts for this task: RMtools_3D/create_chunks.py and RMtools_3D/assemble_chunks.py.

**create_chunks.py**: Creates smaller files from a large FITS files, breaking the image plane into small pieces. Does not delete the large file (so additional disk storage is needed for the chunks).  
Inputs:  
_filename_, the name of the large FITS file to be broken up.  
_N_pixels_, the number of image-plane pixels per chunk. Can take any value; is not fixed to any fraction/multiple of the image dimensions. The number of chunks created will be ceil(X\_dim x Y\_dim / N_pixels), where X\_dim/Y\_dim are the X and Y pixel dimensions of the input image.  
-p _Prefix_, the prefix to be prepended to each filename. Defaults to the name of the input file.

Running this task will create a number of files, all named with the prefix specified by the -p parameter (or the default), a `.C<i>`, where \<i\> is the number of the chunk from 1..N, and .fits. From there, these files can be individually run through 3D RM synthesis and/or 3D RM clean.

Note that the default behaviour of RMsynth3d is to produces files with the default filenames (e.g., FDF_tot_dirty.fits). Thus, the chunk number is removed from the filename. To prevent this, use the `-o PREFIXOUT` parameter in RMsynth3D to ensure each output is saved with a unique file name. To use the assemble_chunks script, each file must have a `.C<i>`present in the filename to allow re-assembly.

**assemble_chunks.py**: Assembles chunks into larger files.  
Inputs:  
_filename_: one of the chunks to be assembled. The others must have the same filename, and will be identified by the `.C<i>` part of the filename.
-f _Output name>: the name of the output file. If not supplied, it will the same as the input filename but with the `.C<i>` portion removed.
-o: Overwrite existing file if present?

The dimensions of the original image are stored in the FITS header of the chunks and used to reassemble the chunks to the original (image-plane) dimensions. The script will fail if not all chunks are present; it can only assemble the entire image plane together.

***

do_fitIcube.py: Fits Stokes I models per pixel to a Stokes I cube. Detailed documentation forthcoming.

mk_test_cube_data.py: Creates a sample/test dataset. Detailed documentation forthcoming.

extract_region.py: Cuts out a small (image-plane) region of a cube. Detailed documentation forthcoming.

