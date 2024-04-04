## 1. Create New project directory and download the Arabidopsis Genome
````
cd moses
mkdir Lab2 
cd Lab2



wget https://www.arabidopsis.org/download_files/Genes/TAIR10_genome_release/TAIR10_chromosome_files/TAIR10_chr_all.fas.gz
````


2. Unzip/Decompress the file,
3. See What the genome looks like.
4. Count the number of chromosomes.
5. Download the Protein Sequences.

https://www.arabidopsis.org/download_files/Sequences/Araport11_blastsets/Araport11_pep_20220914.gz

6. Loading the program "Blast"
Download the Zebrafish protein sequences.

curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download

7. Make database for blast.
8. Run blast to compare "mgProteome.fasta" peptide sequence to Zebrafish database.
9. Discuss the results.
10. Run the same commands using program "Diamond".



````
####Create new project directory in personal directory 
 #enters project directory 



wget https://www.arabidopsis.org/download_files/Genes/TAIR10_genome_release/TAIR10_chromosome_files/TAIR10_chr_all.fas.gz #downloads online files directly to project directory, in this case the Arabidopsis genome
    ###File should save directly to project directory



gunzip TAIR10_chr_all.fas.gz #Unzips downloaded files, success indicated by file name going from red to white in project directory 





less TAIR10_chr_all.fas #opens file to see what the genome looks like

grep ">" TAIR10_chr_all.fas #counts number of chromosomes in file, result is 7 





wget https://www.arabidopsis.org/download_files/Sequences/Araport11_blastsets/Araport11_pep_20220914.gz #downloads Arabidopsis protein sequences to project directory

gunzip Araport11_pep_20220914.gz #unzips file




cat Araport11_pep_20220914 |grep ">"|wc -l ##Counts number of chromosomes in selected file with no manual counting. Result is 48274




     ####LOADS SPACK
export SPACK_ROOT=/pickett_shared/spack
PATH=$PATH:$HOME/bin:$SPACK_ROOT/bin
. $SPACK_ROOT/share/spack/setup-env.sh  





spack list blast #searches spack for all tools with "blast" in name 

spack load blast-plus #loads specific tool needed from spack





curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download #downloads zebrafish protein sequences directly to project directory

makeblastdb -in zebrafish.1.protein.faa -dbtype prot #makes this file master database for blast

blastp -query ../Commandline_Lab/Lab1Data/mgProteome.fasta  -db zebrafish.1.protein.faa -out zebravsMG.txt #uses blast to compare mgProteome.fast to Zebrafish DB







spack list diamond #searches spack for tools containing "diamond"
spack load diamond #loads diamond for use 



makediamonddb -in zebrafish.1.protein.faa -dbtype prot #makes this file master database for diamond




diamond -query ../Commandline_Lab/Lab1Data/mgProteome.fasta  -db zebrafish.1.protein.faa -out zebravsMG.txt #uses diamond to compare mgProteome.fast to Zebrafish DB









