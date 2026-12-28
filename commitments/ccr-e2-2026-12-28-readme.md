# Compute Commitment Register (CCR) — ccr-e2-2026-12-28.csv

Date: 2026-12-28
Epoch: E2, as of 2026-12-28
Version of the register's rules: Methodology V1.1
Rows: one per line item of each record.
Excel: open the file through Data > From Text/CSV, with the file origin set to UTF-8, so that Japanese and accented characters display correctly.
Licence: The register's data — its records, line items, figures, and observations, and the downloadable data file — is published under the Creative Commons Attribution 4.0 International licence (CC BY 4.0). *The Compute Commitment Register: Methodology* is published under the same licence. The words of instruments quoted in the register stay under their owners' terms. Citation and quotation are permitted in every case.
Citation: Cite the data as: Warmth Engine, Compute Commitment Register, Methodology V1.1, Epoch E2, observation of 28 December 2026, warmthengine.com/commitments/.

## Coverage acknowledgement

The figures describe compute commitments Warmth Engine has located and verified against the register's evidence standard, not the population of commitments that exist. Counts are floors. Coverage expands as instruments are found. A record's presence carries no information about its scale beyond its band; declared quantities are shown as published and are never compared or summed. The challenge list is a dated observation of the lists of the institutions that pass the qualifying definition and changes only at an epoch boundary.

## Limits of the method

The method carries the following limits.

1. **Disclosure base.** The disclosure base is concentrated in public allocation programmes, which publish their awards in instrument classes that pass the class gate (§III.4).
2. **Regional concentration.** For Epoch E2, four European-authored institutions and the United Nations meet the qualifying definition (§V.2); no Asian, African, or Latin American list does. Two of the five institutions survey perceived risk. The definition is published so that this concentration can be tested at each refresh.
3. **Privacy and data protection.** A privacy-research purpose is not always assigned under a candidate. Whether it is depends on the institutions' lists in force and on the Privacy convention (§VI). A purpose is not assigned under the convention's candidate where privacy is a constraint on a method whose stated purpose is something else.
4. **Programme purpose.** Under the assignment rule, a purpose that names an AI capability, method, benchmark, or course, and names a sector only as a domain of application, is logged as matching no candidate. Part of the count of passages matching no candidate therefore reflects the rule's strictness.
5. **Asymmetry of publication.** One record may represent a programme with no published award list, and another a programme that publishes hundreds of awards and names several challenges. Counts are floors of disclosure, not of activity.
6. **Non-quantification.** A record's presence carries no scale information beyond its band. Declared quantities are shown as published and are never compared or summed (§VII.5).
7. **Maintenance.** Open-ended intake, the epoch discipline of §V.6, and evidence archiving are recurring work Warmth Engine undertakes for the register.
8. **Band D.** The class gate excludes press releases, blogs, and keynotes (§III.4), so a corporate or philanthropic commitment made only in such a document cannot enter.
9. **Discovery circularity.** Research models help to locate the challenge lists and the instruments, and what they do not find can be absent from the Reference or the register. The coverage of both therefore reflects the models' reach.
10. **Purpose text.** Assignment depends on the purpose text each actor publishes. An actor that prints titles only will have its purposes assigned under fewer challenges than one that also prints summaries. An actor that states its purpose as national capability, industry development, or access to compute will have it assigned under fewer challenges than one that names the problem the compute is directed at. The counts of passages matching no candidate and of passages stating no purpose (§VII.1) show the effect.
11. **Publishing rhythm.** Counts of records reflect how often an actor publishes a decision, not how much it commits. An actor that decides several times a year contributes more records than one that decides once, and a continuous programme contributes one record however many awards it holds. Actors are counted once whatever their rhythm.
12. **Trend items.** A trend on an institution's list is read as the challenge it describes (§V.4). Whether a challenge reaches the threshold can depend on that reading. The Reference names each published challenge that reaches the threshold only with an item read in this way.
13. **Printed words.** The register compares the words a passage prints (§VI), and Equality allows only the differences it lists (§VI.1). A different word does not match, whether it is a synonym or a related word, and in the vocabulary layer an abbreviation never carries a match. A purpose can name a candidate's hazard in words other than those that count as naming it, or only by an abbreviation. Such a purpose is therefore logged as matching no candidate (§VII.1), unless other words in it count as naming a candidate's hazard. A line item that names an expert institution's issue in other words is not matched against that named issue (§VI.3).

