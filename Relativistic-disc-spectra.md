_Work in progress_

# Overview

The simplest (but not necessarily realistic!) model of a relativistic accretion disc is an optically thick (i.e., opaque), geometrically thin (i.e., $\theta = \pi/2$) disc around the black hole. The disc has an inner radius at the Innermost Stable Circular Orbit (ISCO) around the black hole, which depends on the black hole spin, and extends out to large radii. This disc is illuminated by X-rays and produces a back-scattered "reflection" spectrum with prominent iron $\text{K}\alpha$ fluorescence line. The observed energy and intensity of this line is modified by a combination of Doppler, transverse-Doppler, gravitational red-shifting, and light bending effects. The overall shape of the iron line can be calculated by taking into account all of these effects.

# Testing general relativity

X-ray spectral fitting can also be used to test if the Kerr metric, used to describe spinning black holes, provides a good description of the spacetime close to a black hole. A review article describing this approach is provided by [Bambi (2022)](https://ui.adsabs.harvard.edu/abs/2022arXiv221005322B).

# Papers

- [Bambi (2022)](https://ui.adsabs.harvard.edu/abs/2022arXiv221005322B), "Testing Gravity with Black Hole X-Ray Data"
- [Tanaka et al. (1995)](https://ui.adsabs.harvard.edu/abs/1995Natur.375..659T/abstract), "Gravitationally redshifted emission implying an accretion disk and massive black hole in the active galaxy MCG-6-30-15". A very convincing detection of a broad iron line in an active galactic nucleus using ASCA X-ray observations.

# Numerical models of relativistic spectral distortions

## Gradus

You can use the [Gradus.jl](https://github.com/astro-group-bristol/Gradus.jl) relativistic ray tracing software to model the effects of General Relativity on the emission spectra from the accretion disc. This is written in [[Julia]] with accompanying [instructions](https://astro-group-bristol.github.io/Gradus.jl/dev/).

_Note_: if you run into an `ERROR: cannot find name corresponding to UUID` please see [this issue](https://github.com/astro-group-bristol/Gradus.jl/issues/221), as you need to fix the General Julia registry.


