# SoPhyFit

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23626256.svg)](https://doi.org/10.5281/zenodo.23626256)

**Fitting of soil water retention curves from pressure plates and similar methods, with uncertainty computed from the replicates, and prediction of the pore-size distribution and the unsaturated hydraulic conductivity.**

SoPhyFit is a Windows desktop program. It fits retention models to θ(h) data, reports every parameter and every derived soil property with SD, SE and 95% and 99% confidence intervals, and predicts K(h) and the pore-size distribution from the fitted curve. A step-by-step interface leads from the data to publication-ready figures and tables. No programming is needed.

Developed at the [Chair of Soil Biophysics and Environmental Systems](https://www.lss.ls.tum.de/sbe/), Technical University of Munich. Companion program for evaporation-method (HYPROP) data: [SoPhyHyp](https://github.com/Tum-Soil-Biophysics/SoPhyHyp).

![Page of one sample: pooled fit of three replicates with field capacity and wilting point, and the panels of the single replicates](docs/images/3_sample.png)

## What it does

- **Takes data in any common form:** typed into a table or imported from Excel, with matric potential in cm, hPa or kPa and water content in cm³/cm³ or Vol%; optional replicate labels and weights per point.
- **Six retention models:** van Genuchten, Brooks–Corey, Kosugi, bimodal van Genuchten (Durner), and the PDI variants with adsorbed water for the dry range (Peters, Durner and Iden).
- **Fits or estimates:** fits the curve to measured data, or draws the curve and all derived properties from known parameters.
- **Predicts conductivity** from the fitted curve (Mualem), with Ksat given or predicted from the retention curve (Peters et al., 2023), optionally with isothermal vapor flow (Saito et al., 2006).
- **Derives the soil properties** you need: water content at any head you choose (for example field capacity and wilting point), the head at any water content, plant-available water, pore-size distribution and pore-class volumes (KA5 or your own classes), each with its uncertainty.
- **Produces the outputs for a paper:** figures with a choice of uncertainty band, exact figure sizes in cm, Excel workbooks per sample, a summary workbook and text reports.

## What it offers beyond common fitting tools

- **The soil sample is the statistical unit, not the data point.** SoPhyFit fits each replicate and one pooled curve per sample, and computes SD, a jackknife SE and Student t intervals with n − 1 degrees of freedom from the replicates. Intervals from a fit to stacked points treat every point as independent and are far too narrow.
- **Global optimum, checked.** Besides the fit from the starting values, a multistart search screens quasi-random starting points over the whole parameter space and refines the best ones. The result is never worse than a single local fit, and the output states how many starts reached the best minimum. With only a few heads per sample, Brooks–Corey and bimodal fits from a single start often end in a local minimum; in tests with 600 synthetic data sets the search reached the global minimum every time.
- **Uncertainty for every derived value,** not only for the parameters: field capacity, wilting point, plant-available water, user points and pore classes, computed per replicate and averaged (two-stage).
- **Physically consistent conductivity.** The Mualem tortuosity τ is checked against its model-specific limit (Peters, Durner and Wessolek, 2011), and every predicted K(h) is checked to decrease with drying.
- **Fixed parameters per sample or per replicate,** for example a measured θs, with the mean used for the pooled fit.
- **Batch processing.** Any number of samples in one run, fitted in parallel on all processor cores.

## Key steps

| 1. Enter or import the data, with replicates | 2. Choose the model |
|---|---|
| ![Observations](docs/images/1_observations.png) | ![Models](docs/images/2_models.png) |

| 3. All samples with their fitted curves | 4. Parameters with SD, SE and confidence intervals |
|---|---|
| ![All samples](docs/images/4_all_samples.png) | ![Fitting results](docs/images/5_results.png) |

## Download and install

1. Download `SoPhyFit_Setup_<version>.exe` from **[Releases](https://github.com/Tum-Soil-Biophysics/SoPhyFit/releases/latest)**.
2. Run it and follow the setup wizard. No administrator rights are needed.
3. Start SoPhyFit from the Start menu and create a project and choose **Tutorial 1** on the Data Input page to try it with example data.

Requirements: Windows 10 or 11, 64-bit. SoPhyFit checks for new versions at start (only the latest version number is requested; no data are sent).

## Documentation

The **[User Guide (PDF)](docs/SoPhyFit_User_Guide.pdf)** describes the models, the fitting method, the uncertainty concept and every page of the program. It also opens from **Help → User Guide**.

## How to cite

> Zarebanadkouki, M. (2027). SoPhyFit: Soil physics fitting tool for retention, pore-size distribution and conductivity (Version 1.2.0) [Computer software]. Technical University of Munich. Zenodo. https://doi.org/10.5281/zenodo.23626256

This DOI resolves to the latest version; each release has its own version DOI on [Zenodo](https://zenodo.org/communities/tum-sbe). Please also cite the model you used.

## Feedback

Please report problems or suggest features under **[Issues](https://github.com/Tum-Soil-Biophysics/SoPhyFit/issues)**.

## License

Copyright (c) 2026 Mohsen Zarebanadkouki, Chair of Soil Biophysics and Environmental Systems, Technical University of Munich.

Licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/): free to use and to share unmodified with credit; no commercial use and no distribution of modified versions. See [LICENSE](LICENSE). Provided as is, without warranty.
