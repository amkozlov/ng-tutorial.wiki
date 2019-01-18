# Basics
## Exercise 0 : Getting ready

- Check input data:
```
cd /home/phylogenomics/workshop_materials/RAxML
ll
```


- Check RAxML-NG:
```
raxml-ng
```

- It is always a good idea to run alignment sanity check before starting the actual analysis:

```
raxml-ng --check --msa prim.phy --model GTR+G
```
This alignment is clean, so you should see:
```
Alignment can be successfully read by RAxML-NG.
```


## Exercise 1 : Lazy "all-in-one" analysis

```
raxml-ng --all --msa prim.phy --model GTR+G --prefix A1 --seed 2
```

## Exercise 2 : Tree search and bootstrapping

## Exercise 3 : Tree Likelihood evaluation

## Exercise 4 : Protein data and ModelTest-NG

## Exercise 5 : Partitioned models

## Exercise 6 : RAxML-NG Web Server

Please open https://raxml-ng.vital-it.ch/.

If you have time, please feel free to re-run Exercises 1 - 5 on the web server.

# Parallelization and Analyzing Large Datasets

## Exercise 1 : Alignment compression

```
raxml-ng --parse --msa fusob.phy --model GTR+G --prefix fusob
```

## Exercise 2: Fine-grained parallelization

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