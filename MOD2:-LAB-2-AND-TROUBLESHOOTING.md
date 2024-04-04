
### CREATE NEW DIRECTORY FOR TROUBLESHOOTING
````
mkdir Troubleshoot_Hifi
````


## Load Hi-C data into new directory 
````
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R1.fastq.gz .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R2.fastq.gz .
````




## Load Hifi data into new directory 
````
##GROUP 103X##
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/sassafras_samtools_HiFI_reads.fq .
````



## Troubleshooting with (-s) and (--hg-size) parameters
````
#103x_1700_0.45

/sphinx_local/software/hifiasm/hifiasm \
-o Sassafras_V1.0_with_Hi-C_103x_1700_0.45 \
-t 10 \
-s 0.45 \
--hg-size 1700m \
--h1 salbidum01_1334141_S3HiC_R1.fastq.gz \
--h2 salbidum01_1334141_S3HiC_R2.fastq.gz \
sassafras_samtools_HiFI_reads.fq \
>& hifiasm_output.txt
````


````
#103x_1700_0.5

/sphinx_local/software/hifiasm/hifiasm \
-o Sassafras_V1.0_with_Hi-C_103x_1700_0.5 \
-t 10 \
-s 0.5 \
--hg-size 1700m \
--h1 salbidum01_1334141_S3HiC_R1.fastq.gz \
--h2 salbidum01_1334141_S3HiC_R2.fastq.gz \
sassafras_samtools_HiFI_reads.fq \
>& hifiasm_output.txt
````

````
#103x_1700_0.4

/sphinx_local/software/hifiasm/hifiasm \
-o Sassafras_V1.0_with_Hi-C_103x_1700_0.4 \
-t 10 \
-s 0.4 \
--hg-size 1700m \
--h1 salbidum01_1334141_S3HiC_R1.fastq.gz \
--h2 salbidum01_1334141_S3HiC_R2.fastq.gz \
sassafras_samtools_HiFI_reads.fq \
>& hifiasm_output.txt
````



