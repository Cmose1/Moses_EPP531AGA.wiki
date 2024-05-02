[Download Dependencies](https://github.com/Lavadav/EPP531_AGA/wiki/Genome-Annotation)
### Make New Directory 
````
mkdir annotation
cd annotation
````
### Link Redbud Genome into directory 
````
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Genome_Hap2.fasta .
````

### Build database using perl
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
### Merge Repeat Libraries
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
& Redbud_1.0.0_RMasker.out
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

### Merge downloaded fastq files and compress
````
cat SRR1909126.fastq SRR1909127.fastq > Redbud_rnaseq_single.fastq
gzip Redbud_rnaseq_single.fastq
````
## Star Index Masked Genome
### Link Masked Genome into directory 
````
ln -s /pickett_sphinx/projects/EPP531_AGA/turner/M3Lab1/RepeatMasker/Redbud_Genome_Hap2.fasta.masked
````
### Spack load star
````
spack load star
````
### Star Index Genome
````
STAR \
        --runMode genomeGenerate \
        --genomeDir Hap2 \
        --genomeFastaFiles Redbud_Genome_Hap2.fasta.masked \
        --runThreadN 3

````
### Use star to map RNAseq data to masked genome assembly 
````
STAR \
        --genomeDir Hap2 \
        --readFilesIn paired_end_reads.fastq.gz \
        --readFilesCommand zcat \
        --outFileNamePrefix Redbud_Hap1-rna_single_end \
        --outSAMtype BAM SortedByCoordinate \
        --outSAMstrandField intronMotif \
        --limitBAMsortRAM 107374182400 \
        --runThreadN 10 \
>& star_hap2.out
````
## BRAKER

### Create new directory
````
mkdir BRAKER
cd BRAKER
````
### Copy input files to new directory
````
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Ragtag_Salsa_Hap2.masked.fasta .
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Hap1-rna_Aligned.sortedByCoord.out.bam .
````
### Download orthoDB database
````
wget https://bioinf.uni-greifswald.de/bioinf/partitioned_odb11/Viridiplantae.fa.gz
````
````
gunzip Viridiplantae.fa.gz
````
### Set path for AUGUSTUS and BRAKER config files
````
export BRAKER_SIF=/sphinx_local/images/braker3_latest.sif
export AUGUSTUS_CONFIG_PATH=/home/lyadav/miniconda3/envs/busco/config
echo $AUGUSTUS_CONFIG_PATH
````
### Set AUGUSTUS config path in singularity shell
````
singularity shell -B $PWD $BRAKER_SIF
export AUGUSTUS_CONFIG_PATH=/home/lyadav/miniconda3/envs/busco/config
echo $AUGUSTUS_CONFIG_PATH
````
### Exit Shell
````
#crtl+D
````
### Make new directory for BRAKER output
````
mkdir braker_hap1
````
### Run BRAKER 
````
singularity exec -B $PWD /sphinx_local/images/braker3_latest.sif braker.pl --genome=Redbud_Ragtag_Salsa_Hap2.masked.fasta \
--bam=Redbud_Hap1-rna_Aligned.sortedByCoord.out.bam \
--prot_seq=Viridiplantae.fa \
--workingdir=braker_hap1 \
--threads 5 \
--useexisting \
--gff3 \
--AUGUSTUS_CONFIG_PATH $AUGUSTUS_CONFIG_PATH \
--species=Ccanadensis
````
### Check GFF file stats
````
cat braker.gff3 | awk '{a[$3]++}END{for(k in a){print k,a[k]}}'
````
## EnTAP

### Make new directory 
````
mkdir entap
cd entap
````
### Copy BRAKER output into new directory 
````
cp /pickett_sphinx/projects/EPP531_AGA/turner/M3Lab1/Braker/braker_hap1/braker_aa_busco .
````
### Rename this file 
````
mv braker.aa Ccanadensis_protein_hap1.fasta
````

### Spack load all dependencies
````
spack load diamond
spack load rsem
spack load interproscan
spack load transdecoder
````

### Run EnTAP
````
/sphinx_local/software/EnTAP-1.0.0/bin/EnTAP \
--runP \
-i Ccanadensis_protein_hap1.fasta \
--ini /sphinx_local/software/EnTAP-1.0.0/entap_config_Oct2023.ini \
-d /sphinx_local/software/EnTAP-1.0.0/bin/uniprot_sprot.dmnd \
-t 5
````





