## Introduction
euka is a tool for characterizing ancient environmental DNA samples for arthropodic and tetrapodic mitochondrial DNA. Its foundation is a curated database of complete mitochondrial genomes sorted into taxonomic groups and built into a variation graph reference structure. euka takes FASTQ input files and maps them against our reference graph structure.  We use an ancient-aware maximum-likelihood framework to analyse our mapping results on a per-fragment basis. Additionally, we filter on mapping quality and coverage evenness across the pangenome graph of a taxa. 

## Download instructions
Please make sure that you created the vgan folder structure. This is necessary for vgan to automatically find the graph input files. If you would like to store the graph input files in a different folder structure, please use the ```--euka_dir``` option to let the program know where your graph input files are.

```
wget -nc -l1 --recursive --no-parent -P $HOME/share/vgan/euka_dir/ ftp://ftp.healthtech.dtu.dk:/public/euka_files/
wget -O $HOME/share/vgan/damageProfiles/none.prof https://raw.githubusercontent.com/grenaud/vgan/main/share/vgan/damageProfiles/none.prof
```
If euka is to be used by multiple users, please ensure that the file ```$HOME/share/vgan/euka_dir/euka_db.dist``` has writing permission with the following command:
```
sudo chmod +w  $HOME/share/vgan/euka_dir/euka_db.dist
```
Additionally, you can download eukas visualisation scripts:
```
wget -O $HOME/share/vgan/plottingScripts/make_tree_from_output.py https://raw.githubusercontent.com/grenaud/vgan/main/share/vgan/plottingScripts/make_tree_from_output.py
wget -O $HOME/share/vgan/plottingScripts/plot_taxon.R https://raw.githubusercontent.com/grenaud/vgan/main/share/vgan/plottingScripts/plot_taxon.R
wget -O $HOME/share/vgan/plottingScripts/visualize_detected_taxa.sh https://raw.githubusercontent.com/grenaud/vgan/main/share/vgan/plottingScripts/visualize_detected_taxa.sh
wget -O $HOME/share/vgan/plottingScripts/euka.yml https://raw.githubusercontent.com/grenaud/vgan/main/share/vgan/plottingScripts/euka.yml
```
You can use the ```euka.yml``` file to create a conda environment for plotting. The conda environment includes all necessary packages to create eukas output plots.

## Quick start
For a metagenomic fastq file:
```
wget https://github.com/grenaud/vgan/raw/main/test/input_files/euka/three_dhigh_100.fq.gz
vgan euka -fq1 three_dhigh_100.fq.gz -t 20
```
For a full workflow example, please see our tab: [[aeDNA example workflow]].

## Usage

