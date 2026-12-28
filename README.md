# Open Medicine Data Engine

Open-source engine that turns French public drug data (BDPM files, CIS_CIP_Dispo_Spec, ANSM RSS feeds) into a versioned, machine-readable reference, with reproducible snapshots and deterministic alerts on publication.

Canonical repository: [Codeberg](https://codeberg.org/adelamare_dev/open-medicine-data-engine) · Mirror: [GitHub](https://github.com/adelamare-dev/open-medicine-data-engine)

## Status

Early stage. This repository is the public home of the project. No code has been published yet. The parsers, the schema, the alert engine, the read API and the documentation will land here as each milestone is completed. The [issue tracker](https://codeberg.org/adelamare_dev/open-medicine-data-engine/issues) is the place to follow progress and to report format observations.

## Why this exists

French public drug data is free to reuse and is the source of truth for the products, presentations, compositions and availability of medicines on the French market. Using it as it comes takes real work:

- the BDPM files start with data on the first line, so there is no header row to read the columns from;
- encodings are mixed (cp1252, latin-1, sometimes UTF-8 inside the same file) and line endings are CRLF;
- the column layout changes between publications without any version bump;
- some keys are not unique inside a file;
- the publications come without an official API, without a schema version, and without a changelog or a change notification.

Teams that need this data write their own parser and meet the same failures: a shifted column, a row dropped in silence, a status code nobody documented. This project does that work once, in the open, with fixtures taken from real dated publications so the parsing can be checked and replayed.

## What it will do

### M1 - Ingestion parsers for BDPM and ANSM feeds

Download and decode the public files, read the column layout of each file, keep the source publication date, and produce raw typed records. Covers CIS_bdpm.txt, CIS_CIP_bdpm.txt, CIS_COMPO_bdpm.txt, CIS_GENER_bdpm.txt, CIS_MITM_bdpm.txt, CIS_CIP_Dispo_Spec.txt, SMR/ASMR and the ANSM safety information and news RSS feeds. Each parser has fixtures taken from real publications and fails loudly on a layout change instead of dropping rows.

### M2 - Normalisation and unified versioned schema

Merge the parsed files into one reference: products, presentations (CIP7/CIP13), compositions, generic groups, SMR/ASMR, MITM status and availability per CIP. Publish the schema and its versioning rules, the provenance fields (source file, publication date, parser version) and quality diagnostics (unmatched keys, unknown status codes, missing presentations). Build reproducible dated snapshots with a manifest listing file name, publication date and hash.

### M3 - Shortage detection and alerts on publication

Compute deterministic diffs between two snapshots: new shortage, change from tension to shortage, return to availability, withdrawal, new ANSM safety item. Alerts are idempotent, keyed by (CIS, CIP13, status, source date), and always carry the source dates. Expose the result through a documented read API covering products, presentations, availability and alerts.

### M4 - Documentation, reference deployment and audit

Writer and operator documentation, one-command local deployment in a container, example clients, a public feedback note to ANSM and data.gouv on the format issues found during the work, and a final self-audit of test coverage, licence headers and data licence attribution.

## Data sources

| Source | Files | Cadence |
|---|---|---|
| BDPM (ANSM) | CIS_bdpm.txt, CIS_CIP_bdpm.txt, CIS_COMPO_bdpm.txt, CIS_GENER_bdpm.txt, CIS_MITM_bdpm.txt, SMR/ASMR | monthly |
| BDPM availability | CIS_CIP_Dispo_Spec.txt | roughly weekly in recent months |
| ANSM RSS feeds | safety information, news | as published |

Links, both checked on 2026-12-28:

- BDPM dataset: https://www.data.gouv.fr/datasets/base-de-donnees-publique-des-medicaments-base-officielle
- ANSM RSS feeds: https://ansm.sante.fr/page/flux-rss

Alerts are raised on publication. When a new file is published, the engine ingests it, compares it with the previous snapshot and emits the changes. Every record and every alert carries the source publication date.

## Design principles

- Fail-loud parsers, tested against fixtures from real publications.
- A versioned schema with explicit provenance: source file, publication date, parser version.
- Quality diagnostics that report what was dropped or could not be parsed.
- Reproducible dated snapshots, each with a manifest: file name, publication date, hash.
- Pure deterministic diffs, computed from two snapshots with no network access.
- Idempotent alerts, keyed by (CIS, CIP13, status, source date).
- An engine that runs offline on fixtures, with no network and no credentials.

## Out of scope

The engine works on public data only. Clinical advice, approved clinical content and proprietary databases sit outside it, and this repository ships no hosted commercial service.

## Licence

### Code, schema and documentation in this repository

MIT. See [LICENSE](LICENSE). MIT is a permissive licence approved by the Open Source Initiative: reuse, modification and redistribution are allowed, including in commercial products, as long as the copyright notice is kept.

### Upstream data

The MIT licence covers this repository only. It does not cover the data.

BDPM files are published under the Licence Ouverte 2.0 (Etalab). Reuse is free, including commercially, on condition of mentioning the source and the date of the last update of the reused information, without suggesting an official endorsement and without misleading about the content, the source or the date. Licence text: https://github.com/etalab/licence-ouverte/blob/master/LO.md

Reuse of the information published on ansm.sante.fr, RSS feeds included, is governed by articles L. 321-1 and following of the CRPA: the information must not be altered, its meaning must not be distorted, and the source and the date of the last update must be mentioned (article L. 322-1 CRPA). The ANSM logo is protected and must not be used without written authorisation. Source: https://ansm.sante.fr/page/mentions-legales

Snapshots and derived data keep the terms of the upstream sources. The attribution block is part of the outputs.

This project is independent. It claims no official endorsement by ANSM, HAS, UNCAM or the French State.

## Project links

- Canonical repository: https://codeberg.org/adelamare_dev/open-medicine-data-engine
- GitHub mirror: https://github.com/adelamare-dev/open-medicine-data-engine
- Issue tracker: https://codeberg.org/adelamare_dev/open-medicine-data-engine/issues
- BDPM dataset: https://www.data.gouv.fr/datasets/base-de-donnees-publique-des-medicaments-base-officielle
- ANSM RSS feeds: https://ansm.sante.fr/page/flux-rss

Maintainer: Blockchain & Cie (EURL), France. Questions, bug reports and format observations: open an issue on [Codeberg](https://codeberg.org/adelamare_dev/open-medicine-data-engine/issues).
