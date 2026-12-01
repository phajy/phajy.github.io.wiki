Notes on X-ray data analysis tasks relating to spectroscopy and timing for different missions.

## Specific observatories

### XMM-Newton

- One starting point could be the [Streamlined ABC Guide](https://heasarc.gsfc.nasa.gov/docs/xmm/sl/intro.html) provided by [HEASARC](https://heasarc.gsfc.nasa.gov/).
- Also see ESA's [XMM-SAS user guide](https://xmm-tools.cosmos.esa.int/external/xmm_user_support/documentation/sas_usg/USG/).

### NuSTAR

- See the HEASARC [NuSTAR page](https://heasarc.gsfc.nasa.gov/docs/nustar/) which includes a link to the [analysis guide](https://heasarc.gsfc.nasa.gov/docs/nustar/analysis/) page which has a quick start guide.

## Obtaining data from the archive

- You can search for data and download it using the ["HEASARC Browse" interface](https://heasarc.gsfc.nasa.gov/db-perl/W3Browse/w3browse.pl)

## Data preparation

You can group the data to a minimum number of counts per bin, for example, using `grppha` (see the [help file](https://heasarc.gsfc.nasa.gov/ftools/caldb/help/grppha.txt) for more information about [FTOOLS](https://heasarc.gsfc.nasa.gov/ftools/) in general). Here's an example of grouping data to a minimum of 20 counts per bin and setting some of the header keywords.

```
grppha
input_file.fits
output_file_grp.fits
chkey BACKFILE background_pi.fits
chkey RESPFILE rmf.fits
chkey ANCRFILE arf.fits
group min 20
exit
```

When you read the `output_grp.fits` file into whatever fitting program you are using it should read in the grouping flags, as well as the background, RMF, and ARF files in the header.

## Fitting algorithms

A theoretical spectral model can be compared to X-ray data by "folding" the model through the instrument response. This needs to be done because the observed spectram cannot be uniquely inverted (for example, different incoming photon energies might result in the same detector response because it is probabalistic). The folded model can be comapred to the data to generate a statistic such as a $\chi^2$ value where a smaller value of the statistic represents a better fit (although the data can be "overfit" if the model is implausible good given the noise in the data). The job of a fitting algorithm is to adjust the model's knobs (e.g., photon index and normalisation for a powerlaw) to find a range of parameters that provide a statistically acceptable description of the spectrum. There are many ways of doing this. The simplest models are gradient descent models that go "downhill" in the statistic space unitl they arrive at a minimum, but this might not be a global minimum. More sophisticated algorithms are better at not getting trapped in loacl minima and more rigorously exploring a multi-dimensional parameters space. To make things even more difficult, model evaluations can be quite slow, so efficiency is important. Bayesian and Markov-Chain Monte-Carlo methods are often exmployed.

### MCMC

Here are some Markov-Chain Monte-Carlo resources.

- A paper by [Hogg & Foreman-Mackey (2017)](https://arxiv.org/abs/1710.06068), "Data analysis recipes: Using Markov Chain Monte Carlo"
- An [emcee](https://emcee.readthedocs.io/en/stable/) tutorial on [Fitting a model to data](https://emcee.readthedocs.io/en/stable/tutorials/line/)
- An [nDspec](https://ndspec.readthedocs.io/en/latest/index.html) [example fit](https://ndspec.readthedocs.io/en/latest/fit_psd.html#)
- A [SpectralFitting.jl](https://github.com/JuliaAstro/SpectralFitting.jl) [MCMC walkthrough](https://juliaastro.org/SpectralFitting/stable/walkthrough/#MCMC)

## XSPEC

- Many astronomers use XSPEC for fitting spectra. Here's an example walkthrough for loading some XMM data and fitting it with a simple absorbed power-law model.
- To run XSPEC on the group's computers see our [local documentation](https://www.star.bris.ac.uk/local/) (UOB access only) for information on how to set up the paths and initialise [HEASOFT](https://www.star.bris.ac.uk/local/notes/heasoft.html).

Here's a walk through assuming your data set is called `pn_spec_grp.fits` and its header already points to the associated background, RMF, and ARF. The specific data set here is for the AGN MCG--6-30-15. The `ignore` commands exclude fitting the very low and high energy ranges where the instrument calibration is not good. `cps /xs` sets the plot device, and `setp e` sets the x-scale to be energy. `mo tbabs * pow` sets up the absorbed powerlaw model. You can use, e.g., `fit 100` for it to try 100 iterations before asking you to continue. `pl ld de` plots the log of the data with the $\Delta \chi$ residuals.

```
xspec
data pn_spec_grp.fits
ignore 0.-0.5
ignore 10.-**
cpd /xs
setp e
mo tbabs * pow
```

Hit return a few times to choose default values.

```
fit
```

When XSPEC says "Number of trials exceeded: continue fitting?" hit y.

```
pl ld de
```

You should get a plot like this

<img width="840" alt="Screenshot 2024-10-29 at 13 22 05" src="https://github.com/user-attachments/assets/3c7ceffc-b171-40d9-87ff-209697419b30">

Not a great fit, but this shows that your data extraction and XSPEC are working.

### Various tips and tricks

#### Parallel

The [parallel](https://heasarc.gsfc.nasa.gov/docs/software/xspec/manual/node80.html) command might pe particularly useful when doing MCMC fits, running `steppar` (see below), and other computationaly intensive XSPEC tasks.

#### Contour plots of confidence intervals

You can use `steppar` to create a 2D grid that can be used to plot confidence countours. For example, to produce a confidence contour plot of parameter 1 versus parameter 2: step parameter 1 from 1.0 to 10.0 with 20 steps and parameter 2 from 0.1 to 1.0 with 10 steps

```
steppar 1 1.0 10.0 20 2 0.1 1.0 10
plot contour
```

See also the [steppar](https://heasarc.gsfc.nasa.gov/docs/software/xspec/manual/XSsteppar.html) and [plot](https://heasarc.gsfc.nasa.gov/docs/software/xspec/manual/node145.html) instructions (the latter perhaps being the most useful to look at here).

## SpectralFitting.jl

Fergus Baker has been leading the development of [SpectralFitting.jl](https://github.com/JuliaAstro/SpectralFitting.jl) that is a Julia-based spectral fitting package. See the [documentation](https://juliaastro.org/SpectralFitting/stable/).

## nDspec

Another options is [nDspec](https://ndspec.readthedocs.io/en/latest/index.html) which is a Python based fitting package.