## Columns

1. `record_id` — from `id`. record_id: CCR-<nnnn> (serial, never reused)
2. `actor_id` — from `actor_of_record`, the register actor ID. actor_id: <the register's ID for the actor of record> (Methodology V1.1, §IV, Actor of record, and §VII.3)
3. `actor` — from `actor_of_record`, the name after the actor ID. actor: <the name the register holds for the actor of record> (Methodology V1.1, §IV, Actor of record)
4. `actor_type` — from `actor_type`. actor_type: government | agency | supranational | public research/HPC | corporation | foundation. "public research/HPC" is a public research or computing centre. (Methodology V1.1, §II)
5. `actor_country` — from `actor_country`. actor_country: <country or "multilateral">
6. `actor_name_as_printed` — from `actor_name_as_printed`. actor_name_as_printed: <the name the instrument prints for the actor of record; the actor's entry holds the canonical name and every printed variant> (Methodology V1.1, §VII.3)
7. `instrument_title` — from `instrument_title`. instrument_title: <verbatim>
8. `instrument_class` — from `instrument_class`. instrument_class: I1–I10 (Methodology V1.1, §III.4)
9. `instrument_date` — from `instrument_date`. instrument_date: <YYYY-MM-DD> (Methodology V1.1, §IV, One record per instrument)
10. `round_as_printed` — from `round_as_printed`. round_as_printed: <the actor's round label as printed, such as a cohort, a call cut-off date, a fiscal year, or a period within a fiscal year> | null (a continuous programme or a single instrument has no round and carries null) (Methodology V1.1, §IV, Allocation records)
11. `band` — from `band`. band: A | B | C | D (Methodology V1.1, §IV, Bands)
12. `status` — from `status`. status: Committed | Allocated (Methodology V1.1, §II)
13. `ai_compute` — from `ai_compute`. ai_compute: stated | not stated (read from the instrument and set once for the whole record) (Methodology V1.1, §II)
14. `quantity_type` — from `quantity_type`. quantity_type: GPU-hours | node-hours | core-hours | node-hours; core-hours (where the instrument prints both units) | service units | accelerator count | petaflops/exaflops | cloud credits | money earmarked for compute | quota on named system | other (Methodology V1.1, §III.3)
15. `time_frame` — from `time_frame`. time_frame: <as stated>, with a marked English translation where the original is not English (Methodology V1.1, §IV, Dates)
16. `period_start` — from `period_start`. period_start: <YYYY-MM-DD> | null (only where the instrument states a start date; never derived from phrases such as "by 2030") (Methodology V1.1, §IV, Dates)
17. `period_end` — from `period_end`. period_end: <YYYY-MM-DD> | null (same rule) (Methodology V1.1, §IV, Dates)
18. `epoch` — from `epoch`. epoch: <epoch of the Reference edition in force> (Methodology V1.1, §V.6)
19. `entered` — from `entered`. entered: <YYYY-MM-DD>
20. `commitment_evidence_url` — from `commitment_evidence.url`. commitment_evidence_url: the address of the commitment instrument (Methodology V1.1, §II and §III.1)
21. `commitment_evidence_snapshot` — from `commitment_evidence.snapshotUrl`. commitment_evidence_snapshot: the address of the archived copy of the commitment instrument (Methodology V1.1, §III.1)
22. `delivery_evidence_url` — from `delivery_evidence.url`. delivery_evidence_url: the address of the delivery evidence, a document evidencing award, disbursement, or use, where one exists (Methodology V1.1, §II and §III.1)
23. `delivery_evidence_snapshot` — from `delivery_evidence.snapshotUrl`. delivery_evidence_snapshot: the address of the archived copy of the delivery evidence (Methodology V1.1, §III.1)
24. `line_item` — from the line item's place in the record's `line_items`, counted from 1. line_item: the line item's position in its record. A line item is one purpose-bearing entry within a record. Where an award's purpose names several challenges, there is one line item per challenge, each showing the same declared quantity. (Methodology V1.1, §IV, Line items)
25. `challenge` — from `line_items[].challenge`. challenge: the candidate in the run table under which the line item is assigned (Methodology V1.1, §VI)
26. `standing` — from `line_items[].standing`. standing: published | sub-threshold (whether the line item's candidate is a published challenge or is below the threshold) (Methodology V1.1, §V.4)
27. `identifier_as_printed` — from `line_items[].identifier_as_printed`. identifier_as_printed: the award's identifier exactly as the instrument prints it
28. `resource_name` — from `line_items[].resourceName`, the names joined by "; ". resource_name: the resource named on the award, each name as printed. Several names are joined with "; ". (Methodology V1.1, §IV, Actor of record)
29. `commitment_verbatim` — from `line_items[].commitment_verbatim`. commitment_verbatim: the passage the instrument prints as the award's commitment, as printed (Methodology V1.1, §III.1)
30. `purpose_verbatim` — from `line_items[].purpose_verbatim`. purpose_verbatim: <as printed> (Methodology V1.1, §III.1)
31. `purpose_translation` — from `line_items[].purpose_translation`. purpose_translation: the marked English translation of a non-English purpose_verbatim (Methodology V1.1, §III.1)
32. `quantity_as_stated` — from `line_items[].quantity_as_stated`. quantity_as_stated: the quantity the instrument prints for the line item, in the form the instrument prints it, with its unit where the instrument prints one. It is never converted. (Methodology V1.1, §III.5 and §IV, Line items)
33. `track_as_printed` — from `line_items[].track_as_printed`. track_as_printed: the finer label the actor prints inside a round, such as an access mode or a category, as printed, or null (Methodology V1.1, §IV, Allocation records)
34. `remarks_as_printed` — from `line_items[].remarks_as_printed`. remarks_as_printed: a classification code or remarks cell the instrument prints for the award, as printed, or null (Methodology V1.1, §VI)
35. `notes` — from `line_items[].notes`. notes: a note the register adds to the line item, such as "no unit word printed" where the instrument prints a figure with no unit word.
36. `matched_against` — from `line_items[].matched_against`, each entry as `<parent issue>` or `<parent issue> (associated risk: <risk term>)`, joined by "; "; "distinct item credited to no single issue" and "not matchable" as stored; empty for a line item matched against no issue. matched_against: for a line item assigned under a challenge whose expert side is published, one entry for each parent issue under which a match of the line item counts, the entries joined with "; ". Each entry names the parent issue as the expert institution prints it. Where the line item is matched under that parent issue only through associated-risk terms, the entry takes the form "<parent issue> (associated risk: <risk term as printed>)". Where more than one such term counts, the entry gives the first in the passage. A line item whose only match is a distinct item carries "distinct item credited to no single issue". A line item counted apart as not matchable carries "not matchable". A line item matched against no named issue carries no entry. (Methodology V1.1, §VI.3, Associated risks and Reporting)
37. `purpose_form` — from `line_items[].purpose_form`. purpose_form: the form of the purpose the actor publishes for the line item, "summary", "title only", or "short phrase" (Methodology V1.1, §VI.3, Counting)
38. `source_url` — from `line_items[].source_url`. source_url: the address the line item was read from (Methodology V1.1, §III.1)
39. `source_snapshot` — from `line_items[].snapshotUrl`. source_snapshot: the address of the archived copy of the source the line item was read from (Methodology V1.1, §III.1)
