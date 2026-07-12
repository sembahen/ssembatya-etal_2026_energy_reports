[![DOI](https://zenodo.org/badge/265254045.svg)](https://zenodo.org/doi/10.5281/zenodo.10442485)

# ssembatya-etal_2026_submitted_to_environmental_research_energy

**Quantifying the Value of Power Plant Outage Data in Calibrating Power System Models**

Henry Ssembatya<sup>1</sup>, Jordan D. Kern<sup>1\*</sup>, Jingwei Qian<sup>1\*</sup>

<sup>1 </sup> North Carolina State University, Raleigh, NC, USA   


\* Corresponding author: jkern@ncsu.edu

## Abstract
Power plant outage data, when incorporated into power systems models, can influence the models’ hourly representation of thermal generators’ net available capacity and operational dispatch of generating units. This impacts the simulation of grid stress events, which is fundamental to quantifying grid vulnerabilities during hydrometeorological extremes for resource adequacy planning. Different forms of outage data exist, ranging from empirical observations to statistical outage estimates. While power outage models are widely used in the literature, to our knowledge, no previous study has compared and assessed how the choice of outage dataset affects the calibration and parameterization of balancing-authority-scale reduced-nodal Direct Current Optimal Power Flow (DCOPF) models. Here, we utilize nine different outage datasets with varying levels of detail (including time-series outage data developed from the North American Electric Reliability Corporation (NERC)’s Generator Availability Database System (GADS)) to separately calibrate a DCOPF model. Then, we test whether the choice of outage data influences model calibration and the skill of top-performing models, measured in terms of their ability to reproduce historical grid dynamics in an out-of-sample year. The Texas power grid is used as a case study. Our findings reveal that less detailed outage datasets may lead to suboptimal parameter selection, which could result in lower model accuracy during periods of heightened resource adequacy stress (e.g., heat waves). This suggests that outage dataset selection should be a key consideration in model calibration, particularly if models are used in resource adequacy analysis. 

## Journal reference
Ssembatya, H., Kern, J. D., Qian, J. (2026). Quantifying the Value of Power Plant Outage Data in Calibrating Power System Models.

## Code reference
Ssembatya, H., Kern, J. D., Qian, J. (2026). Supporting code for Ssembatya et al. 2026


## Data reference
### Input data
|       Dataset                                   |               Repository Link                                   |               DOI                        |
|:-----------------------------------------------:|:---------------------------------------------------------------:|:----------------------------------------:|
|   Outage datasets                               | xx                                                              | NA                                       |
|   FIScH Output                                  | https://github.com/HydroWIRES-PNNL/broman-etal_2025_wrr         | xx                                       |

### Output data
Reference for each minted data source for your output data.  For example:

Human, I.M. (2021). My output dataset name [Data set]. DataHub. https://doi.org/some-doi-number

_your output data references here_


## Contributing modeling software
| Model | Version | Repository Link | DOI |
|-------|---------|-----------------|-----|
| model 1 | version | link to code repository | link to DOI dataset |
| model 2 | version | link to code repository | link to DOI dataset |
| component 1 | version | link to code repository | link to DOI dataset |

## Reproduce my experiment
Fill in detailed info here or link to other documentation to thoroughly walkthrough how to use the contents of this repository to reproduce your experiment. Below is an example.


1. Install the software components required to conduct the experiment from [contributing modeling software](#contributing-modeling-software)
2. Download and install the supporting [input data](#input-data) required to conduct the experiment
3. Run the following scripts in the `workflow` directory to re-create this experiment:

| Script Name | Description | How to Run |
| --- | --- | --- |
| `step_one.py` | Script to run the first part of my experiment | `python3 step_one.py -f /path/to/inputdata/file_one.csv` |
| `step_two.py` | Script to run the second part of my experiment | `python3 step_two.py -o /path/to/my/outputdir` |

4. Download and unzip the [output data](#output-data) from my experiment 
5. Run the following scripts in the `workflow` directory to compare my outputs to those from the publication

| Script Name | Description | How to Run |
| --- | --- | --- |
| `compare.py` | Script to compare my outputs to the original | `python3 compare.py --orig /path/to/original/data.csv --new /path/to/new/data.csv` |

## Reproduce my figures
Use the scripts found in the `figures` directory to reproduce the figures used in this publication.

| Figure Number(s) | Script Name | Description | How to Run |
| --- | --- | --- | --- |
| 1, 2 | `generate_plot.py` | Description of figure, ie. "Plots the difference between our two scenarios" | `python3 generate_plot.py -input /path/to/inputs -output /path/to/outuptdir` |
| 3 | `generate_figure.py` | Description of figure, ie. "Shows how the mean and peak differences are calculated" | `python3 generate_figure.py -input /path/to/inputs -output /path/to/outuptdir` |

