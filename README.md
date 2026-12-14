# Historical type III secretion-associated sequence census in *Xanthomonas campestris* pv. *campestris*

This repository preserves a historical comparative genomic investigation of type III secretion-associated sequence annotations in *Xanthomonas campestris* pv. *campestris* (Xcc). The original study used TBLASTN, a general sequence similarity method. The archived outputs do not establish effector activity, secretion, expression or host phenotype.

## New to this repository?

Start with the [beginner-friendly user guide](USER_GUIDE.md) for help understanding strain identifiers, historical comparison results, sequence terminology and scientific limitations. No programming experience is required to read the guide.

## Project at a glance

| Historical resource | Count |
| --- | ---: |
| Assembly accession entries | 281 |
| Unique assembly accession identifiers | 281 |
| Tracked TBLASTN result files | 281 |
| Non-empty result files | 274 |
| Empty result files | 7 |

![Historical archive file inventory](docs/figures/archive-inventory.svg)

Counts are from the complete recursive Git tree and historical accession list at the audit checkpoint. They are file counts, not counts of biological predictions or verified completed analyses. Empty files cannot be interpreted as biological absence.

## Research organisation

| Directory | Retained records |
| --- | --- |
| [Reference provenance](01_xanthomonas_dokuwiki/) | Historical reference snapshot dated 3 October 2023 |
| [Genome inventory](02_genomes/) | Accessions and naming records |
| [Historical TBLASTN records](03_tblastn/) | Comparison outputs, parser and derived visualisation records |
| [iTOL records](04_itol/) | Metadata and tree identifiers |

## Scientific methods and interpretation

TBLASTN is a member of the BLAST sequence similarity search family ([Altschul et al., 1997](https://doi.org/10.1093/nar/25.17.3389)). The historical rationale is comparative sequence annotation. iTOL is a phylogenetic tree display and annotation tool ([Letunic and Bork, 2024](https://pubmed.ncbi.nlm.nih.gov/38613393/)); this citation identifies the software family, not the historical version.

Read the [archive audit](ARCHIVE_AUDIT.md), [research roadmap](RESEARCH_ROADMAP.md) and [research handover](RESEARCH_HANDOVER.md). These distinguish retained records from validated biological conclusions.

## Assembly limitations and published context

Draft assemblies can omit or misrepresent repetitive sequences, especially TALE-associated regions. Non-detection is not biological absence. See [assembly limitations and citations](ASSEMBLY_LIMITATIONS.md) and [published scientific context](LITERATURE_CONTEXT.md).

## Related research

- [Published Serbian Xcc genome resource](https://github.com/davidjstudholme/xanthomonas-campestris-serbia)
- [Greer et al. Xcc phylogeny](https://github.com/davidjstudholme/greer-et-al-xcc-phylogeny)

These provide broader research context; cohorts and assembly versions should not be assumed to match.

---

[David J. Studholme](https://github.com/davidjstudholme) · [Research catalogue](https://github.com/davidjstudholme/davidjstudholme/blob/main/RESEARCH_CATALOGUE.md)
