---
name: citation-data
description: General scholarly and document citation data workflow. Use when choosing, collecting, validating, deduplicating, linking, documenting, or analyzing citation, bibliographic, authorship, affiliation, patent, policy, legal, or publication metadata from sources such as Crossref, OpenAlex, Semantic Scholar, PubMed, ORCID, ROR, patent databases, archives, or institutional repositories.
---

# Citation Data

## Core Principle

Treat bibliographic and citation data as measured administrative data, not ground truth. Document
coverage, identifiers, matching rules, timestamps, and known missingness before analysis.

## Source Evaluation

Compare candidate sources on:

- Coverage by field, document type, language, country, and time.
- Available identifiers such as DOI, ISBN, PMID, arXiv ID, ORCID, ROR, patent ID, or local IDs.
- Citation direction, reference completeness, and update frequency.
- Metadata fields, license, rate limits, and redistribution rules.
- Known biases, deduplication quality, and entity-resolution support.

Prefer primary or well-documented sources when exact provenance matters.

## Ingestion

For each pull, record:

- Source name and access method.
- Query, filter, endpoint, or download URL.
- Download date and snapshot/version.
- Raw schema and row counts.
- License or access constraints.
- Rebuild command or script.

Store raw data immutably and perform cleaning in separate derived artifacts.

## Validation

Check:

- Identifier validity and duplicate identifiers.
- Missing titles, years, authors, venues, references, and affiliations.
- Citation edges whose source or target is absent from the node table.
- Implausible dates, future dates, and publication-year conflicts.
- Entity-resolution collisions and split entities.
- Coverage against known benchmark papers, authors, institutions, or documents.

## Linking

Use deterministic identifiers where available. When fuzzy matching is required, save match scores,
blocking rules, manual overrides, and unresolved cases. Never silently merge entities that differ on
high-confidence identifiers.

## Documentation

For every cleaned citation dataset, include the schema, source coverage, filters, matching policy,
known limitations, and interpretation constraints. State whether citation counts, references, and
entity identities are complete enough for the intended claim.
