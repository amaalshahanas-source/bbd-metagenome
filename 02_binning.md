BBD Metagenome: Binning
================
Amal Shahanas
2026-12-10

<!--
Explain what this step does and why, and copy each command you ran into a
bash chunk. R chunks run from the top of the repository.
-->

Binning of the assembled contigs into genomes with MetaBAT 2. Commands
for this step were run in `metabat/`. \## Purpose of genome binning

Genome binning groups assembled DNA contigs into separate bins based on
their sequence characteristics and coverage. MetaBAT 2 was used to group
contigs into bins representing potential microbial genomes within the
Black Band Disease community.

## Processing method

Pre-computed genome binning results provided in the workshop were used
for this analysis.

These genome bins were subsequently used to assess genome completeness
and contamination using CheckM, followed by taxonomic classification and
functional analysis.
