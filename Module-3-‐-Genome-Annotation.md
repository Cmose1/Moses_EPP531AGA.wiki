[Download Dependencies](https://github.com/Lavadav/EPP531_AGA/wiki/Genome-Annotation)
## Make New Directory 
````
mkdir annotation
cd annotation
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
## Merge Repeat Libraries
````
cat /pickett_shared/software/RepeatMasker/Libraries/eudicotyledons-rm.fa /pickett_shared/software/RepeatMasker/Libraries/RMRB.fasta /pickett_sphinx/projects/EPP531_AGA/turner/M3Lab1/RepeatModeler/Redbud-families.fa > Redbud_totalRepeatLib.fa
````
## Run Repeat Masker
````
#Mask genome

/pickett_sphinx/projects/EPP531_AGA/turner/M3Lab1/RepeatModeler/Redbud-families.fa/Redbud_totalRepeatLib.fa \
-e rmblast \
-pa 3 \
-nolow \
-xsmall \
-gff \
Redbud_Genome_Hap2.fasta \
>& Redbud_1.0.0_RMasker.out
````


## Download RNAseq data from NCBI

###  Make new text file
````
nano srr-accession.txt 
````
````
#add following script
SRR10584713
SRR21411472
SRR21411471
````
### Download RNAseq Data
````
spack load sratoolkit

for i in $(cat srr_accessions.txt);
do
    prefetch $i && fasterq-dump $i
done
````



