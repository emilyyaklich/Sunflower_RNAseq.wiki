# Download data and organize repository

Forked and cloned the Sunflower_RNAseq repository to: ```/home/ely67071/Sunflower_RNAseq```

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


# 4. Read Mapping
## 4a. Collect junctions 
* All junction novel splice junction files located: ```/scratch/ely67071/sunflower_data/STAR_output/junction_data/```
## 4b. Filter junctions: 
* File containing all of the novel splice junctions for all of the runs: ```/scratch/ely67071/sunflower_data/STAR_output/junction_data/ha412__SJ.filtered.tab```
## 4c. Read Mapping/Quantification
Results located: ```${sunflower_data}/STAR_output/```
* Directory structure is the same as in ```raw_rna_seq```: 3 subdirectories, 4 runs per subdirectory...etc.
The read mapping + quantification steps are combined into one step. This is because for each sample we just want to obtain read counts for each gene. We are using the STAR parameter ```--quantMode GeneCounts``` to output this data, which does this simultaneously as read mapping is performed. The gene count results expected from STAR's GeneCounts will be the same as if performed using htseq (a common RNA quantification software). We are using this method instead of RSEM as we are mapping samples of 3 different species of sunflower (2 wild and 1 cultivated) all to the same Ha412 cultivated genome and RSEM takes quality of mapping into account which is not something we want to have in this specific case. 

Troubleshooting (4a + 4c)
* Email notification (--mail-user + --mail-type) is not supported by array jobs in Slurm
    - My workaround for this was to add a line to ```Read_Mapping.sh``` which will output each slurm JOBID in the array to a text file (defined in Config)
    - After all the adapter trimming jobs have finished running, run ```grab_exit_codes.sh``` which will extract the Exit Code for each job that was run and make note if any codes are non-zero in a separate text file

# 5. Prepare data matrix for DGE analysis
cp all output files from GeneCounts located in ```{sunflower_data}/STAR_output/``` into one directory: ```/scratch/ely67071/sunflower_data/gene_count_data/```
* output file has the format of ${sample_id}ReadsPerGene.out.tab
* there are 4572 GeneCount files (totaling 9.5GB)   

Then run the ```prepare_edgeR_input.sh``` script which will put the GeneCount files into a format that can be read in using edgeR. The file format needs to be changed as the GeneCounts output has 4 columns: 1-GeneID, 2-unstranded counts, 3-forward strand counts, and 4-reverse strand counts. EdgeR can only read in files with 2 columns (GeneID and one count column). The ```prepare_edgeR_input.sh``` extracts the first and fourth columns from the files (the data we are using is reverse-stranded).  

---
The below steps outline the analysis that I completed after using the pipeline...but just storing the workflow here for now.

# 6. Read data into EdgeR and collapse replicates
Scripts mentioned below are located in: ```{sunflower_analysis}/home/ely67071/sunflower_stress_analysis/```    
 
I wrote a wrapper script ```run_load_GC_data_and_sum_reps.sh``` which will submit the R script ```load_GC_data_and_sum_reps.R```. The R script needs a job with around 100GB of memory to run, so easier to run it on the cluster. The output is a DGElist containing the count data with replicates collapsed: ```summed_reps_all.Rdata```

# 7. Normalize/pre-filter/plot MDS
```plot_MDS.R``` will take the data matrix created in step 6, filter and normalize the data in EdgeR (TMM method). A MDS plot will then be generated of the data colored by Type (RHA, HA, Hybrid, Wild Ann, or Wild Arg). This plot can be used in order filter the data for QC (mislabeled/outlier/etc.). This step is performed using the EdgeR program.
* ```ID_key.xlsx``` contains metadata...need this file. Located in ```/home/ely67071/```
* samples labeled H11 and H12 are removed (not present in metadata, so can't use)

![mds_plot](https://user-images.githubusercontent.com/44010226/197570661-6052d356-384f-4b12-88c3-811ecc8ab257.png)

# 8. Run the DGE analysis
```run_DGE.R``` will run the differential expression analysis using DESeq2. It is important to note that the DGElist matrix generated in step 6 (using EdgeR) is converted to the DESeqDataSet matrix in order to run the analysis in DESeq2. I chose to use DESeq2 for this analysis as the documentation is clearer for how to make the analysis contrasts. In the future, I would like to use either DESeq2 or EdgeR for the entire analysis, but I need to spend more time into looking into the setup of EdgeR contrasts, which I did not have time for at the moment. 
* Hybrids are removed from the analysis
* The following samples were removed based on the MDS plot generated in step 7 (cross-referenced with ED's list of samples in the [README](https://github.com/EDitt/SaltxNut)):
    - 37 
    - 323
    - 294
    - 186
    - 294
    - 157   

The above list can change in the future, just based on initial MDS plot.   
   Output results are in ```DESeq_dataset_results.RData```
Individual csv files are output depending on the contrasts being made.
### Model 1: ~0+Type+Treatment
* ```{sunflower_analysis}/species/``` contains the csv files where DGE is being compared overall between all 3 species (Cult, WildArg, WildAnn)
* ```{sunflower_analysis}/treatments/``` contains the csv files where DGE is being compared overall between all 3 treatments (LowNut, HighSalt, combo)

### Model 2: ~0+Group
Where group could be 1 of 12 levels: {species}Control, {species}Combo, {species}HighSalt, {species}LowNut and {species}=Cult, WildAnn, or WildArg
* ```{sunflower_analysis}/species_v_treatment/salt/``` contains the csv files where DGE is being compared between salt and control for all 3 species
* ```{sunflower_analysis}/species_v_treatment/lownut/``` contains the csv files where DGE is being compared between lownut and control for all 3 species
* ```{sunflower_analysis}/species_v_treatment/combo/``` contains the csv files where DGE is being compared between combo and control for all 3 species

# 9. Analyze DGE analysis
* need [Functions.R](https://github.com/EDitt/SaltxNut/blob/master/Functions.R) written by ED   
Run ```analyze_DGE.R``` which will take the output from step 8 and compare lists of DE genes and create an upset plot for each directory outlined above.

### 1. Number of overall differentially expressed genes between three different species (all treatment groups included)
Based on Model 1

![species](https://user-images.githubusercontent.com/44010226/197868464-0078ccca-c990-44fe-9425-d2e696728fff.png)

### 2. Number of overall differentially expressed genes between three different treatments (all species included)
Based on Model 1

![treatment](https://user-images.githubusercontent.com/44010226/197868614-65ac6623-92b0-468d-b225-1e0fd6475c73.png)

### 3. Number of differentially expressed genes between control and salt treatment for each species
Based on Model 2

![species_v_salt](https://user-images.githubusercontent.com/44010226/197868759-64995d26-a9d0-4788-940f-a3eb4042adab.png)

### 4. Number of differentially expressed genes between control and low nutrient treatment for each species
Based on Model 2

![species_v_lownut](https://user-images.githubusercontent.com/44010226/197868930-bb34c9ac-8456-4abf-82ef-9de354192777.png)

### 5. Number of differentially expressed genes between control and combo treatment for each species
Based on Model 2

![species_v_combo](https://user-images.githubusercontent.com/44010226/197869004-ca1b6312-df98-4b12-add8-b9ee594c3272.png)


