Welcome to the MR-Twin wiki! This repository contains software for the MR-Twin paper ("Leveraging family data to design Mendelian Randomization that is provably robust to population stratification"). We recommend at least skimming the introduction of the paper first, to make the software more understandable.

### Installation

Installation is simple -- simply clone the repository: 

```git clone https://github.com/nlapier2/MR-Twin.git```

The package is coded in Python. The dependencies are numpy, scipy, and statsmodels, which can be installed easily e.g. via pip or conda.


### Usage

The main user-facing script is mrtwin.py. This runs the MR-Twin method. Below, we provide a brief overview of how to run this script. We recommend reading the Demo wiki page (https://github.com/nlapier2/MR-Twin/wiki/Demo) and running the demo for a concrete example.

The main method in mrtwin.py is mrtwin. This method requires five arguments: beta_e, se_e, beta_o, se_o, outcome_trait. The first four are numerical vectors containing the effect sizes (betas) and standard errors (se) for SNPs on the exposure and outcome trait. These are generally ascertained from a large external GWAS. The last is a vector containing the phenotype values of the outcome trait measured in the family data (NOT the external GWAS).

Most of the remaining arguments allow the user to specify which family data they have available. If the user has trio data, they need to provide the genotypes of the parents (par1_geno and par2_geno) and of the children (child_geno). These are matrices (i.e. 2-d numpy arrays) where each column is a SNP and each row is a sample/person. If the user has only one parent available, they simply do not specify par2_geno. If the user has sibling data available, they provide sib_genos, which is a 3-d numpy array where each entry is the genotype matrix for a sibling.

Finally, the user can specify num_twins (the number of digital twins to simulate) and mr_method, which can be 'ivw', 'egger', 'median', or 'mode'. We recommend leaving these at their default values of 999 and ivw. There is also a num_procs flag, specifying the number of processing cores to use in parallel; by default it is set to 1. If set to greater than 1, multiprocessing is used to generate digital twins and compute their statistics in parallel, speeding up MR-Twin.

Generally the easiest way to run mrtwin is to compile the necessary input files, read them in using numpy, and then call mrtwin. An example of this is shown in the Demo page.

### Other Scripts

The other scripts are mainly helpers for the mrtwin script and are unlikely to be run by the user directly.

* generate_offspring.py contains methods for simulating digital twins from trio, duo, or sibling data.
* mr_functions.py contains functions implementing some popular MR methods, as well as functions for computing the MR-Twin statistics.
* KDE.py is a helper script used in the MR-Mode method. For more details, see https://doi.org/10.1093/ije/dyx102 and the MendelianRandomization R package.