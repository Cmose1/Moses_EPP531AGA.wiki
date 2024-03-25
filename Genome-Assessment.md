``````
conda activate Busco


mkdir Busco
cd Busco

mv /pickett_sphinx/projects/EPP531_AGA/turner/M2Lab2/analysis/Sassafras_V1.0_with_Hi-C_0.5.hic.hap1.p_ctg.fasta

singularity exec -B $PWD /sphinx_local/images/ezlabgva-busco-v5.6.1_cv1.img busco --help








mkdir MT_CP_removal
cd MT_CP_removal

spack load minimap2

minimap2 -t 5 -x asm5 salbidum_chloroplast.fasta /pickett_sphinx/projects/EPP531_AGA/turner/M2Lab2/analysis/Sassafras_V1.0_with_Hi-C_0.5.hic.hap1.p_ctg.fasta > Sassafras_cp_alignment.paf



