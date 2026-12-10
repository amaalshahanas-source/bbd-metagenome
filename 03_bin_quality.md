BBD Metagenome: Bin Quality
================
Amal Shahanas
2026-12-10

<!--
Explain what this step does and why, and copy each command you ran into a
bash chunk. R chunks run from the top of the repository.
-->

Completeness and contamination of each bin, estimated with CheckM, and
selection of the most complete bins for further analysis. Commands for
this step were run in `checkm/`. \## Purpose of genome quality
assessment

CheckM estimates the completeness and contamination of microbial genome
bins. This helps identify suitable genomes for further taxonomic and
functional analysis.

## Processing method

The prepared CheckM results provided in the workshop were used for this
analysis. Genome bins were selected using a completeness threshold
greater than 15%.

## Results

A total of 12 genome bins were selected for further analysis. These bins
were used for taxonomic classification with GTDB-Tk, gene annotation
with Prokka and metabolic pathway prediction with MinPath.