For merged or single-end FASTQ (gzipped okay):
```
./vgan euka -fq1 [FASTQ file]
```
Please note that if you would like to input multiple FASTQ file, we encourage the use of file descriptors:
```
./vgan euka -fq1 <(zcat [FASTQ file1] [FASTQ file2] [FASTQ file3] ...)
```
For paired-end FASTQ (gzipped okay):
```
./vgan euka -fq1 [FASTQ file] -fq2 [FASTQ file]
```
euka can take different minimizer files for mapping, which increase/decrease sensitivity and specificity (for a detailed explanation, please see [SAFARI,Rubin, Joshua, et al.](https://doi.org/10.1101/2024.08.12.607489). 
We generally recommend the ```euka_db.rec.min``` minimizer file, which provides the best ratio of sensitivity and specificity. With very noisy datasets, we recommend the ``` euka_db.con.min ``` minimizer file, which is more specific, but less sensitive. The ```euka_db.sen.min``` file, is very sensitive, but can be very unspecific:

```
./vgan euka -fq1 [FASTQ file] -M [minimizer file]
```

For incorporation of ancient damage profiles during the maximum likelihood estimation: 
```
./vgan euka -fq1 [FASTQ file] --deam5p [5end.prof] --deam3p [3end.prof]
```

For user-specific MCMC runs:
```
./vgan euka -fq1 [FASTQ file] -iter [INT] -burnin [INT]
```

For additional output options:
```
./vgan euka -fq1 [FASTQ file] --outFrag --outGroup [Taxa name]
```
Please note that the Taxa name provided to the ```--outGroup``` argument must be a taxon defined in euka's database. 

If you specify the ```--outFrag``` option you will be provided with a list of all read names that belong to the detected taxa (one taxon per row). To extract these reads for further downstream analysis you can use the following command:
```
less -S [output file prefix]_FragNames.tsv | sed '[row number]!d' | sed 's/\t/\n/g' | seqtk subseq [FASTQ input file] - > output.fq
```

To make euka less strict in detecting taxa you can use the ```--maxBins``` flag. The default is 0, meaning no bin in the coverage estimation is allowed to have no reads mapping to it, if you set the default higher, it will correspond to the number of bins that are allowed to be empty (have no reads mapping to them). 

```
./vgan euka -fq1 [FASTQ file] --maxBins 2 
```

## euka filter options:
euka has four filter options to modify the stringency of taxa detection. We always recommend having a first look at your samples with the default parameters. These parameters have been thoroughly tested to provide confident abundance estimations. However, to detect more divergent taxa (for example Formicidae), it may be necessary to adjust the filter parameters. Furthermore, we want to highlight that the reference genomes for many arthropodic species have low-complexity reference genomes and are more prone to spurious alignments. Even with our standard parameter filters, we can see more false-positive detections for these taxa, and results should always be evaluated carefully. Our ~/vgan/share/vgan/euka_dir/euka_db.bins file lists every taxa in our database with their respective bins (for our coverage estimation). The file shows the Node ID range for each bin and the calculated entropy score for this bin.


Example for incorporation of lower-entropy regions in the mitogenome: 
```
./vgan euka -fq1 [FASTQ file] --entropy 1.13 --minBins 3 
```

Example for more conservative parameter settings: 
```
./vgan euka -fq1 [FASTQ file] --minMQ 40 --minFrag 20
```


## euka Options: 
A list of all of eukas options:

<pre>
 Input options:
		--euka_dir [STR]	euka database location (default: current wroking directory)
		--dbprefix [STR]	database prefix name (defualt: euka_db)
		-fq1 [STR]		Input FASTQ file (for merged and single-end reads)
		-fq2 [STR]		Second input FASTQ file (for paired-end reads)
		-i			Paired-end reads are interleaved (default: false)
		-g [STR]		GAM input file
		-M [STR]		Alternative minimizer prefix input (defualt: euka_db)
		-o [STR]		Output file prefix (default: euka_output) 
		-t			Number of threads (-1 for all available)
		-Z			Temporary directory (default: /tmp)

Filter options:
		--minMQ [INT]		Set the mapping quality minimum for a fragment (default: 29)
		--minFrag [INT]		Minimum amount of fragments that need to map to a group (default: 10)
		--entropy [double]	Minimum entropy score for a bin to be considered (default: 1.17)
		--minBins [INT]		Minimum number of bins with an entropy higher than the thresold (default: 6)
		--maxBins [INT]		Maximum number of bins without coverage (default: 0)

Damage options:
		--deam5p		[.prof]	5p deamination frequency for eukaryotic species (default: no damage)
		--deam3p		[.prof]	3p deamination frequency for eukaryotic species (default: no damage)
		-l [INT]		Set length for substitution matrix (default: 5)
		--out_dir [STR]		Path for output prof-file (default: current wroking directory)

Markov chain Monte Carlo options:
		--no-mcmc		The MCMC does not run (default: false)
		--iter [INT]		Define the number of iterartions for the MCMC (default: 10000)
		--burnin [INT]		Define the burnin period for the MCMC (default: 100)

Additional output option:
		--outFrag		Outputs a file with all read names per taxonomic group (default: false)
		--outGroup [string]	Outputs all information about a taxonmic group of interest (default: empty)

</pre>  


## euka output files:
euka's default output consists of four TSV files:

The abundance and the detected TSV file consists of the following columns:
``` 
| Taxa | detected | Number of reads | proportion estimate | 85% CI lower bound | 85% CI upper bound | 95% CI lower bound | 95% CI upper bound |
```
The abundance file will list all availabe taxa, while the detected file will only list taxa that have passed all of euka's detection filters.

There are multiple ways to visualise eukas output. To make sure the provided scripts work, we recommend installing the provided conda environment:
```
conda env create -f ~/vgan/share/vgan/plottingScripts/euka.yml
```
Or make sure the following packages are installed for python ete3, csv and argparse; for R, you will need the libraries ggplot2 and ggpubr. 

You have the option to visualize these two files with a taxonomic tree using the provided Python script (make sure Python is in your path):
``` 
python ~/vgan/share/vgan/plottingScripts/make_tree_from_ouput.py [output file prefix]_abundance.tsv
python ~/vgan/share/vgan/plottingScripts/make_tree_from_ouput.py [output file prefix]_detected.tsv 
```

The coverage file consists of all detected taxa and their corresponding number of bins. It shows the number of reads sorted into each bin. The coverage TSV file is used by our plotting script to show for a barplot.

The inSize file provides a list of all fragment sizes for each taxa. It is used by our plotting script to create a histogram of the fragment length distribution.

For each detected taxa, we estimate a damage profile in a .prof file. These files are used as input for the damage estimation plots in our plotting script. 
Additionally, we provide an average damage profile for the 5’ end and the 3’ end that can be directly inputted into our damage model options ``` --deam5p ``` and ``` --deam3p ```.

To visualize detected taxa, you can use the following provided script:
``` 
~/vgan/share/vgan/plottingScripts/visualize_detected_taxa.sh [output file prefix] 
```
To visualize only a specific detected taxon, please use: 
```
Rscript plot_taxon.R [output file prefix] [taxon name]
```

## euka notes:
- We recommend running euka first with standard parameters and no incorporated damage profiles.
- Further, we encourage the use of all available input files for one ecological site. Especially with ancient environmental DNA samples where read counts/abundances are extremely low, euka will have difficulties “detecting” a taxon if, for example, only one sequencing lane is provided.
- Please remember, if the graph file and its indexes are used by multiple users, the euka graph.dist file needs to be writeable for all. You can use the following command:
```
chmod +w euka_db.dist
```
