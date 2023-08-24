The following guide is specific to NERSC Perlmutter and concerns the installation of Triumvirate under the `cosmodesi` environment. It has been tested on a single user's account and does not guarantee success for other users depending on their setup; nonetheless it should help.


## Set up the environment

In a clean login shell session, source the `cosmodesi` environment:
```console
$ source /global/common/software/desi/users/adematti/cosmodesi_environment.sh main
```

Then, create and activate a new Conda environment (named `cosmodesi-trv` below):
```console
$ conda create -n cosmodesi-trv -y
$ source activate cosmodesi-trv
```
(`source activate` instead of `conda activate` here seems to work).

Load the necessary dependency modules (namely GSL & FFTW3):
```console
$ module load gsl cray-fftw
```


### ⚠️ Caution: GSL dependency

The last time I checked, GSL was made available by the command above and the `Makefile` automatically extracts the required compilation flags. Yet now on Perlmutter it seems to be missing despite `module list` lists `gsl/2.7`: the environmental variable `GSL_ROOT` corresponds to a non-existent directory.

To circumvent this, install `pkg-config` and `gsl` Conda packages:
```console
$ conda install [-c conda-forge] pkg-config gsl -y
```
(note this installs a version of `pkg-config` and `gsl` separate from the system-provided ones).

Add the GSL library to `LD_LIBRARY_PATH`:
```console
$ export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:$(echo $(echo $(pkg-config --libs-only-L gsl) | sed 's/^-L//g'))
```
This step is also needed whenever you run Triumvirate in a new shell session.

## Install Triumvirate

Proceed with installation in development mode as usual through `make`:
```console
$ make -j install useomp=true
```


## Validate installation

Run
```console
$ python -c "from triumvirate._valid_install import validate_installation; validate_installation()"
```
which should return
```
Installation of Triumvirate has been validated.
```