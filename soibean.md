## Introduction
soibean is a tool crafted for identifying and placing ancient environmental DNA from **pre-analysed FASTQ files** onto a phylogenetic tree. Pre-analysed FASTQ files are all FASTQ reads that have been **previously classified to a lower taxonomic resolution** (e.g. family level). It leverages mitochondrial pangenome graphs across 335 arthropodic and tetrapodic taxa, drawing on the euka database enhanced with ancestral states and complemented by HKY model phylogenetic trees. Soibean maps input FASTQs to a specific subgraph, determining the likely species or species mix within. It uses an MCMC algorithm to estimate the species' positions on the tree and their proportions in the sample.

## Download instructions
We recommend following the vgan folder structure explained in our [[Installation]] guide. However, if you prefer to store the soibean parent graph and its subgraphs in different directories, use the ```soibean_dir``` option to specify the path to the graph files and the ```tree_dir``` option to specify the path to the directory storing the tree files. Please remember that the ```--dbprefix``` option for the subgraph is mandatory for soibean. 

```
wget -nc --recursive --no-parent -P $HOME/share/vgan/soibean_dir/ ftp://ftp.healthtech.dtu.dk:/public/soibean_files/
wget -O $HOME/share/vgan/damageProfiles/none.prof https://raw.githubusercontent.com/grenaud/vgan/main/share/vgan/damageProfiles/none.prof
```
The tree files need to be unzipped:
```
cd $HOME/share/vgan/soibean_dir/tree_dir/
unzip tree.zip
```
To download all additional scripts for soibean, please use the following commands:
```
wegt -O $HOME/share/vgan/soibean_dir/make_graph_files.sh https://raw.githubusercontent.com/grenaud/vgan/main/share/vgan/soibean_dir/make_graph_files.sh
chmod +x $HOME/share/vgan/soibean_dir/make_graph_files.sh
wget -O $HOME/share/vgan/plottingScripts/soibeanPlotTrace.R https://raw.githubusercontent.com/grenaud/vgan/main/share/vgan/plottingScripts/soibeanPlotTrace.R
wget -O $HOME/share/vgan/plottingScripts/soibeanPlots.R https://raw.githubusercontent.com/grenaud/vgan/main/share/vgan/plottingScripts/soibeanPlots.R
wget -O $HOME/share/vgan/plottingScripts/soibeanPlotk.R https://raw.githubusercontent.com/grenaud/vgan/main/share/vgan/plottingScripts/soibeanPlotk.R
wget -O $HOME/share/vgan/plottingScripts/soibean.yml https://raw.githubusercontent.com/grenaud/vgan/main/share/vgan/plottingScripts/soibean.yml
```

## Quick start
For fastq mapped to the taxon of bears (Ursidae):
```
wget https://github.com/grenaud/vgan/raw/main/test/input_files/soibean/k1.fq.gz
cd $HOME/vgan/share/vgan/soibean_dir/tree_dir
unzip trees.zip
./make_graph_files.sh Ursidae
vgan soibean -fq1 k1.fq.gz --dbprefix Ursidae -t 20
```

## Usage
Extract a subgraph of interest:
```
./make_graph_files.sh [taxon name] [optional: path to vg binary]
```
For example, to extract the graph for the taxon of bears (Ursidae):
```
./make_graph_files.sh Ursidae
```
You will get all the necessary graph files for mapping with soibean as output. You only have to create these files once per taxon.

For merged or single-end FASTQ (gzipped okay):
```
./vgan soibean -fq1 [FASTQ file] --dbprefix [taxon name]
```
Please note that if you would like to input multiple FASTQ files, we encourage the use of file descriptors:
```
./vgan soibean -fq1 <(cat [FASTQ file1] [FASTQ file2] [FASTQ file3] ...) --dbprefix [taxon name]
```
For paired-end FASTQ (gzipped okay):
```
./vgan soibean -fq1 [FASTQ file] -fq2 [FASTQ file] --dbprefix [taxon name]
```
For incorporation of ancient damage profiles during the maximum likelihood estimation: 
```
./vgan soibean -fq1 [FASTQ file] --dbprefix [taxon name] --deam5p [5end.prof] --deam3p [3end.prof]
```
An example of a damage file can be found: ```~/vgan/share/vgan/damageProfiles/dhigh5p.prof``` and ```~/vgan/share/vgan/damageProfiles/dhigh3p.prof```. 
euka provides damage profiles for each detected taxon ending in ```.prof```. The taxon-specific damage profiles can be adjusted to be used as soibean input:
```
line=$(grep -n "^A>C" [euka taxon output].prof | head -2 | tail -1 | cut -d: -f1) && awk -v line=$line -v OFS='\t' 'BEGIN{FS=OFS} NR < line {NF--; print}' [euka taxon output].prof > [taxon 5end].prof && (head -1 [euka taxon output].prof && awk -v line=$line -v OFS='\t' 'BEGIN{FS=OFS} NR >= line {if(NR > line) {NF--; print}}' [euka taxon output].prof | tac) > [taxon 3end].prof
```

