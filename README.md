# Statistical and Bayesian Analysis of Gaia DR3 Open Clusters

This repository contains three assignments completed as part of an MSc Astronomy and Astrophysics course. Together, the notebooks form a progressive analysis of stellar clusters using Gaia DR3 astrometric data.

The project begins with exploratory data analysis and statistical testing across multiple open clusters, then focuses on modelling the radial density profile of **Ruprecht 121**, and finally applies Bayesian inference and Markov Chain Monte Carlo methods to estimate its distance, structural parameters and mass.

## Project Overview

The analysis includes:

* Cleaning and exploring astronomical catalogue data
* Selecting likely cluster members using membership probabilities
* Visualising multidimensional astrometric distributions
* Performing statistical hypothesis tests
* Investigating correlations between cluster properties
* Modelling stellar density with a King profile
* Estimating parameter uncertainties using grid searches and bootstrapping
* Applying Bayesian inference to parallax measurements
* Sampling posterior distributions using MCMC
* Examining correlations between physical model parameters

## Repository Contents

### `01_exploratory_cluster_analysis.ipynb`

Exploratory and statistical analysis of multiple Gaia DR3 open clusters.

The notebook includes:

* Selection of clusters containing large numbers of stars
* Separation of likely and less-likely members using a membership-probability threshold
* Scatter-matrix visualisations of:

  * Right ascension
  * Declination
  * Parallax
  * Proper motion in right ascension
  * Proper motion in declination
* Comparison of stellar populations selected by their position within a cluster
* Independent two-sample t-tests
* Calculation of cluster-level properties such as:

  * Number of stars
  * Mean and standard deviation of parallax
  * Angular cluster size
  * Mean proper motion
  * Proper-motion dispersion
* Pearson and Spearman correlation analysis
* Log transformations for skewed and non-linear distributions

The analysis shows how high-probability cluster members occupy more compact regions of astrometric parameter space than lower-probability members. It also explores relationships between cluster size, parallax dispersion and proper-motion dispersion.

### `02_king_profile_fitting.ipynb`

Modelling of the radial stellar-density distribution of the open cluster **Ruprecht 121**.

The notebook includes:

* Selection of stars belonging to Ruprecht 121
* Calculation of the radial angular separation of each star from the cluster centre
* Construction of radial bins
* Calculation of stellar surface density and associated uncertainties
* Implementation of a King density profile
* Least-squares optimisation using `lmfit`
* Estimation of:

  * Central stellar density, $\rho_0$
  * Core radius, $r_c$
  * Tidal radius, $r_t$
* Confidence-interval estimation using a chi-squared grid
* Bootstrap uncertainty estimation
* Comparison of density profiles for stellar subsamples divided by:

  * G-band magnitude
  * Absolute proper motion
* Statistical comparison of models with shared and independent parameters

This notebook demonstrates how parametric models can be fitted to observational data and how different uncertainty-estimation methods affect the resulting parameter constraints.

### `03_bayesian_distance_and_mass_inference.ipynb`

Bayesian inference of the distance and physical properties of Ruprecht 121.

The notebook includes:

* Correction and analysis of Gaia parallax measurements
* Construction of a parallax likelihood
* Comparison of uniform and physically motivated distance priors
* Estimation of the posterior distance distribution
* Comparison with the inverse weighted-mean parallax method
* Investigation of how reducing the sample to ten stars affects the posterior
* Calculation of the cluster proper-motion variance
* Extension of the King profile to include physical parameters
* MCMC sampling using `emcee`
* Inspection of walker chains and convergence
* Creation of a corner plot using `corner`
* Estimation of posterior distributions for:

  * Central stellar density
  * Tidal radius
  * Cluster distance
  * Proper-motion variance
  * Cluster mass

The full stellar sample gives a distance estimate of approximately **1.929 kpc**. The analysis also shows that using only ten stars produces a broader posterior, illustrating the loss of precision caused by a smaller sample.

The MCMC results reveal correlations between some model parameters, particularly the tidal radius and cluster mass.

## Data

The notebooks use the following FITS catalogue:

```text
gaiadr3_cluster_stars.fits
```

This file contains Gaia DR3 measurements for stars associated with a collection of stellar clusters.

The dataset is not included in this repository. To run the notebooks, place the FITS file in the same directory as the notebooks:

```bash
gaia-dr3-open-cluster-analysis/
├── 01_exploratory_cluster_analysis.ipynb
├── 02_king_profile_fitting.ipynb
├── 03_bayesian_distance_and_mass_inference.ipynb
├── gaiadr3_cluster_stars.fits
└── README.md
```

## Technologies and Libraries

The analysis was completed in Python using:

* Python
* Jupyter Notebook
* NumPy
* Pandas
* Matplotlib
* Seaborn
* SciPy
* Astropy
* lmfit
* emcee
* corner
* multiprocess

The required packages can be installed with:

```bash
pip install numpy pandas matplotlib seaborn scipy astropy lmfit emcee corner multiprocess
```

## Running the Project

Clone the repository:

```bash
git clone https://github.com/gianniskyriakop/gaia-dr3-open-cluster-analysis.git
cd gaia-dr3-open-cluster-analysis
```

Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scipy astropy lmfit emcee corner multiprocess
```

Place `gaiadr3_cluster_stars.fits` in the repository directory and start Jupyter:

```bash
jupyter notebook
```

The notebooks are intended to be followed in numerical order:

1. `01_exploratory_cluster_analysis.ipynb`
2. `02_king_profile_fitting.ipynb`
3. `03_bayesian_distance_and_mass_inference.ipynb`

## Skills Demonstrated

* Exploratory data analysis
* Astronomical catalogue analysis
* Data cleaning and filtering
* Statistical hypothesis testing
* Correlation analysis
* Scientific data visualisation
* Non-linear model fitting
* Uncertainty estimation
* Bootstrapping
* Bayesian statistics
* Markov Chain Monte Carlo sampling
* Interpretation of posterior distributions
* Scientific communication

## Notes

This project was originally completed as three assignments for an MSc course. Some supporting functions were based on or adapted from material provided during the course. The analysis and interpretation were completed for educational purposes.

