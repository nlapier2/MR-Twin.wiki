Welcome to the MR-Twin wiki! This repository contains software for the MR-Twin paper ("Leveraging family data to design Mendelian Randomization that is provably robust to population stratification").

### Installation

Installation is simple -- simply clone the repository: 

```git clone https://github.com/nlapier2/MR-Twin.git```

The package is coded in Python. The dependencies are numpy, scipy, and statsmodels, which can be installed easily e.g. via pip or conda.


### Usage

The main user-facing script is mrtwin.py. This runs the MR-Twin method. Below, we provide a brief overview of how to run this script. We recommend reading the Demo wiki page and running the demo for a concrete example.

### Other Scripts

* generate_offspring.py contains methods for simulating digital twins from trio, duo, or sibling data.
* mr_functions.py contains functions implementing some popular MR methods, as well as functions for computing the MR-Twin statistics.
* KDE.py is a helper script used in the MR-Mode method. For more details, see https://doi.org/10.1093/ije/dyx102 and the MendelianRandomization R package.