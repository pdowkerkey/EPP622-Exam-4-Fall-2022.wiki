Welcome to the EPP622-Exam-4-Fall-2022 wiki!

```ssh pdowker@login.isaac.utk.edu

cd /lustre/isaac/scratch/pdowker/

mkdir trimmed

cd trimmed/

 cp /lustre/isaac/scratch/aelshaar/RNA_seq_DrB_novogene/analysis/2_trimmomatic/Trimmed_reads/* .
```

```
mkdir genome

cp -r /lustre/isaac/scratch/aelshaar/RNA_seq_DrB_novogene/analysis/2_trimmomatic/Trimmed_reads/GCF_000001635.27_GRCm39/ .
cp -r /lustre/isaac/scratch/aelshaar/RNA_seq_DrB_novogene/analysis/2_trimmomatic/Trimmed_reads/STAR_idx/ .
```
```
ln -s ../trimmed 
nano Star_Mapping.qsh
sbatch Star_Mapping.qs

```