For user-defined options in the MCMC, e.g., the number of iterations, the number of burn-in iterations, or the maximum number of sources (k):
```
./vgan soibean -fq1 [FASTQ file] --dbprefix [taxon name] --iter [INT] --burnin [INT] -k [INT]
```
or

```
./vgan soibean -fq1 [FASTQ file] --dbprefix [taxon name] --iter [INT] --burnin [INT] --randStart true
```

## soibean Options: 
A list of all of soibeans options:

<pre>
Options:
  --soibean_dir <directory>   Specify the directory containing the soibean files
  --tree_dir <directory>      Specify the directory containing the HKY trees
  --dbprefix <prefix>         Specify the prefix for the database files
  -o [STR]                    Output file prefix (default: beanOut) 
  -fq1 <filename>             Specify the input FASTQ file (single-end or first pair)
  -fq2 <filename>             Specify the input FASTQ file (second pair)
  -g <filename>               Specify the input GAM file (SAFARI output)
  -t <threads>                Specify the number of threads to use (default: 1)
  -z <directory>              Specify the temporary directory for intermediate files (default: /tmp/)
  -i                          Enable interleaved input mode
 -M <filename>                Specify an alternative minimizer index (default: <prefix>.rec.min) 
 -P [int]                     Penalty for unsupported paths (default: 7) 
Damage options:
  --deam5p [.prof]            5p deamination frequency for eukaryotic species (default: no damage)
  --deam3p [.prof]            3p deamination frequency for eukaryotic species (default: no damage)
Markov chain Monte Carlo options:
  --no-mcmc                   The MCMC does not run (default: false)
  --chains [INT]              Define the number of chains for the MCMC (default: 4)
  --iter [INT]                Define the number of iterations for the MCMC (default: 500.000)
  --burnin [INT]              Define the burn-in period for the MCMC (default: 75.000)
  --randStart [bool]          Set to get random starting nodes in the tree instead of the signature nodes (default: false)
  -k [INT]                    User defined value of k (k = number of expected sources) (default: not defined)
Additional output options:
 --alignment-detail [bool]    Additional TSV file with all match alignment information to identify SNPs (default: false)
 --pathThres [INT]            Reports all matches in additional TSV file for nodes with a number of paths less or equal to the threshold set (default: all paths)

</pre>

## soibean output files:
soibean's default output consists of a results file and a trace file per k per chain, as well as three diagnostics files per k. All files are tab-separated.

soibean's output can be visualised with multiple R scripts. To ensure they run probably please create an activate soibean's conda environment.
```
conda env create -f ~/vgan/share/vgan/plottingScripts/soibean.yml
conda actiavte soibean
```
The first visualisation step is plot the curve for k:
```
Rscript soibeanPlotk.R [output prefix]
```
The resulting plot shows the highest log-likelihood per k and can give an estimation of the most likely number of sources.

Further evidence for the most likely k can be extracted from the diagnostic files. The main diagnostics file for each k has the following columns:
``` 
Source | Highest log-likelihood | for chain | Rhat for the proportion estimate | Rhat for the branch position estimate
```
For each of the two parameters the MCMC is estimating soibean outputs a seperate diagnostics file. The diagnostics for the proportion estimate:
```
Source | Chain | Mean Proportion Estimate | 5% CI  | Median Proportion Estimate | 95% CI | Effective Sample Size | Autocorrelation Variance
```
and the diagnostics for the branch position estimate:
```
Source | Chain | Mean Branch Position | 5% CI | Median Branch Position | 95% CI | Effective Sample Size | Autocorrelation Variance | Effective Sample Size for the source estimation
```
It is recommended that each of the parameters have an Effective Sample Size of > 200. 

After deciding on the most likely k and the best chain the trace file can be plotted using:
```
Rscript soibeanPlotTrace.R [Tracefile.mcmc] 
```
The results can be plotted with the following command:
```
Rscript soibeanPlots.R [tree file] [Resultsfile.mcmc]
```
The tree file can be found in ```$HOME/share/vgan/soibean_dir/tree_dir```.

## soibean notes:
- Please remember, if the graph file and its indexes are used by multiple users, the graph.dist file needs to be writeable for all. You can use the following command:
```
chmod +w [graph.dist]
```

