Welcome :)

The following scripts are used in a specific project to analyze RNA-seq data from _Vitis vinifera_ in interaction with _Plasmopara viticola_.
We made these scripts available to the community if it can help someone but we don't think we will have time to update them.
All analysis were run on a HPC, no server was used, up to you to adapt it/them.

The python scripts default in term of resource are set for 12 CPU with 4 job in parallel (48cpu) using multiprocessing.

Adjust to your requirement and resource available in the arguments.

For R script no default are set, it up to you to install the different packages:

install.packages(c('DESeq2', 'GGally', 'data.table', 'dplyr', 'forcats', 'ggfortify', 'ggplot2', 'goseq', 'httr', 'jsonlite', 'mgsub', 'purrr', 'splitstackshape', 'sva', 'svglite', 'textshape', 'tidyr', 'tidyverse', 'xlsx', 'xml2'))

Requirements for python scripts:

https://biopython.org/wiki/Download

https://github.com/mourisl/Rcorrector

https://github.com/harvardinformatics/TranscriptomeAssemblyTools

https://github.com/marcelm/cutadapt

https://github.com/BenLangmead/bowtie2

https://github.com/trinityrnaseq/trinityrnaseq

https://www.ebi.ac.uk/interpro/download/InterProScan/ (careful it take a large chunk of disc space with database).

https://github.com/DaehwanKimLab/hisat2

https://github.com/usadellab/Trimmomatic

https://github.com/samtools/samtools

https://rnnh.github.io/bioinfo-notebook/docs/featureCounts.html

https://github.com/BaselAbujamous/clust

**Analysis:**

To build a de novo assembly use **de_novo_trans_pipeline.py, trinity_pipe-py, interproscan_launcher.py** to uncover and annotate genes not present in the reference genome. Require SILVA database to remove rRNA, in our case in addition the P.viticola genome and the Vitis vinifera genome; these three files were concatenate using python to form a **blacklist**.

A classic RNA-seq pre-processing with **transcriptomic_pipeline.py**

The WGCNA script are adapted from Langfelder and Horvath (https://horvath.genetics.ucla.edu/html/CoexpressionNetwork/Rpackages/WGCNA/Tutorials/)

**WGCNA analysis**

Input files are the featureCounts files for **WCGNA_preprocessing_ComBat_seq_vst_table.R**

Input from last script , you will also need so an info file for trait associated experiment (csv format with sample name and associated phenotype defined by a score). 

Depending if it single or multi cultivar experiment : **WGCNA_network_building_exploration.R** or **WGCNA_consensus_network_building_exploration.R**)

To run **WGCNA_consensus_network_building_exploration.R**, you will need to source **function.R**

The modules obtained from WGCNA can be visualized with **go_seq_modules.R**. We reduce the number of gene per module using a threshold on the ModuleMembership. You will also need some files containing association between genes and GO.

If the genes present in modules are too loose **clust_analysis_for_multi_modules.py** can help to tighten the modules and reduce the background noise.
