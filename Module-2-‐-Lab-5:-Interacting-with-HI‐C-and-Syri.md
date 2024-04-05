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