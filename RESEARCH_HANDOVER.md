# Research handover

Checkpoint: 12 December 2026.

Read the [overview](README.md), [archive audit](ARCHIVE_AUDIT.md) and [research roadmap](RESEARCH_ROADMAP.md) first.

The historical archive contains 281 unique assembly accession identifiers and 281 comparison result files, including seven empty files. A dated reference snapshot, parser, matrix, heatmap and iTOL metadata are retained. The original files have not been changed. Individual comparison results, software versions, accession-to-file equivalence and local untracked records are not independently verified.

The next documentation priority is provenance review and careful interpretation of existing evidence, without treating computational similarity as experimental confirmation. Preserve uncertainties and historical records. No new analysis was performed for this handover.

The [assembly limitations note](ASSEMBLY_LIMITATIONS.md) documents the TALE caveat with literature references. Assembly-level metadata remain unreconciled; no biological result matrix has been changed. See [published context](LITERATURE_CONTEXT.md).

## Resuming on the local Linux server

Begin with the existing clone: confirm its location, branch, working-tree status and remote revision before making changes. Synchronise only when local changes are understood. The repository is the durable record; local files may include additional results not tracked in Git. Establish their existence rather than assume they need to be regenerated.

The next session should first review general genome metadata and accession provenance, assembly-level categories, historical software provenance, and the distinction between missing and empty records. Retain original outputs unchanged. Record software versions, dataset dates and evidence limitations in the relevant README files. Keep private data and large intermediate files out of public commits.

The repeat-associated assembly limitations described in ASSEMBLY_LIMITATIONS.md remain important for interpreting historical annotations. A sequence match is not equivalent to an experimentally validated effector. No new effector screening, sequence extraction or catalogue generation has been implemented in this pass.

## Suggested opening request for a new conversation

Continue my Xcc type III secretion-associated comparative genomics project at https://github.com/davidjstudholme/xcc-t3ss-effector-census. Read RESEARCH_HANDOVER.md, RESEARCH_ROADMAP.md, ARCHIVE_AUDIT.md and ASSEMBLY_LIMITATIONS.md. I am working on my Linux server; help me establish the current local project state and proceed with genome metadata reconciliation, provenance and scientific interpretation, without repeating completed work.
