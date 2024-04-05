## Make working directory and activate Busco
````
mkdir Busco
cd Busco
````
````
conda activate Busco
````


## Symbolically link chosen FASTA file to new directory
````
mv /pickett_sphinx/projects/EPP531_AGA/turner/M2Lab2/analysis/Sassafras_V1.0_with_Hi-C_0.5.hic.hap1.p_ctg.fasta
````

## Check if Busco is loaded 
````
singularity exec -B $PWD /sphinx_local/images/ezlabgva-busco-v5.6.1_cv1.img busco --help
````

## Run Busco on genome assembly 
````
singularity exec -B $PWD /sphinx_local/images/ezlabgva-busco-v5.6.1_cv1.img busco -i Sassafras_V1.0_with_Hi-C_0.5.hic.hap1.p_ctg.fasta -m genome -l embryophyta -c 5 -o busco_results
````

# To Remove Chloroplast genome from assembly:
### Make new sub-directory
````
mkdir MT_CP_removal
cd MT_CP_removal
````
## Link Chloroplast and Mitochondrial genomes to new directory
````
````

## Map assembly to Chloroplast Genome
````
spack load minimap2
````
````
minimap2 -t 5 -x asm5 S_albidum_plastome.fasta /pickett_sphinx/projects/EPP531_AGA/turner/M2Lab2/analysis/Sassafras_V1.0_with_Hi-C_0.5.hic.hap1.p_ctg.fasta > Sassafras_cp_alignment.paf
````

## Bring python tools into current directory 
````
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Busco/find_scaffolds_by_paf_coverage.py .
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Busco/remove_contigs_by_name.py .
````

## Find list of mapping scaffolds with python tools
````
python3 find_scaffolds_by_paf_coverage.py Sassafras_cp_alignment.paf > Alignment_list.txt
````

## Remove mapping contigs to filter fasta file 
````
python remove_contigs_by_name.py Sassafras_cp_alignment_list.txt /pickett_sphinx/projects/EPP531_AGA/turner/M2Lab2/analysis/Sassafras_V1.0_with_Hi-C_0.5.hic.hap1.p_ctg.fasta
mv /pickett_sphinx/projects/EPP531_AGA/turner/M2Lab2/analysis/Sassafras_V1.0_with_Hi-C_0.5.hic.hap1.p_ctg.fasta.filtered ./Sassafras_CP_filtered.fasta
````

# Remove Mitochondria Genome from Chloroplast filtered assembly
## Map Chloroplast filtered assembly to mitochondrial genome 
````
minimap2 -t 5 -x asm5 C_camphora_mito.fasta Sassafras_CP_filtered.fasta > Sassafras_cpfltrd_mt_alignment.paf
````
## Use python tools to find mappign scaffold 
````
python3 find_scaffolds_by_paf_coverage.py Sassafras_cpfltrd_mt_alignment.paf > Sassafras_cpfltrd_mt_alignment_list.txt
````

## Remove mitochondrial genome
````
python remove_contigs_by_name.py Sassafras_cpfltrd_mt_alignment_list.txt Sassafras_CP_MT_filtered.fasta
mv Sassafras_CP_filtered.fasta.filtered Sassafras_CP_MT_filtered.fasta
````

