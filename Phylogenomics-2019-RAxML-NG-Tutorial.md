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

## Exercise 1 : Tree search
Infer ML tree with default parameters:
```
raxml-ng --msa prim.phy --model GTR+G --prefix S1
```
Check Robinson-Foulds (RF) distances between trees:
```
raxml-ng --rfdist --tree S1.raxml.mlTrees --prefix RF1
```

## Exercise 2 : Bootstrapping

Infer bootstrap replicate trees:
```
raxml-ng --bootstrap --msa prim.phy --model GTR+G --prefix B1
```
Map bootstrap support values to the best ML trees:
```
raxml-ng --support --tree S1.raxml.bestTree --bs-trees B1.raxml.bootstraps --prefix B2 
```
Open `B2.raxml.support` in the tree viewer of your choice.

### Lazy "all-in-one" analysis

```
raxml-ng --all --msa prim.phy --model GTR+G --prefix A1
```
Examine result files:
```
ll A1.raxml.*
```

## Exercise 3 : Tree likelihood evaluation
The `--evaluate` command computes the likelihood of a fixed tree topology after re-optimizing all model parameters and branch lengths. We will use it to compare different evolutionary models:
```
raxml-ng --evaluate --msa prim.phy --tree A1.raxml.bestTree --model GTR+G --prefix E_GTRG
```
Repeat the above command for `GTR+R4`, `GTR`, `JC` and `JC+G` models. Don't forget to change the `--prefix`!

Check the log-likelihood scores:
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

## Exercise 4 : Partitioned models

```
cat prim2.part 
```
```
GTR+G+FO, NADH4=1-504/3,2-504/3
JC+I, tRNA=505-656
GTR+R4+FC, NADH5=657-898
HKY, NADH4p3=3-504/3
```


## Exercise 5 : Protein data and ModelTest-NG
1. Check online help 
```
modeltest-ng --help
```
2. 
```
modeltest-ng -i prot21.fa -d aa
```
3. Run tree inference with the best-scoring model.

## Exercise 6 : RAxML-NG Web Server

Vital-IT/SIB kindly developed and maintain the RAxML-NG web server available here:

https://raxml-ng.vital-it.ch/

No registration or payment required. However, allocated computational resources are limited, so it is not a good option for large datasets. 
   
If you have time, please feel free to play around with the web server (e.g., re-run Exercises 1 - 5).

# Analyzing Large Datasets / Parallelization

## Exercise 7: Alignment compression

Before analyzing a large dataset, it is highly recommended to convert alignment into RAxML binary format (RBA) using the `--parse` command: 
```
raxml-ng --parse --msa fusob.phy --model GTR+G --prefix fusob
```
Doing this pre-processing step has two advantages:
- binary alignments are faster to load than PHYLIP/FASTA
- you will get estimated memory requirements and the recommended number of threads for
this dataset

## Exercise 8: Fine-grained parallelization
Use `--threads` option to re-run the same analysis with varying number of threads:
```
raxml-ng -search -msa fusob.raxml.rba -tree rand{10} -seed 1 -threads 1 -prefix T1
raxml-ng -search -msa fusob.raxml.rba -tree rand{10} -seed 1 -threads 2 -prefix T2
raxml-ng -search -msa fusob.raxml.rba -tree rand{10} -seed 1 -threads 4 -prefix T4
```
Compare the runtimes:
```
grep "Elapsed time:" T*.raxml.log
```
Which number of threads yields the lowest runtime? Which number of threads is "optimal"?

## Exercise 9: Coarse-grained parallelization
Alternatively, we can parallelize across starting trees by running multiple RAxML-NG instances simultaneously:
```
for i in {1..2}; do (raxml-ng -msa fusob.raxml.rba -tree rand{5} -seed $i -threads 1 -prefix CT$i >CTlog$i &); done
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

## Exercise 10: ParGenes



# Advanced topics

## Exercise 11: Constrained tree search

## Exercise 12: Multistate/morphological data
