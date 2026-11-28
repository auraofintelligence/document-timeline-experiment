# Methodology and evidence model

## Units of description

A catalogue record is a **file occurrence**: a path in a repository, with a blob identity and an inspected history. It is not automatically a unique intellectual work.

The same blob can occur under several filenames and in several repositories. The same path can later hold a revised blob. These two situations must remain distinct.

The current schema uses occurrence IDs, exact-byte groups, repository contexts, collections, relationships and evidence. Curated evidence can identify a work when its exact numbered or exported edition remains uncertain. Such cases carry an identity note or unresolved reference rather than an invented exact match.

## Evidence priority

Read the work's own references and contribution statements first. Preserve source notes, footnotes, bibliography entries, page numbers and internal identifiers. Use original text extractions when they are available and identify that layer explicitly.

A citation proves that the work refers to another source. Stronger verbs require stronger evidence. "Builds on" needs an explicit contribution statement or comparable evidence. "Combined into" requires a retained account of identified inputs being used together. Folder membership establishes co-location only.

The Great Unveiling source-batch links rely on commit messages that preserve Luke's account of the input process. They are labelled supported process evidence, with no claim that every source affected every transcript passage.

## Internal references

Focus on Luke's own papers and plans. A known external reference can remain in the inventory, but is hidden from the default portfolio view. External references are not automatically imported as relationship nodes.

Prefer exact source paths and original filenames. When a source names an unavailable PDF and the repository contains a DOCX with a similar title, retain the alternate format and the uncertainty. Do not fabricate an edition equivalence.

Exact-copy sibling records may display relationships documented on another occurrence of the same blob. The evidence still identifies the citing occurrence, and each copy keeps its own Git history.

## Date handling

Store original values, precision and source alongside parsed values.

- Office: read docProps/core.xml created and modified. ZIP member dates are not substitutes.
- PDF: read the active document Info dictionary and document-level XMP. Preserve disagreement between fields.
- Body or source register: retain the locator and distinguish a directly read date from an earlier register's report.
- Filename: label it filename-declared rather than upgrading it to a verified writing date.
- Git: preserve author and committer dates separately. History rewrites and imports can change their relation to publication.
- Archive: retain capture timestamps as captures.

Repeated 23 December 2013 Word dates and Unix epoch creation values receive quality notes. A quality note does not delete the original field or invent a corrected value. The user can inspect the evidence.

An original first creation date may remain unknown. Date-only and month-only values must never acquire invented timezone or day precision. Display qualified timestamps in Australia/Brisbane while preserving their source offset in the raw field.

## Git coverage

The first pass enumerated the accessible repositories through two paginated inventory routes, checked the complete default-branch trees and retained truncated/error states. Every current PDF and Office path received a paginated Git commit lookup.

A current-path history does not automatically follow an earlier name. The cloud enrichment pass examines all reachable heads and tags, additions, modifications, deletions and candidate moves. It preserves scope and limitations. Removed repositories and unreachable rewritten history remain outside the available evidence.

The first recorded commit affecting a path is a repository-history observation. It is not proof of the exact push time or the intellectual work's original creation.

## Duplicate handling

Git blob IDs are compared within the same object-hash scheme. Matching blobs establish identical bytes. They do not establish copy direction.

Direction is recorded only when a source register or other explicit record identifies it. For example, a later source register can name Open Record as the source of a copy even when an earlier identical occurrence exists in UNGA81.

PDF and DOCX exports of a work remain separate files. Their intellectual relationship requires content or production evidence.

## Machine-discovered reference candidates

If the collector finds long, distinctive portfolio titles inside another original document, it records the match, source location and excerpt as a candidate. Similarity is a discovery aid. It does not automatically become a confirmed citation, derivation or synthesis.

Review candidates for bibliography context, edition identity, accidental title collisions and whether the later text is criticising, comparing or building on the source.

## Publication boundaries

This repository is public. Private source repository names, paths, excerpts and contents are excluded. The public inventory contains metadata and short evidence excerpts, with links back to the source; it does not duplicate all original binary documents.

## Validation

Before publication, validate every relationship endpoint, collection member and story document ID; preserve evidence URLs; check duplicate IDs and exact-byte grouping; compile browser JavaScript; inspect the deployed interface; and report the actual history and metadata coverage.

The scan report is authoritative for an enrichment run. A successful source-code commit alone is not evidence that a scan or deployment completed.

## Primary technical references

- [GitHub commit API](https://docs.github.com/en/rest/commits/commits)
- [GitHub Git tree API](https://docs.github.com/en/rest/git/trees)
- [GitHub: author and commit dates](https://docs.github.com/en/account-and-profile/how-tos/contribution-settings/viewing-commit-details-from-your-timeline)
- [Git log documentation](https://git-scm.com/docs/git-log)
- [PDF Association: metadata in PDF/A-1](https://pdfa.org/wp-content/uploads/2011/08/tn0003_metadata_in_pdfa-1_2008-03-182.pdf)
