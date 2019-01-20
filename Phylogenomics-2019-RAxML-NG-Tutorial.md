# Basics
## Exercise 0 : Getting ready

- Check input data:
```
cd /home/phylogenomics/workshop_materials/RAxML
ls
```
you should see roughly the following:
```
5.phy   dna.map    multi199.part  multi5.fa   prim2.part  prim.part  prim.phy.raxml.log  prot140.phy  prot21.fa.ckp  prot21.fa.out   prot21.part  README.md   terrace.part
bad.fa  fusob.phy  multi199.phy   multi5.map  prim.cons   prim.phy   prot140.part        prot21.fa    prot21.fa.log  prot21.fa.tree  rbcl.phy     terrace.fa
```


- Run RAxML-NG binary without parameters
```
raxml-ng
```
this will show RAxML-NG version and short usage help:
```
RAxML-NG v. 0.8.0 BETA released on 11.01.2019 by The Exelixis Lab.
[...]
Usage: raxml-ng [OPTIONS]

Commands (mutually exclusive):
  --help                                     display help information
[...]
```

- It is always a good idea to run alignment sanity check before starting the actual analysis:

```
raxml-ng --check --msa prim.phy --model GTR+G
```
This alignment is clean, so you should see:
```
Alignment can be successfully read by RAxML-NG.
```
Run `--check` command again with `bad.fa` and examine error and warning messages.

## Exercise 1 : Lazy "all-in-one" analysis

First, let's run ML tree search and 
```
raxml-ng --all --msa prim.phy --model GTR+G --prefix A1
```
Examine result files:
```
ll *.raxml.A1
```

```
raxml-ng --rfdist --tree A1.raxml.mlTrees --prefix RF6
```

## Exercise 2 : Tree search and bootstrapping

```
raxml-ng --search1 --msa prim.phy --model GTR+G --prefix A1
```

## Exercise 3 : Tree Likelihood evaluation
The `--evaluate` command computes the likelihood of a fixed tree topology after re-optimizing all model parameters and branch lengths. We will use it to compare different evolutionary models:
```
raxml-ng --evaluate --msa prim.phy --tree A1.raxml.bestTree --model GTR+G --prefix E_GTRG
```
Repeat the above command for `GTR+R4`, `GTR`, `JC` and `JC+G` models. a
Check the log-likeihood scores:
```
grep "Final logLikelihood" E*.raxml.log
```
Which model yields the highest log-likelihood? Does it mean that this model should be preferred?

Parameter-rich models are more prone to overfitting the data. Thus, special criteria have been developed to compare models with different number of free parameters. In phylogenetics, [AIC/AICc](https://en.wikipedia.org/wiki/Akaike_information_criterion) and [BIC](https://en.wikipedia.org/wiki/Bayesian_information_criterion) are most commonly used.

Let's check AIC/BIC scores for our runs (lower values are better):
```
grep "AIC score" E*.raxml.log
```
Which model should be preferred according to information theoretical criteria ?

## Exercise 4 : Protein data and ModelTest-NG

## Exercise 5 : Partitioned models

## Exercise 6 : RAxML-NG Web Server

Vital-IT/SIB kindly developed and maintain the RAxML-NG web server available here:

https://raxml-ng.vital-it.ch/

No registration or payment required. However, allocated computational resources are limited, so it is not a good option for large datasets. 
   
If you have time, please feel free to play around with the web server (e.g., re-run Exercises 1 - 5).

# Parallelization and Analyzing Large Datasets

## Exercise 1 : Alignment compression

Before analyzing a large dataset, it is highly recommended to convert alignment into RAxML binary format (RBA) using the `--parse` command: 
```
raxml-ng --parse --msa fusob.phy --model GTR+G --prefix fusob
```
Doing this pre-processing step has two advantages:
- binary alignments are faster to load than PHYLIP/FASTA
- you will get estimated memory requirements and the recommended number of threads for
this dataset

## Exercise 2: Fine-grained parallelization
Use `--threads` option to re-run the same analysis with varying number of threads:
```
raxml-ng -search -msa fusob.raxml.rba -tree rand{20} -seed 1 -threads 1 -prefix T1
raxml-ng -search -msa fusob.raxml.rba -tree rand{20} -seed 1 -threads 2 -prefix T2
raxml-ng -search -msa fusob.raxml.rba -tree rand{20} -seed 1 -threads 4 -prefix T4
raxml-ng -search -msa fusob.raxml.rba -tree rand{20} -seed 1 -threads 8 -prefix T8
```
Compare the runtimes:
```
grep "Elapsed time:" T*.raxml.log
```
Which number of threads yields the lowest runtime? Which number of threads is "optimal"?

## Exercise 3 : Coarse-grained parallelization
Alternatively, we can parallelize across starting trees by running multiple RAxML-NG instances simultaneously:
```
for i in {1..4}; do (raxml-ng -msa fusob.raxml.rba -tree rand{5} -seed $i -threads 1 -prefix CT$i >CTlog$i &); done
```
This will start 4 RAxML-NG instances, each doing 5 independent tree searches on 1 CPU core. RAxML-NG will run in background, so use `htop` to monitor progress (look at per-core CPU load!).

Once all searches have finished, check the runtimes and compare them to fine-grained parallelization with 4 threads:
```
grep "Elapsed time:" CT*.raxml.log T4.raxml.log
```
Is it worth to use coarse-grained parallelization on this dataset?

Check the likelihood scores and pick the best tree:
```
grep "Final LogLikelihood" CT*.raxml.log | sort -k 3
```
Does it differ topologically from the best-scoring tree we obtained in Exercise 2? Do the likelihood scores differ? Why?

## Exercise 4 : ParGenes



# Advanced topics

## Constrained tree search