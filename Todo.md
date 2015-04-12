* Take smallest mesh resolution as an input to the initialize script and coarsen appropriately where the ice is slow.
* Take the number of mesh partitions as an input. This will affect: `elmer/make_elmer_meshes.py`, `elmer/postprocess.py`, `initialize.py`
* Normalize the error of the final inversion by something -- the area of the domain? the mean square observed velocity?
* Write a script to run several inversions with different mesh resolutions.
* Figure out how to get python argparse to accept the long form of the argument name, e.g. `--dem` instead of just `-d`.
* Fix the directory names so they use an environment variable for wherever Elmer is located.