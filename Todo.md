* Make sure that running inversions with new script taking lambda & number of iterations as input works properly
* Take smallest mesh resolution as an input to the initialize script and coarsen appropriately where the ice is slow.
* Get the error of the final inversion from Elmer's output. Normalize by something -- the area of the domain? the mean square observed velocity?
* Write a script to run several inversions with different regularization parameters and collect the errors to generate the L-curve plot.
* Write a script to run several inversions with different mesh resolutions.
* Figure out how to get python argparse to accept the long form of the argument name, e.g. `--dem` instead of just `-d`.
* Fix the directory names so they use an environment variable for wherever Elmer is located.