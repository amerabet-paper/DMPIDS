# DMPIDS
Code for the paper *An Efficient Distributed Algorithm for the Minimum Positive Influence Dominating Set Problem*.

A distributed greedy approximation on Apache Spark (Pregel/BSP model), in three stages:
1. Pendant-cascade pinning
2. Parallel greedy selection by voting
3. Distributed redundancy removal

## Requirements
Apache Spark (tested with 3.5.1).

## Run
From the repository folder:

    spark-shell --master "local[*]" --driver-memory 2g \
      --driver-java-options "-Dsim.input=$PWD/Dataset/Ego-Facebook.txt" -i DMPIDS.scala

The program prints a graph summary, the progress of each stage and a result summary.

## Settings
Passed as Java properties, `-D<name>=<value>`.

| Name | Meaning |
|------|---------|
| sim.input | Graph file (default: Dataset/LinkedIn.txt) |
| sim.root | Project folder (default: current folder) |
| sim.stages | Stages to run (default: all) |
| sim.partitions | Partitioning (default: all) |
| sim.out | Name of the results folder under output/ (default: graph name) |
| sim.forceRestart | true = clear saved stages and start again (default: false) |

Results are written to `output/<graph name>/`.
