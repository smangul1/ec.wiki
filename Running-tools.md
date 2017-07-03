
T1 | S1 | T2 | S2 | T3 | S3 | 
---| ---| ---| ---| ---| ---| 
genome in the bottle | simulated WGS | real TCR | simulated TCR and BCR | real virus | simulated virus | 
to download | ready | ready | ready | ready | to simulate |

# T1 - new - is available 24 PE samples

```
/u/home/s/serghei/project/1000G/subset_24/WGS_fastq
```

## S1 - new

```
All the data are simulated (NOTE: paired-end) and stored here.
t1, t2 - the filenames are self-explanatory

/u/scratch2/n/ngcrawfo/ERROR_CORRECTION/wgs_simulation/datasets2
```

### S1

```
All the data are simulated (NOTE: paired-end) and stored here: /u/scratch2/n/ngcrawfo/ERROR_CORRECTION/wgs_simulation/datasets There are three folders: t1, t2, t3 the filenames are self-explanatory
```

## T2 
```
/u/home/n/ngcrawfo/project-zarlab/igor/VIRAL_CORRECTION/tools/data/datasets_no_barcodes_no_index Files:
SRR1543964.fastq
SRR1543965.fastq
SRR1543966.fastq
SRR1543967.fastq
SRR1543968.fastq
SRR1543969.fastq
SRR1543970.fastq
SRR1543971.fastq
SRR1543972.fastq
SRR1543973.fastq
```
## S2
```
a) /u/home/n/ngcrawfo/project-zarlab/igor/imrep_revision/data/simulation/IGH
b) /u/home/n/ngcrawfo/project-zarlab/igor/imrep_revision/data/simulation/TRA
```
# T3 
```
1 sample, 29M reads
/u/home/s/serghei/project/EC_survey/T3/
This is paired-end data (composed of 2 files). In case tools don't accept paired-end -> merge the reads into one file
```

# Current results
| Dataset | Bless (Harry) | Fiona (Russel) | pollux ((Russel) ) | BFC | Lighter | Musket | Racer | Reptile | Quake | SOAPdenovo2 Corrector | ECHO | Coral | RECKONER | SGA | 
| --- |  --- |   --- |   --- |   --- |   --- |   --- |   --- |   --- |   --- |   --- |   --- |    --- |  --- |  -- | 
| T1 | Bless | Fiona: /u/home/p/parthing/project-zarlab/fiona/t1/results | pollux: /u/home/p/parthing/project-zarlab/pollux/t1/results | To do: Doug | Lighter | Musket | Racer | Reptile | Quake | To do: Doug | ECHO | To do: Doug | TODO: Brian | TODO: Brian |
| T1-NEW! |  --- |   Russell: in Progress | /u/scratch2/r/rlittman/T1_tests/merged_files/pollux_T1 |  To do: Doug |   Russell: in Progress |   --- |  Russell: in Progress |   --- |   --- | To do: Doug |  Russell: in Progress | To do: Doug |  --- |  -- | 
| S1-NEW! |  --- |  Fiona: Parth queued|   Russell: in Progress | To do: Doug |  Lighter: Parth queued |   Musket: Parth queued |   t1:/u/scratch2/r/rlittman/S1_tests_new/t1/merged_files/racer_S1_t1 t2:/u/scratch2/r/rlittman/S1_tests_new/t2/merged_files/racer_S1_t2 |   --- |   --- | To do: Doug |   Russell: in Progress | To do: Doug |  --- |  Brian: /u/scratch2/b/blhill/ec_results/sga/s1/t1 /u/scratch2/b/blhill/ec_results/sga/s1/t2  | 
| S1 | Bless | t1:/u/scratch2/r/rlittman/S1_tests/t1/merged_files_t1/pollux_S1_t1 t2:/u/scratch2/r/rlittman/S1_tests/t2/merged_files_t2/pollux_S1_t2/corrected t3:/u/scratch2/r/rlittman/S1_tests/t3/merged_files_t3/pollux_S1_t3 | t1:inProgress t2:/u/scratch2/r/rlittman/S1_tests/t2/merged_files_t2/fiona_S1_t2 t3:inProgress | Doug:<br>/u/scratch2/d/douglasy/S1/t1/bfc <br> /u/scratch2/d/douglasy/S1/t2/bfc <br> /u/scratch2/d/douglasy/S1/t3/bfc | Arvin: /u/scratch2/a/arvin/S1/lighter | Arvin: /u/scratch2/a/arvin/S1/musket | Kevin: /u/scratch2/k/kahsieh/rr/s1_t1/racer_output, /u/scratch2/k/kahsieh/rr/s1_t2/racer_output, /u/scratch2/k/kahsieh/rr/s1_t3/racer_output | Kevin: /u/scratch2/k/kahsieh/rr/s1_t1/reptile_output, /u/scratch2/k/kahsieh/rr/s1_t2/reptile_output, /u/scratch2/k/kahsieh/rr/s1_t3/reptile_output | In progress: Linus | Doug:<br>/u/scratch2/d/douglasy/S1/t1/soapec <br> /u/scratch2/d/douglasy/S1/t2/soapec <br> /u/scratch2/d/douglasy/S1/t3/soapec | ECHO | Doug:<br>/u/scratch2/d/douglasy/S1/t1/coral (unable to finish) <br> /u/scratch2/d/douglasy/S1/t2/coral (unable to finish) <br> /u/scratch2/d/douglasy/S1/t3/coral (unable to finish) | Brian: /u/scratch2/b/blhill/ec_results/reckoner/s1/t1 /u/scratch2/b/blhill/ec_results/reckoner/s1/t2 /u/scratch2/b/blhill/ec_results/reckoner/s1/t3 | Brian: /u/scratch2/b/blhill/ec_results/sga/s1/t1 /u/scratch2/b/blhill/ec_results/sga/s1/t2 /u/scratch2/b/blhill/ec_results/sga/s1/t3 |
| T2 | Parth/Ben TODO: Bless | Fiona Done: /u/home/p/parthing/project-zarlab/t2/fiona_output |Pluux DONE: /u/home/p/parthing/project-zarlab/t2/pollux_output| Doug: /u/scratch2/d/douglasy/T2/bfc | Arvin: /u/scratch2/a/arvin/T2/lighter | Arvin: /u/scratch2/a/arvin/T2/musket | Kevin: /u/scratch2/k/kahsieh/rr/t2/racer_output | Kevin: /u/scratch2/k/kahsieh/rr/t2/reptile_output | To do: Linus/Ben | Doug: /u/scratch2/d/douglasy/T2/soapec | ECHO : TODO Ben | Doug: /u/scratch2/d/douglasy/T2/coral | Brian: /u/scratch2/b/blhill/ec_results/reckoner/t2 | Brian: /u/scratch2/b/blhill/ec_results/sga/t2 |
| S2 | harry/igor | igor |  | Doug: /u/scratch2/d/douglasy/IGH/bfc /u/scratch2/d/douglasy/TRA/bfc| Arvin: /u/scratch2/a/arvin/S2/lighter | Arvin: /u/scratch2/a/arvin/S2/musket  | Kevin: /u/scratch2/k/kahsieh/rr/s2_igh/racer_output, /u/scratch2/k/kahsieh/rr/s2_tra/racer_output | Kevin: /u/scratch2/k/kahsieh/rr/s2_igh/reptile_output, /u/scratch2/k/kahsieh/rr/s2_tra/reptile_output | To do: Linus | Doug: /u/scratch2/d/douglasy/IGH/soapec /u/scratch2/d/douglasy/TRA/soapec | harry | Doug: /u/scratch2/d/douglasy/IGH/coral	/u/scratch2/d/douglasy/TRA/coral| Brian: /u/scratch2/b/blhill/ec_results/reckoner/s2/igh /u/scratch2/b/blhill/ec_results/reckoner/s2/tra | Brian: /u/scratch2/b/blhill/ec_results/sga/s2/igh /u/scratch2/b/blhill/ec_results/sga/s2/tra |
| T3 | bless(only fastq) | Russell: /u/home/r/rlittman/project-zarlab/T3_tests/fiona_T3 ERROR: Permission Denied| Russell: /u/home/r/rlittman/project-zarlab/T3_tests/pollux_T3 ERROR: Permission Denied| Doug: /u/scratch2/d/douglasy/T3/bfc | Russell: /u/home/r/rlittman/scratch2/T3/Lighter ERROR: Permission Denied| Arvin: /u/scratch2/a/arvin/T3/musket ERROR: Directory Empty| Russell: /u/scratch2/r/rlittman/T3_tests/racer_T3 ERROR: Directory does not exist| Reptile (only fastq) | To do: Linus (only supports fastq) | Doug: /u/scratch2/d/douglasy/T3/soapec  | echo(only fastq) | Doug: /u/scratch2/d/douglasy/T3/coral | Reckoner(only fastq) | Brian: /u/scratch2/b/blhill/ec_results/sga/t3 |


