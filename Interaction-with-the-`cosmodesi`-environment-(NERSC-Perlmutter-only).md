The following guide is specific to NERSC Perlmutter and concerns the installation of Triumvirate under the `cosmodesi` environment. It has been tested on a single user's account and does not guarantee success for other users depending on their set-up; nonetheless it should help.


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

Needless to say, if Python is used the relevant module should also be loaded:
```console
$ module load python
```


## Install Triumvirate

Clone the latest release/current repository with Git, e.g.
```console
$ git clone https://github.com/MikeSWang/Triumvirate.git
```
(also remove any previous downloads first in case of contamination).

Enter the cloned repository, and proceed with installation in development mode as usual through `make`:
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