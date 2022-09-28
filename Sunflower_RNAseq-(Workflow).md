# Download data and organize repository

Forked and cloned the Sunflower_RNAseq repository to: ```/home/ely67071/```

Main directory where analysis will be stored: ```${sunflower_data} = /scratch/ely67071/sunflower_data/```
* Raw RNA seq data copied to: ```${sunflower_data}/raw_rna_seq/```

Download sunflower genome data from [https://www.heliagene.org/ICSG/](https://www.heliagene.org/ICSG/) (requires login info):
* Ha412HOv2.0-20181130: ```${sunflower_data}/genomes/Ha412HOv2.0-20181130/```
* _H. argophyllus_: ```${sunflower_data}/genomes/H_argophyllus/```
* _H. annus_: ```${sunflower_data}/genomes/H_annus/```

# Quality Assessment

Troubleshooting  
* Ran out of memory with 1GB (slurm-14110929.out) - switch to 5GB and only 55% of memory was utilized during the job...3GB is probably enough.

# Adapter Trimming

Troubleshooting  
* Mail flags in AT_BATCH (Config) don't seem to be working...tried a few different things (rearranging order, putting directly into the Sunflower_RNAseq.sh script, for example), not sure if it is due to using an array?
    - Verified that all jobs ran correctly using ```sacct-gacrc``` instead of filtering email output for this step
* Ran out of memory for some jobs with 10GB, switched to 13GB for all jobs