# Download data and organize repository

Forked and cloned the Sunflower_RNAseq repository to: ```/home/ely67071/```

Main directory where analysis will be stored: ```${sunflower_data} = /scratch/ely67071/sunflower_data/```
* Raw RNA seq data copied to: ```${sunflower_data}/raw_rna_seq/```
  - The ```raw_rna_seq``` is divided up into 3 subdirectories, each containing 4 runs. Each run contains ~384 paired end sequences.

Download sunflower genome data from [https://www.heliagene.org/ICSG/](https://www.heliagene.org/ICSG/) (requires login info):
* Ha412HOv2.0-20181130: ```${sunflower_data}/genomes/Ha412HOv2.0-20181130/```
* _H. argophyllus_: ```${sunflower_data}/genomes/H_argophyllus/```
* _H. annus_: ```${sunflower_data}/genomes/H_annus/```

# 1. Quality Assessment
Results located: ```${sunflower_data}/rna_fastqc/rna_fastqc_pre_adapter_trimming/```
* Directory structure is the same as in ```raw_rna_seq```: 3 subdirectories, 4 runs per subdirectory...etc.  

Troubleshooting  
* Ran out of memory with 1GB (slurm-14110929.out) - switch to 5GB and only 55% of memory was utilized during the job...3GB is probably enough.

# 2. Adapter Trimming

Troubleshooting  
* Email notification (--mail-user + --mail-type) is not supported by array jobs in Slurm
    - My workaround for this was to add a line to ```Trimm.sh``` which will output each slurm JOBID in the array to a text file (defined in Config)
    - After all the adapter trimming jobs have finished running, run ```grab_exit_codes.sh``` which will extract the Exit Code for each job that was run and make note if any codes are non-zero in a separate text file
* Ran out of memory for some jobs with 10GB, switched to 13GB for all jobs

# 3. Genome Index
I indexed all 3 genomes downloaded. H_argophyllus ran out of memory with 50GB, so changed to 80GB and ran it.
Indexed genomes are located: ```/scratch/ely67071/sunflower_data/genomes/genome_indicies/``` 
* I also copied them over to ```/project2/jmblab/yaklich_rotation/genome_indices/``` just in case the scratch folders are cleared out. 


# 4. Read Mapping
## 4a. Collect junctions 
* All junction novel splice junction files located: ```/scratch/ely67071/sunflower_data/STAR_output/junction_data/```
## 4b. Filter junctions: 
* File containing all of the novel splice junctions for all of the runs: ```/scratch/ely67071/sunflower_data/STAR_output/junction_data/ha412__SJ.filtered.tab```
* I also copied it over to ```/project2/jmblab/yaklich_rotation/``` just in case the scratch folders are cleared out.
## 4c. Read Mapping/Quantification
* The read mapping + quantification steps are combined into one step. This is because for each sample we just want to obtain read counts for each gene. We are using the STAR parameter ```--quantMode GeneCounts``` to output this data, which does this simultaneously as read mapping is performed. The gene count results expected from STAR's GeneCounts will be the same as if performed using htseq (a common RNA quantification software). We are using this method instead of RSEM as we are mapping samples of 3 different species of sunflower (2 wild and 1 cultivated) all to the same Ha412 cultivated genome and RSEM takes quality of mapping into account which is not something we want to have in this specific case. 

Troubleshooting (4a + 4c)
* Email notification (--mail-user + --mail-type) is not supported by array jobs in Slurm
    - My workaround for this was to add a line to ```Read_Mapping.sh``` which will output each slurm JOBID in the array to a text file (defined in Config)
    - After all the adapter trimming jobs have finished running, run ```grab_exit_codes.sh``` which will extract the Exit Code for each job that was run and make note if any codes are non-zero in a separate text file

# 5. Prepare data matrix for DGE analysis
cp all output files from ```--quantMode GeneCounts``` into one directory: ```/scratch/ely67071/sunflower_data/gene_count_data/```
* output file has the format of ${sample_id}ReadsPerGene.out.tab
* there are 4752 GeneCount files (totaling 11GB)   

Then run the ```prepare_edgeR_input.sh``` script which will put the GeneCount files into a format that can be read in using edgeR. The file format needs to be changed as the GeneCounts output has 4 columns: 1-GeneID, 2-unstranded counts, 3-forward strand counts, and 4-reverse strand counts. EdgeR can only read in files with 2 columns (GeneID and one count column). The ```prepare_edgeR_input.sh``` extracts the first and fourth columns from the files.  