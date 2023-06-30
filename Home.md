Welcome :)

The following scripts are used in a specific project to analyze RNA-seq data from _Vitis vinifera_ in interaction with _Plasmopara viticola_.
These scripts are available but will not be updated.

It helps to build a de novo assembly using de_novo_trans_pipeline.py, trinity_pipe-py, interproscan_launcher.py to uncover and annotate genes not present in the reference genome.

A classic RNA-seq data pre-processing with transcriptomic_pipeline.py

Followed by an WGCNA analysis (WCGNA_preprocessing_ComBat_seq_vst_table.R then WGCNA_network_building_exploration.R or WGCNA_consensus_network_building_exploration.R)

To run WGCNA_consensus_network_building_exploration.R, you will need to source function.R

The modules obtained can be visualized with go_seq_modules.R

If the modules are too loose clust_analysis_for_multi_modules.py can help to tighten the modules.
