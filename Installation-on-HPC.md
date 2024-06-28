On HPCs (such as NERSC Perlmutter), it is recommended that you install Triumvirate in development mode (see below) in a clean environment without sourcing an external environment, as solutions to installation within external environments are individual to that environment.

🔔 Installation instructions under the `cosmodesi` environment on NERSC Perlmutter are in this [wiki](https://github.com/MikeSWang/Triumvirate/wiki/Interaction-with-the-%60cosmodesi%60-environment-(NERSC-Perlmutter-only)).


## Clone the repository

In a *clean* login-shell session, change to the directory where you want keep the Triumvirate code repository. Clone and enter the repository:
```bash session
cd <repo-dir>
git clone https://github.com/MikeSWang/Triumvirate.git
cd Triumvirate/
```


## Load software modules

Load the necessary HPC software modules which may include the compiler/package manager and dependencies such as OpenMP, GSL and FFTW.

For NERSC Perlmutter, the following is/are needed:
```bash session
module load cray-fftw
```

❕ GSL was treated as a module before on NERSC, but it is now a system-wide library that does not need to be explicitly loaded.

If you use the Python interface of Triumvirate, you also need the Python/Conda module:
```bash session
module load python
```


## Set up the environment (Python only)

It is recommended that you install the Python package in a separate dedicated Conda environment:
```bash session
conda create -n <env>
conda activate <env>
```

## Build and install

In general, execute
```bash session
make clean
make -j install useomp=true
```
to install an OpenMP-enabled version of Triumvirate.

Replace `install` above with `cppinstall` or `pyinstall` if you only need the C++ or Python interface respectively. See the [official documentation](https://triumvirate.readthedocs.io/en/stable/installation.html) for more details.


## Checks and validation (Python only)

To check the Python package is installed, see if
```bash session
pip list | grep 'Triumvirate'
```
returns a non-empty string.

To check it is installed *correctly*, use this non-public function in Python:
```pycon
>>> from triumvirate import validate_installation as vi
>>> vi()
Installation of Triumvirate has been validated.
True
```
It should return `True` and print out the message "Installation of Triumvirate has been validated.".