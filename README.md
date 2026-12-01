# Document Timeline Experiment

A document-centred history of Luke Nathan Hayes's work across Aura of Intelligence repositories.

The atlas follows documents, their editions, their appearances in repositories, their internal references and the occasions when earlier work contributed to something new.

## Role in Aura of Intelligence

This is the document genealogy and provenance component of **[Aura of Intelligence](https://auraofintelligence.github.io/)**, Luke Nathan Hayes's single master system for Joyful Responsible Abundance. It helps readers and research agents trace how the system developed through PDF and Office documents, revisions, source collections and internal citations. Git history, embedded creation metadata and stated document dates are separate evidence layers; a shared folder or similar title alone does not establish influence.

[Open the website](https://auraofintelligence.github.io/document-timeline-experiment/) · [Explore the master system's project map](https://auraofintelligence.github.io/project-atlas/)

## Explore

The interactive atlas is available on the [public website](https://auraofintelligence.github.io/document-timeline-experiment/) and in [index.html](index.html). It is a static, dependency-free website with four views:

- **Timeline:** change between first recorded Git history, embedded file creation and stated document dates.
- **Connections:** select a document to follow its own sources, later documents that reference it, exact copies and recorded collections.
- **Collections:** inspect source packs and repository holdings without treating co-location as proof of influence.
- **Catalogue:** search titles, original filenames, paths, repositories and formats.

Open any document's passport for its names, dates, metadata evidence, history, original source links and relationships. The main view starts with portfolio PDF and Office documents. External council plans, maps, tender materials and manuals are available through the external-reference toggle.

## Initial research snapshot

The first cloud inventory on 28 November 2026 enumerated **199 accessible source repositories** and inspected every default-branch tree. This public dataset contains **195 public repositories**. Four private repositories were inspected only for scope and are excluded from the published names, paths and contents. This destination repository is excluded from its own source corpus.

The initial inventory found **449 current PDF and Office file occurrences**, representing **197 distinct Git blobs**. Of these, 426 are in the portfolio-document view and 23 are identified external references. Identical copies can have different filenames and locations. Distinct files are not automatically distinct intellectual works.

Every one of those 449 current document paths received a Git history lookup. Supporting Markdown, text extracts, source registers, selected web pages and historical author-page captures are also catalogued. The underlying file inventory records every public file path inspected, including assets and code that are not treated as primary documents.

The first evidence pass retained **141 internal-reference records**, with 133 resolved to catalogue occurrences. It also recorded explicit copy provenance, revisions and forty prompt-labelled source inputs to The Great Unveiling. Unresolved titles and exact editions remain visible.

These are baseline counts. The live dataset and [scan report](data/scan-report.json) carry subsequent coverage.

## What the map is trying to establish

The central question is: **which of Luke's earlier documents contributed to which later documents, and what did they contribute?**

Internal references, footnotes, source notes, appendices and explicit accounts of synthesis take priority. Wider research references remain in the original documents and do not dominate this map.

The relationship vocabulary distinguishes:

| Relationship | Meaning |
| --- | --- |
| Cites | A source is explicitly named in the later work. This may include criticism or correction. |
| Builds on | The later text explains a contribution from an earlier work. |
| Combined into | A retained process record identifies inputs used together for a resulting work. |
| Editorial summary of | Web content explicitly summarises identified source documents. |
| Copied from | A source register names the source occurrence. Exact blob identity is checked separately. |
| Revised from | A version relationship is supported by history or an explicit correction record. |
| Exact file match | Matching Git blobs identify the same bytes, without assuming a direction of copying. |

Each relationship retains an evidence URL, locator, excerpt or explanation and an evidence label. A candidate is a research lead, not an established fact.

## Separate date layers

The atlas preserves:

1. **A document's stated date:** the date in its text or an identified source register.
2. **A filename or registered edition date:** useful historical evidence, labelled separately from a date read in the body.
3. **Embedded creation and modification:** PDF Info/XMP or Office core properties, including raw values and anomalies.
4. **Git author and committer timestamps:** repository history events, with their original offsets.
5. **Archive capture:** when a historical page or file was captured, separate from when it was created.
6. **Observation date:** when this inventory inspected it.

A file exported in 2024 can preserve a work labelled July 2023. A Word file written in 2026 can retain a 2013 template timestamp. Both values are preserved and their meanings are explained.

Month and year precision is retained. The atlas does not turn July 2023 into an invented 1 July date. Git dates are not presented as exact GitHub upload timestamps.

## Featured research trails

### The Great Unveiling

Nine keyword maps, four ten-document source batches and a later conversation PDF are preserved in a sequence of commits. The batch messages retain prompts describing the input process. The transcript commit describes a conversation on 7 September 2025, while the files entered the repository on 9 September. A later addition is kept separate from the earlier recorded input set.

### UNGA81

The original PDF was replaced at the same path by a New Reference Links edition. The current edition later appears byte-identically in Verse Box. The provenance register distinguishes the changed references from the unchanged body.

### C-Hour and Queens

C-Hour's Appendix B revisits earlier documents and identifies mechanisms to change. Queens' planning document describes how earlier presentations and papers contributed to its newer plan. Citations are therefore not all treated as endorsement.

### Care and learning

The teacher course names its own precursors. The children's proposal distinguishes its internal project sources from independent guidance and explains how earlier designs are adapted around childhood and transition to adult life.

## Data and reproducibility

| File | Purpose |
| --- | --- |
| [data/atlas.json](data/atlas.json) | Main catalogue, relationships, collections, date evidence and coverage |
| [data/atlas.js](data/atlas.js) | Same dataset prepared for the static browser |
| [data/file-inventory.json](data/file-inventory.json) | Public file paths and blob identities from the initial tree scan |
| [data/evidence-care.json](data/evidence-care.json) | Care, teacher, Verse Box, Genesis and UNGA81 internal-reference evidence |
| [data/evidence-systems.json](data/evidence-systems.json) | C-Hour, Queens, Anglican, Missing Middle and Escape Room evidence |
| [data/evidence-dates.json](data/evidence-dates.json) | Stated dates, filename dates, archive captures and metadata qualifications |
| [data/unveiling-commit-evidence.json](data/unveiling-commit-evidence.json) | Preserved source-batch and transcript commit evidence |
| [data/scan-report.json](data/scan-report.json) | Current completeness, gaps and extraction results |
| [docs/METHODOLOGY.md](docs/METHODOLOGY.md) | Evidence model, limits and review rules |

The cloud enrichment collector, when present, expands reachable Git history and reads original binary metadata. It preserves curated relationships, reports failures and keeps machine-discovered reference candidates separate from confirmed relationships. It runs in GitHub's cloud; the first research pass and repository assembly also used cloud services.

## Coverage and limits

The initial current-tree inventory is complete for the accessible repository list, but that does not make every historical branch, deleted file, original creation date or conceptual influence recoverable. The scan report distinguishes those layers. A retained text extraction is labelled as such; it is not silently described as a fresh reading of a PDF.

An identical file is strong evidence of byte identity. A similar title, numbered download suffix or alternate format may identify a work while leaving its exact edition unresolved. Neither similarity nor shared location is sufficient to declare synthesis.

Private source details are not published here. Source files retain their own rights and licences.

## Attribution and licence

Built for Luke Nathan Hayes by Strange But True, Amity, Minjerribah.

Original code, catalogue curation and presentation are covered by the [Strange But True Public Source Licence](LICENCE.md). Third-party and source-document rights remain with their owners.
