# Stars, galaxies and quasars in SDSS

Using machine learning to classify objects in the Sloan Digital Sky Survey (Data Release 17).

**Status:** in progress

## The question

How well can stars, galaxies and quasars be told apart from their colours alone, and how much does adding redshift help? Redshift needs a spectrum, which most objects in an imaging survey don't have, so the colour-only result matters most in practice.

## Data

Magnitudes in five bands (u, g, r, i, z), redshifts and spectroscopic classes from the `SpecPhoto` view, downloaded with an SQL query on [SkyServer](https://skyserver.sdss.org/dr17/).

## Plan

- [ ] Write the SQL query and download a sample
- [ ] Clean the data and plot colour-colour diagrams
- [ ] Train a simple baseline model on colours only
- [ ] Try a stronger model, then add redshift and compare
- [ ] Look at which objects are misclassified, and why
