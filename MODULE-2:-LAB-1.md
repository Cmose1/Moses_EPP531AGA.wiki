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
export PATH=$PATH:/pickett_shared/software/apptainer_unprivileged/bin/
````
### Apply Changes
````
source ~/.bashrc
````



#Run to test LongQC
apptainer exec -B $PWD /sphinx_local/images/longqc_latest.sif* longQC.py --version

#Run LonQC
apptainer exec -B $PWD -B /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/ /sphinx_local/images/longqc_latest.sif* longQC.py sampleqc -x pb-hifi -p 4 -o longqc_out/ m84109_240206_204137_s2.hifi_reads.bc2017.bam



#Load samtools and convert BAM to Fastq

spack list samtools
spack load samtools


samtools bam2fq m84109_240206_204137_s2.hifi_reads.bc2017.bam > sassafras_samtools_HiFI_reads.fq




#To run fastqc on fastq files
spack list fastqc
spack load fastqc

mkdir Hi-C_fastqc
fastqc *fastq.gz -o Hi-C_fastqc




#Load seqtk
spack list seqtk
spack load seqtk@1.3%gcc@8.4.1



#Assemble genome with Hifi data (No Hi-C)
/sphinx_local/software/hifiasm/hifiasm \
-o Sassafras_V1.0_no_Hi-C \
-t 3 \
--hg-size 800m \
sassafras_samtools_HiFI_reads.fq


#Assemble genome with Hifi and Hi-C
/sphinx_local/software/hifiasm/hifiasm \
-o Sassafras_V1.0_with_Hi-C \
-t 3 \
--hg-size 800m \
--h1 salbidum01_1334141_S3HiC_R1.fastq.gz \
--h2 salbidum01_1334141_S3HiC_R2.fastq.gz \
sassafras_samtools_HiFI_reads.fq