# Data location on Hoffman

## Data uploaded to ? Google Drive

We need to uplaod results of each tool to Google Drive (?)

# Samples to fail
### S2

```
/u/home/n/ngcrawfo/project-zarlab/igor/imrep_revision/data/simulation/IGH/sim_rl_50_cov_16.fastq
/u/home/n/ngcrawfo/project-zarlab/igor/imrep_revision/data/simulation/IGH/sim_rl_50_cov_32.fastq
/u/home/n/ngcrawfo/project-zarlab/igor/imrep_revision/data/simulation/TRA/sim_rl_75_cov_64.fastq
```
### S1
Failed with 80G allocated for 24 hours

```
Coral:

/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t1/rl_100_cov_32.1.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t1/rl_100_cov_32.2.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t1/rl_150_cov_16.1.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t1/rl_150_cov_16.2.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t1/rl_150_cov_32.1.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t1/rl_150_cov_32.2.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t1/rl_50_cov_32.1.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t1/rl_50_cov_32.2.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t1/rl_75_cov_32.1.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t1/rl_75_cov_32.2.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t2/rl_100_cov_16.1.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t2/rl_100_cov_16.2.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t2/rl_100_cov_32.1.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t2/rl_100_cov_32.2.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t2/rl_150_cov_16.1.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t2/rl_150_cov_16.2.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t2/rl_150_cov_32.1.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t2/rl_150_cov_32.2.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t2/rl_50_cov_16.1.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t2/rl_50_cov_16.2.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t2/rl_50_cov_32.1.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t2/rl_50_cov_32.2.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t2/rl_75_cov_16.1.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t2/rl_75_cov_16.2.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t2/rl_75_cov_32.1.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t2/rl_75_cov_32.2.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t3/rl_100_cov_16.1.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t3/rl_100_cov_16.2.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t3/rl_100_cov_32.1.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t3/rl_100_cov_32.2.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t3/rl_150_cov_16.1.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t3/rl_150_cov_16.2.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t3/rl_150_cov_32.1.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t3/rl_150_cov_32.2.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t3/rl_50_cov_16.1.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t3/rl_50_cov_16.2.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t3/rl_50_cov_32.1.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t3/rl_50_cov_32.2.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t3/rl_75_cov_16.1.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t3/rl_75_cov_16.2.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t3/rl_75_cov_32.1.fastq
/u/home/n/ngcrawfo/scratch/ERROR_CORRECTION/wgs_simulation/datasets/t3/rl_75_cov_32.2.fastq
```