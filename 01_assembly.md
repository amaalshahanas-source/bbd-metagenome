BBD Metagenome: Assembly
================
Amal shahanas
2026-12-10

<!--
Explain what this step does and why, and copy each command you ran into a
bash chunk. R chunks run from the top of the repository.
-->

Assembly of the BBD nanopore reads with Flye. Commands for this step
were run in `flye/`. \## Purpose of assembly

Genome assembly combines short or long DNA sequencing reads into longer
sequences called contigs. Flye is used to assemble Nanopore sequencing
reads from the Black Band Disease microbial community.

## Processing method

For this analysis, prepared assembly results provided for the workshop
were used instead of running the computationally intensive assembly from
the beginning.

The assembled sequences provide the starting material for genome
binning, quality assessment, taxonomic classification and functional
analysis.
