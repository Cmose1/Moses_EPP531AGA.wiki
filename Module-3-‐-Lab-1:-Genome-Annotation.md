[Download Dependencies](https://github.com/Lavadav/EPP531_AGA/wiki/Genome-Annotation)
## Make New Directory 
````
mkdir annotation
````
## Link Redbud Genome into directory 
````
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Genome_Hap2.fasta .
````

## Build database using perl
````
spack load /ajwoixl
````
````
/pickett_shared/software/RepeatModeler-2.0.3/BuildDatabase -name Redbud -engine ncbi Redbud_Genome_Hap2.fasta
````

## Run RepeatModeler on database
````
/pickett_shared/software/RepeatModeler-2.0.3/RepeatModeler -pa 3 -engine ncbi -database Redbud 2>&1 | tee 00_Redbud_repeatmodeler.log
````