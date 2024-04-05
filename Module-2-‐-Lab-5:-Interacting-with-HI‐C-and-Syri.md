## 3D-DNA
### Create new directory 
````
mkdir 3D-DNA
cd 3D-DNA
````
### Link filtered fasta and juicer output to this folder
````
ln -s /pickett_sphinx/projects/EPP531_AGA/jesseparker/hifiasm_data/Juicer/aligned/merged_nodups.txt .
ln -s /pickett_sphinx/projects/EPP531_AGA/jesseparker/hifiasm_data/MT_CP_removal/assembly-CP_filtered.fasta.filtered .
````
### Load parallel
````
spack load /acgsl7y
````
### Run 3D-DNA 
````
bash /pickett_shared/software/3d-dna-201008/run-asm-pipeline.sh assembly-CP_filtered.fasta.filtered merged_nodups.txt
````

### Finalize 3D-DNA 
````
bash /pickett_shared/software/3d-dna-201008/finalize/finalize-output-w-stats.sh \
        -c 12 \ #no. of chromosomes
        -s 15000 \ #tiny_thresholds
        -l assembly-CP_filtered.fasta.filtered \
       assembly-CP_filtered.fasta.filtered.final.cprops \
        assembly-CP_filtered.fasta.filtered.final.asm \
      assembly-CP_filtered.fasta.filtered.final.fasta \
        final \
        >& assembly-CP_filtered.fasta.filtered.3d_dna_final.out
````