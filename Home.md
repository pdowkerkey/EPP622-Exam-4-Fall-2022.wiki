Welcome to the EPP622-Exam-4-Fall-2022 wiki!

# Initial Setup and Data Retrieval 
`ssh pdowker@login.isaac.utk.edu`

`cd /lustre/isaac/scratch/pdowker/`

#I set up/login into Isaac and cd into my file

`cp /lustre/isaac/scratch/aelshaar/RNA_seq_DrB_novogene/analysis/2_trimmomatic/Trimmed_reads/* .`

`cp -r /lustre/isaac/scratch/aelshaar/RNA_seq_DrB_novogene/analysis/2_trimmomatic/Trimmed_reads/GCF_000001635.27_GRCm39/ .`

`cp -r /lustre/isaac/scratch/aelshaar/RNA_seq_DrB_novogene/analysis/2_trimmomatic/Trimmed_reads/STAR_idx/ .`

#Here my colleague needed to grant me access and transfer the trimmed reads and index so I could run analysis on my computer 


# Mapping Using Star
`ln -s ../trimmed `

#I symbolically linked the trimmed reads

`nano Star_Mapping.qsh`

#I wrote a script to run in sbatch

`sbatch Star_Mapping.qsh`

#Using the script below:

```
#!/bin/bash
#SBATCH -J star-mapTA
#SBATCH --nodes=1
#SBATCH --ntasks=8
#SBATCH -A ISAAC-UTK0208
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 01:00:00
#SBATCH --mem-per-cpu=8G
#SBATCH --array=1-20
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=pdowker@utk.edu

module load star

readonefile=$(sed -n -e "${SLURM_ARRAY_TASK_ID} p" filenames.txt)
echo "readonefile is $readonefile"

readtwofile=$(echo $readonefile | sed 's/_1.trimmed.paired.fq/_2.trimmed.paired.fq/')
echo "readtwofile is $readtwofile"

outprefix=$(echo $readonefile | sed 's/_1.fq//')
echo "outprefix is $outprefix"

time \
STAR \
--genomeDir /lustre/isaac/scratch/pdowker/genome/STAR_idx \
--runThreadN 8 \
--readFilesIn $readonefile $readtwofile \
--outFileNamePrefix $outprefix \
--outSAMtype BAM SortedByCoordinate \
--quantMode TranscriptomeSAM GeneCounts

```

# Indexing Transcripts for Salmon

#Here I needed to index the corresponding genome, so I downloaded to my personal computer and then scp the data into Issac and indexed using the following:

`scp rna.fna pdowker@dtn1.isaac.utk.edu:/lustre/isaac/scratch/pdowker/genome`

```
cat rna.fna GCF_000001635.27_GRCm39/GCF_000001635.27_GRCm39_genomic.fna > transcript.decoy.fna

grep "^>" GCF_000001635.27_GRCm39/GCF_000001635.27_GRCm39_genomic.fna | cut -d " " -f 1 > decoys.txt

sed -i.bak -e 's/>//g' decoys.txt

```

#I wrote my index script: 

`sbatch salmon_indexing_script.qsh `

```
#!/bin/bash
#SBATCH -J index
#SBATCH --nodes=1
#SBATCH --ntasks=2
#SBATCH -A ISAAC-UTK0208
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 01:00:00
#SBATCH --mem-per-cpu=16G

time /lustre/isaac/proj/UTK0208/rnaseq/software/salmon-1.9.0_linux_x86_64/bin/salmon \
        index \
        -t  transcript.decoy.fna \
        -i salmon_transcripts_index \
        --decoys decoys.txt \
        -k 31
```

# Mapping Using Salmon

#Next, I mapped using salmon so I cp my files to my Salmon file for better organization/access

`cd 1_salmon/`

`cp ../2_star/filenames.txt .`

`cp ../trimmed/*.fq .`

#I wrote the following script to submitt:

`sbatch Salmon_mapping.qsh `

```
#!/bin/bash
#SBATCH -J salmonTA
#SBATCH --nodes=1
#SBATCH --ntasks=6
#SBATCH -A ISAAC-UTK0208
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 01:20:00
#SBATCH --mem-per-cpu=16G
#SBATCH --array=1-20

readonefile=$(sed -n -e "${SLURM_ARRAY_TASK_ID} p" filenames.txt)
echo "readonefile is $readonefile"
readtwofile=$(echo $readonefile | sed 's/_1.trimmed.paired.fq/_2.trimmed.paired.fq/')
echo "readtwofile is $readtwofile"
quantdir=$(echo $readonefile | sed 's/_1.trimmed.paired.fq/_quant/')
echo "quantdir is $quantdir"

time \
/lustre/isaac/proj/UTK0208/rnaseq/software/salmon-1.9.0_linux_x86_64/bin/salmon \
quant \
-i ../genome/salmon_transcripts_index \
-l IU \
-1 $readonefile \
-2 $readtwofile \
--validateMappings \
-o $quantdir \
--threads 6
```
# Converting GFF to GTF 

#Here I realized I needed to run STAR again for the quantification, but first needed to convert my .gff to a .gtf file using the following code:

```
/lustre/isaac/proj/UTK0208/rnaseq/software/gffread-0.12.7.Linux_x86_64/gffread -E ../genome/GCF_000001635.27_GRCm39/GCF_000001635.27_GRCm39_genomic.gff -T -o GCF_000001635.27_GRCm39_genomic.gtf

```
# STAR
#again, but with quantification this time!

`sbatch Star_Mapping.qsh`

```
#!/bin/bash
#SBATCH -J star-mapTA
#SBATCH --nodes=1
#SBATCH --ntasks=8
#SBATCH -A ISAAC-UTK0208
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 01:00:00
#SBATCH --mem-per-cpu=8G
#SBATCH --array=1-20
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=pdowker@utk.edu

module load star

readonefile=$(sed -n -e "${SLURM_ARRAY_TASK_ID} p" filenames.txt)
echo "readonefile is $readonefile"

readtwofile=$(echo $readonefile | sed 's/_1.trimmed.paired.fq/_2.trimmed.paired.fq/')
echo "readtwofile is $readtwofile"

outprefix=$(echo $readonefile | sed 's/_1.fq//')
echo "outprefix is $outprefix"

time \
STAR \
--genomeDir /lustre/isaac/scratch/pdowker/genome/STAR_idx \
--runThreadN 8 \
--readFilesIn $readonefile $readtwofile \
--outFileNamePrefix $outprefix \
--outSAMtype BAM SortedByCoordinate \
--quantMode TranscriptomeSAM GeneCounts \
--sjdbGTFfile /lustre/isaac/scratch/pdowker/2_star/GCF_000001635.27_GRCm39_genomic.gtf

```
# Genes Star v. Salmon

#Here I was using the grep commands to acquire my desired target genes:

For STAR: 

```
egrep 'Ctnnb1|Wnt4|Pkm|Fasn' <filename>.ReadsPerGene.out.tab

```
 
For Salmon: 
```
cd <file name>_quant/
egrep 'NM_007614.3|NM_001165902.1|NM_009523.2|NM_001253883.2|NM_011099.4|NM_007988.3|XM_030245556.1' quant.sf
```

