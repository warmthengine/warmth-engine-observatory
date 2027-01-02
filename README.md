# Warmth Engine · Compute Commitment Register

**Verified records of computing capacity committed to societal challenges.**

[![Licence: CC BY 4.0](https://img.shields.io/badge/Licence-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

---

## Overview

The Compute Commitment Register records, for any named actor, publicly documented commitments of computing capacity to a stated societal challenge, and records whether the instrument states that the capacity is for AI. It is published and maintained by Warmth Engine.

Each record rests on one instrument, such as a budget line, an award list, or a filing, and states what that instrument commits. The register holds the instrument for every commitment it records. Each record is counted once under every challenge it names.

**The register's page:** [warmthengine.com/commitments/](https://warmthengine.com/commitments/)

---

## How to read the figures

The figures describe compute commitments Warmth Engine has located and verified against the register's evidence standard, not the population of commitments that exist. Counts are floors. Coverage expands as instruments are found. A record's presence carries no information about its scale beyond its band; declared quantities are shown as published and are never compared or summed. The challenge list is a dated observation of the lists of the institutions that pass the qualifying definition and changes only at an epoch boundary.

Every published figure is a dated observation. An epoch is the period during which the Challenge List Reference is unchanged: its rules, its institutions, and its table of candidates. Figures are comparable only within an epoch.

---

## Machine access

Everything the register publishes is free to read, with no account and no token.

- The MCP server is at https://warmthengine.com/mcp (JSON-RPC 2.0 over streamable-HTTP). These are the server's tools. `get_register_overview` gives the figures and what has changed. `search_commitments` finds records, and `get_commitment` returns records in full with their evidence. `search_line_items` finds single awards inside records. `get_challenge_list` gives the challenges and the institutions that name them. `get_expert_side` gives the issues that one expert institution names within a challenge, with the line items matched against them. `get_methodology` explains the register's terms, fields, and rules in their published words.
- The register's data is at https://warmthengine.com/api/commitments, with the same values as the register's page.
- The observation log, which holds every dated observation, is at https://warmthengine.com/api/commitments/observations.
- The downloadable data file (CSV), its companion file, and the Challenge List Reference's file are linked from [the register's page](https://warmthengine.com/commitments/).

---

## Documents

| Document | Where |
|---|---|
| *The Compute Commitment Register: Methodology*, Version 1.1. The register's method | [Page](https://warmthengine.com/commitments/methodology/v1.1/) · [DOI 10.5281/zenodo.25174397](https://doi.org/10.5281/zenodo.25174397) |
| *The Compute Commitment Register: Codebook*. Five rules of the vocabulary layer and ten rules of the expert side, stated in full | [Page](https://warmthengine.com/commitments/codebook/v1.1/) |
| *How commitments are recorded*. The register's method, explained in plain terms | [Page](https://warmthengine.com/commitments/guide/) |
| Challenge List Reference. The fixed-order list of societal challenges to which records are assigned. The register's page shows the current edition and links its file | [The register's page](https://warmthengine.com/commitments/) |
| *WEO Methodology Manual*, Version 1.5. Written for the Warmth Engine Observatory, which is frozen, and listed because the register's Methodology uses three of the Manual's sections | [Page](https://warmthengine.com/research/methodology/manual/) · [DOI 10.5281/zenodo.21278280](https://doi.org/10.5281/zenodo.21278280) |

The site's [Methodology](https://warmthengine.com/methodology.html) page lists the same documents, and [About](https://warmthengine.com/about.html) says who keeps the register, how it is made, and how an actor of record asks for a correction.

---

## This repository

The repository holds the pages of warmthengine.com: the register's page, the pages of its documents, About, and the terms. The register's page reads its data from the register's data address.

---

## How to cite the data

The register's page shows the current citation line for the data. The line carries the date of the current observation.

---

## Licence

The register's data — its records, line items, figures, and observations, and the downloadable data file — is published under the Creative Commons Attribution 4.0 International licence (CC BY 4.0). The Compute Commitment Register: Methodology is published under the same licence. The words of instruments quoted in the register stay under their owners' terms. Citation and quotation are permitted in every case.

See [LICENSE.md](LICENSE.md) for each document's licence and credit line.

---

## Earlier work

The Warmth Engine Observatory, a Warmth Engine project, tracked AI infrastructure coordination dynamics across geopolitical blocs through verified events and the Coordination Connections between them. It was frozen on 30 December 2026. The Observatory's data is no longer served. The Observatory's papers are listed on [About](https://warmthengine.com/about.html).

---

## Contact

- **Website:** [warmthengine.com](https://warmthengine.com)
- **Email:** warmthengine@proton.me

---

## Acknowledgements

The site uses these typefaces:

- **[Geist](https://vercel.com/font)** (SIL Open Font Licence)
- **[Geist Mono](https://vercel.com/font)** (SIL Open Font Licence)