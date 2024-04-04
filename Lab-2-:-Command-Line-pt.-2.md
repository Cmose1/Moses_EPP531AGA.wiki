## 1. Create New project directory and download the Arabidopsis Genome
````
cd moses
mkdir Lab2 
cd Lab2
````
````
wget https://www.arabidopsis.org/download_files/Genes/TAIR10_genome_release/TAIR10_chromosome_files/TAIR10_chr_all.fas.gz
````


## 2. Unzip/Decompress this file
````
gunzip TAIR10_chr_all.fas.gz
````

## 3. Investigate Genome
````
less TAIR10_chr_all.fas.gz
````

## 4. Count the number of chromosomes in genome 
````
cat Araport11_pep_20220914 |grep ">"|wc -l
````

## 5. Download the Protein Sequences and Unzip the File
````
wget https://www.arabidopsis.org/download_files/Sequences/Araport11_blastsets/Araport11_pep_20220914.gz 
gunzip Araport11_pep_20220914.gz 
````

### If necessary, paste following into bash file and save to use spack
````
export SPACK_ROOT=/pickett_shared/spack
PATH=$PATH:$HOME/bin:$SPACK_ROOT/bin
. $SPACK_ROOT/share/spack/setup-env.sh  
````


## 6. Loading Blast from Spack
````
spack list blast 

spack load blast-plus
````

### Download the Zebrafish protein sequences.
````
curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download
````


## 7. Make database for blast.
````
makeblastdb -in zebrafish.1.protein.faa -dbtype prot 

````

## 8. Run blast to compare "mgProteome.fasta" peptide sequence to Zebrafish database.
````

blastp -query ../Commandline_Lab/Lab1Data/mgProteome.fasta  -db zebrafish.1.protein.faa -out zebravsMG.txt #uses blast to compare mgProteome.fast to Zebrafish DB
````

### Repeat same process with Diamond
````


spack list diamond #searches spack for tools containing "diamond"
spack load diamond #loads diamond for use 



makediamonddb -in zebrafish.1.protein.faa -dbtype prot #makes this file master database for diamond




diamond -query ../Commandline_Lab/Lab1Data/mgProteome.fasta  -db zebrafish.1.protein.faa -out zebravsMG.txt #uses diamond to compare mgProteome.fast to Zebrafish DB

````

