# Assembly quality and interpretation of historical annotations

Draft assemblies may omit or misrepresent repetitive genomic regions. TALEs (transcription activator-like effectors) are a particularly well-documented example in *Xanthomonas*. Non-detection in an assembly is not evidence of biological absence. Even a complete-genome designation does not guarantee accurate representation of repeats.

## Literature

- [Booher et al. (2015), Microbial Genomics](https://doi.org/10.1099/mgen.0.000032): repetitive TAL genes are difficult to represent accurately in short-read assemblies.
- [Long read and single molecule DNA sequencing simplifies genome assembly and TAL effector gene analysis of Xanthomonas translucens (2016)](https://doi.org/10.1186/s12864-015-2348-9): discusses the assembly limitations of complex repeats.
- [Assembling highly repetitive Xanthomonas TALomes using Oxford Nanopore sequencing (2023)](https://doi.org/10.1186/s12864-023-09228-1): demonstrates that repeat-related assembly errors can persist even in relatively contiguous assemblies.

## Metadata provenance

The historical 281-assembly inventory does not include reconciled assembly-level metadata. NCBI levels (Complete Genome, Chromosome, Scaffold, Contig) are useful descriptive provenance, not measures of local sequence correctness. Unknown values should remain unknown. The existing biological result matrix has not been modified or stratified by assembly quality.

See [literature context](LITERATURE_CONTEXT.md) and the [historical genome inventory](02_genomes/).
