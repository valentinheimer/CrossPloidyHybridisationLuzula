# Title of the repository: Cross-ploidy hybridisation in Alpine woodrushes is associated with ecological additivity and scale-dependent niche divergence

---

*Brief summary of repository contents.*

Script archive for:\
**Cross-ploidy hybridisation in Alpine woodrushes is associated with ecological additivity and scale-dependent niche divergence**
Authors: Valentin Heimer, Peter Schönswetter, Božo Frajman
Year: 2026

This repository contains scripts to process sequencing reads derived from ddRADseq, vegetation data from small-scale vegetation relevés and morphological data from morphometric measurements of herbarium vouchers. Datasets used for these analyses are organized in a corresponding structure available on Dryad (#####). Demultiplexed ddRADseq reads are available from NCBI under BioProjects PRJNA1313421 and PRJNA1225458.

In the present work, we use a large-scale (n = 519) genomic and ecological dataset to confirm the proposed hybrid origin of the Alpine woodrush Luzula alpina. We further asssess the ecological consequences of cross-ploidy hybridisation across different spatial scales using coarse-grained environmental data from public databases and fine-grained data from plot-level vegetation surveys. Specifically, we test if cross-ploidy hybridisation results in deviations from the expected eco-genetic additivity in the hybrid L. alpina and assess whether its morphology reflects the hybrid origin.

\##################################################

## Description of the repository structure

### Summary of the repository

Scripts in this repository are structured in three folders (Ecological_Analyses, Genomic_Analyses, Morphometric_Analyse) corresponding to the different datasets analysed in the manuscript.
Each of these subfolders contains separate folders for every analysis performed, which contain the most relevant scripts to produce the results presented in the manuscript.



### Schema of data archive

Ecological_Analyses
├── Coarse_grained
│   ├── Niche_breadths_boxplot.R
│   ├── Niche_comparison_RDA_coarse_grained.R
│   └── Niche_modelling.R
└── Fine_grained
    ├── Niche_breadths_boxplot.R
    └── Niche_comparison_fine_grained.R
Genomic_Analyses
├── Alignment
│   └── Alignment.ipynb
├── ExpansionIndex
│   ├── adegenet_functions_VH.R
│   ├── ALP_samples.txt
│   ├── ExpansionIndex.ipynb
│   ├── EXS_samples.txt
│   ├── MUL_samples.txt
│   ├── Prepare_Input.R
│   ├── Range_Expansion_ALP.R
│   ├── Range_Expansion_EXS.R
│   └── Range_Expansion_MUL.R
├── HybridIndex
│   ├── EXS_MUL_samples_noadmixture.txt
│   ├── HybridIndex.ipynb
│   ├── identify_species_specific_SNPs.R
│   ├── introgress.R
│   └── sample_1SNP_per_RAD_locus.py
├── NeighbourNet_PCA
│   ├── adegenet_mixed_ploidy_VH_all.R
│   ├── adegenet_mixed_ploidy_VH_ALP.R
│   ├── adegenet_mixed_ploidy_VH_EXS.R
│   └── adegenet_mixed_ploidy_VH_MUL.R
├── Popstats
│   ├── ALP_popmap_min2.txt
│   ├── EXS_popmap_min2.txt
│   ├── MUL_popmap_min2.txt
│   ├── Piawka_Popstats.ipynb
│   ├── Plot_popstats.R
│   ├── Private_alleles.ipynb
│   └── private_alleles.sh
├── STRUCTURE
│   ├── All_samples
│   │   ├── plot_STRUCTURE.R
│   │   ├── popmap.txt
│   │   └── STRUCTURE_all.ipynb
│   ├── ALP
│   │   ├── plot_STRUCTURE.R
│   │   ├── popmap.txt
│   │   └── STRUCTURE_ALP.ipynb
│   ├── EXS
│   │   ├── plot_STRUCTURE.R
│   │   ├── popmap.txt
│   │   └── STRUCTURE_EXS.ipynb
│   ├── MUL
│   │   ├── plot_STRUCTURE.R
│   │   ├── popmap.txt
│   │   └── STRUCTURE_MUL.ipynb
│   ├── Pophelper.R
│   ├── sample_1SNP_per_RAD_locus.py
│   └── vcf_to_structure.py
└── VariantCalling
    └── GATK.ipynb
Morphometric_Analyses
└── Morphometric_Analyses.r
