``Triumvirate`` reads catalogue data and files assuming they contain the Cartesian coordinate columns ``'x'``, ``'y'`` and ``'z'``.

If your catalogue is in sky coordinates ``'RA'``, ``'DEC'`` and ``'Z'`` (case-sensitive), you can perform the coordinate transform following the demo Python script below. No additional packages need to be installed as the one(s) needed here are dependencies of ``triumvirate``.

```python
"""Construct a :class:`~triumvirate.catalogue.ParticleCatalogue` instance
from a catalogue file (text, FITS, HDF5 etc.) containing sky coordinates
and redshifts.

"""
import astropy.units as u
from astropy.coordinates import SkyCoord
from astropy.cosmology import Cosmology, Planck15, Planck18
from astropy.table import Table

from triumvirate.catalogue import ParticleCatalogue


def get_fiducial_cosmology(name='desi'):
    """Get the fiducial cosmological model from a predefined list.

    Parameters
    ----------
    name : {'desi', 'boss', 'planck15', 'planck18'}, optional
        Name of the fiducial model (default is 'desi').

    Returns
    -------
    :class:`astropy.cosmology.Cosmology`
        Fiducial cosmological model.

    """
    COSMO = {
        'desi': Cosmology(
            h=0.6736,
            Omega0_b=0.04930,
            Omega0_cdm=0.2645,
            A_s=2.083e-09,
            n_s=0.9649,
        ),
        'boss': Cosmology(
            h=0.676,
            Omega0_b=0.0481,
            Omega0_cdm=0.262,
            n_s=0.96,
        ).match(sigma8=0.80),
        'planck15': Planck15,
        'planck18': Planck18,
    }

    return COSMO[name]


def read_sky_catalogue(catalogue_filepath, cosmo='desi'):
    r"""Read a catalogue file containing sky coordinates and add Cartesian
    coordinates in units of :math:`h^{-1}\,\mathrm{Mpc}`.

    Parameters
    ----------
    catalogue_filepath : str
        File path to the catalogue containing sky coordinate columns
        'RA', 'DEC' and 'Z'.
    cosmo : {'desi', 'boss', 'planck15', 'planck18'}, optional
        Name of the fiducial cosmology (default is 'desi').

    Returns
    -------
    :class:`numpy.ndarray`
        Catalogue as a structured data array containing the Cartesian
        coordinate columns 'x', 'y' and 'z'.

    """
    # Read the catalogue file as a data table.
    datatab = Table.read(catalogue_filepath)

    # Extract sky coordinates.
    ra, dec = datatab['RA'] * u.degree, datatab['DEC'] * u.degree

    # Calculate comoving distances from the given redshifts and fiducial
    # cosmological model.
    cosmo = get_fiducial_cosmology(cosmo)
    dc = cosmo.comoving_distance(datatab['Z'])

    # Convert sky to Cartesian coordinates and add to the data table.
    coords = SkyCoord(ra=ra, dec=dec, distance=dc, frame='icrs')

    datatab['x'] = coords.cartesian.x.value * cosmo.h
    datatab['y'] = coords.cartesian.y.value * cosmo.h
    datatab['z'] = coords.cartesian.z.value * cosmo.h

    return datatab


if __name__ == '__main__':

    catalogue_data = read_sky_catalogue("<catalogue-filepath>")

    catalogue = ParticleCatalogue(
        catalogue_data['x'], catalogue_data['y'], catalogue_data['z'],
        nz=catalogue_data['NX'],
        # Total systematic weight: e.g. WEIGHT_COMP * WEIGHT_SYS * WEIGHT_ZFAIL
        ws=catalogue_data['WEIGHT'],
        # Total clustering (optimal) weight: e.g. WEIGHT_FKP
        wc=catalogue_data['WEIGHT_FKP'],
    )

    # Continue your script after here...

```