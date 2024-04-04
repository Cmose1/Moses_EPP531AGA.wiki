### Create New Directory
````
mkdir 01_Data
````


## Symbolically link Hifi data to project directory
````
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/m84109_240206_204137_s2.hifi_reads.bc2017.bam .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/m84109_240206_204137_s2.hifi_reads.bc2017.bam.pbi .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/gbru.m84109_240206_204137_s2.hifi_reads.bc2017.bam.md5 .
````



## Symbolically link Hi-C data to project directory 
````
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R1.fastq.gz .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R2.fastq.gz .
````

# Sassafras Genome Assembly Steps
## Step One: Quality Control of Hifi Data

### Add to bash script
````
nano ~/.bashrc
export PATH=$PATH:/pickett_shared/software/apptainer_unprivileged/bin/
````
### Apply Changes
````
source ~/.bashrc
````

### Run to test LongQC
````
apptainer exec -B $PWD /sphinx_local/images/longqc_latest.sif* longQC.py --version
````

### Run LonQC
````
apptainer exec -B $PWD -B /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/ /sphinx_local/images/longqc_latest.sif* longQC.py sampleqc -x pb-hifi -p 4 -o longqc_out/ m84109_240206_204137_s2.hifi_reads.bc2017.bam
````


## Step 2: Load samtools and convert BAM to Fastq
````
spack list samtools
spack load samtools
````
````
samtools bam2fq m84109_240206_204137_s2.hifi_reads.bc2017.bam > sassafras_samtools_HiFI_reads.fq
````


## Step 3: Quality Control of Hi-C data
### load fastqc with spack
````
spack list fastqc
spack load fastqc
````

### Run FastQC on Hi-C files
````
mkdir Hi-C_fastqc
fastqc *fastq.gz -o Hi-C_fastqc
````


## Downsample Hifi Reads to Assigned Coverage

````
spack list seqtk
spack load seqtk@1.3%gcc@8.4.1
````
````
seqtk sample -s100 sassafras_samtools_HiFI_reads.fq 4762412 > sassafras_hifi_90x.fq
````


# GENOME ASSEMBLY
## Create new bash script named hifiasm.sh
````
nano hifiasm.sh
````

## Paste the following code into hifiasm.sh to run
## Assemble genome with Hifi data (No Hi-C)
````
/sphinx_local/software/hifiasm/hifiasm \
-o Sassafras_V1.0_no_Hi-C \
-t 3 \
--hg-size 800m \
sassafras_samtools_HiFI_reads.fq
````

## Assemble genome with Hifi and Hi-C
````
/sphinx_local/software/hifiasm/hifiasm \
-o Sassafras_V1.0_with_Hi-C \
-t 3 \
--hg-size 800m \
--h1 salbidum01_1334141_S3HiC_R1.fastq.gz \
--h2 salbidum01_1334141_S3HiC_R2.fastq.gz \
sassafras_samtools_HiFI_reads.fq
````

### Create Screen and Run Hifiasm.sh
````
screen -S hifiasm
bash hifiasm.sh
````


# Install Conda for Future Use
## Go to home directory and download file
````
cd ~
wget https://repo.anaconda.com/miniconda/Miniconda3-py39_4.12.0-Linux-x86_64.sh
````
## Run to install conda
````
bash Miniconda3-py39_4.12.0-Linux-x86_64.sh
````


