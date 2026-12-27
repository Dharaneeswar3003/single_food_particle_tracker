# Particle Tracking Pipeline

This is a pipeline for tracking a particle inside a moving/bending worm, and figuring out where that particle sits along the worm's body over time relative to the worm's own centerline.

There are four files: one main jupyter notebook and three helper files.

**`mask_to_trajectory.py`** takes in a folder of mask images (one per frame, named by frame number) and it'll find the particle in each frame and track its centroid frame by frame, saving the whole thing as a trajectory file.

**`centerline.py`** takes in masks of the worms, cleans up the mask, thins it down to a single center line running through the worm, and fits a smooth spline through it.

**`particle_alignment.py`** rebuilds the worm's centerline (using the tools from `centerline.py`) for every frame, then projects the tracked particle and a fixed reference point on the intestine onto that centerline. The distance between those two projected points, measured along the spline is the position of the particle along the worm's body.

**`particle_tracker.ipynb`** is the notebook that is run:

Cells 3 and 4 call on calculate_centroids in mask_to_trajectory to get the raw trajectory .npy file. Use cell 3 for batch processing and cell 4 for a single particle.
Cells 6 and 7 take the .npy files and compute the positions along centerline using the functions of particle_alignment.py and outputs the files as *_aligned.py. Use cell 6 for batch processing and cell 7 for a single file.
Cell 9 does the same but for csv input files.
Remaining cells are used for plotting various footages.

## Libraries

numpy, opencv-contrib-python, scipy, and matplotlib.
