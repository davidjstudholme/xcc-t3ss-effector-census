# User guide to the historical Xcc sequence census

This guide is intended for readers who are unfamiliar with GitHub and comparative genomics. No Git installation or programming experience is required to read the documentation. The archive records historical sequence comparisons, not a validated effector catalogue.

## Getting started

The [repository README](README.md) is the starting point. GitHub renders Markdown documents directly in a web browser. Click a document name to read it; use the repository's Code tab to return to the file listing. The [archive audit](ARCHIVE_AUDIT.md) explains what is preserved and what remains uncertain.

## Understanding strains and assemblies

Xcc denotes *Xanthomonas campestris* pv. *campestris*. A strain identifier denotes a biological isolate, whereas a genome accession identifies a particular database record. A race designation describes a host-response classification; it is not a genome accession or a guarantee of genetic equivalence. Different assemblies of the same isolate may differ in completeness or annotation. Do not assume that similar identifiers denote the same isolate.

## Understanding the historical census

A presence/absence summary is a simplification of sequence comparison results. A positive entry is evidence of similarity under the historical analysis criteria, not proof of a functional gene. A negative entry is not proof of biological absence. Empty output files may represent incomplete processing rather than a valid negative result. See the [audit](ARCHIVE_AUDIT.md) for the distinction between file inventory and biological results.

## What TBLASTN reports

TBLASTN compares a protein query with translated nucleotide sequence. The conventional 12-column BLAST tabular format has the following fields (custom output formats can differ):

| Column | Field | Meaning |
| --- | --- | --- |
| 1 | Query identifier | Identifier of the reference query |
| 2 | Subject identifier | Identifier of the nucleotide record |
| 3 | Percentage identity | Identical residues as a percentage of the alignment |
| 4 | Alignment length | Number of aligned positions |
| 5 | Mismatches | Non-identical aligned positions, excluding gaps |
| 6 | Gap openings | Number of gap-opening events |
| 7 | Query start | First aligned query position |
| 8 | Query end | Last aligned query position |
| 9 | Subject start | First aligned subject position |
| 10 | Subject end | Last aligned subject position |
| 11 | E-value | Expected number of chance matches of comparable or greater score under the search model |
| 12 | Bit score | Normalised alignment score |

These fields describe alignments, not independently validated gene models. Percentage identity is not percentage query coverage. A short alignment can have high identity without supporting a full-length homologue. A single locus can produce multiple alignments, and related queries can match overlapping regions. Rows should not be equated with independent genes.

## Sequence terminology

A reference query is the protein used for a comparison. An aligned region is the portion of the subject represented by a similarity match. An annotated coding sequence (CDS) is a predicted or curated gene model, which may be complete, partial or disrupted. These are distinct concepts; an alignment is not necessarily a complete protein sequence. FASTA is a text format for representing nucleotide or amino-acid sequences, and does not itself encode evidence of function.

## Interpretation and limitations

Sequence similarity alone cannot demonstrate expression, secretion, biochemical activity, host specificity or phenotype. Annotation discrepancies and assembly errors can complicate comparisons. Multiple matches can reflect shared domains, related protein families or fragmented records rather than independent genes. Structural predictions are model-based and their confidence does not establish biological activity; apparent differences can reflect incomplete input records or modelling uncertainty.

Draft assemblies can omit or misrepresent repetitive sequences, particularly TALE-associated regions. Read [assembly limitations](ASSEMBLY_LIMITATIONS.md) and [literature context](LITERATURE_CONTEXT.md) for the scientific background. The [research handover](RESEARCH_HANDOVER.md) describes the scope of the archived investigation.

## Recording provenance and citing the archive

For reproducibility, record the repository URL, Git commit or release identifier, date accessed, database accession including version, and the distinction between archived observations and subsequent interpretations. Cite the original genome publication and analytical methods where appropriate. Do not describe the archive as an experimentally validated inventory.

## Glossary

- **Assembly:** reconstructed genome sequence, potentially comprising multiple contigs.
- **Contig:** contiguous assembled nucleotide sequence.
- **CDS:** annotated coding sequence.
- **FASTA:** plain-text sequence representation.
- **Homology:** shared evolutionary ancestry; not a synonym for percentage identity.
- **Query coverage:** proportion of the query represented in an alignment or set of alignments.
- **Pseudogene:** gene-derived sequence inferred to have lost its original coding functionality; a partial alignment alone is insufficient evidence.
- **TBLASTN:** protein-to-translated-nucleotide sequence similarity search.
