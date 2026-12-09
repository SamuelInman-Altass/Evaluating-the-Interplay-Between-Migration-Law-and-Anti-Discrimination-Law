# Evaluating the Interplay Between EU/UK Migration Law and Religious Anti-Discrimination Law

**Oxford Computational Political Science Group (OCPSG)**, Department of International Relations, University of Oxford · Group research project, 2026 · [The group's final presentation (PDF)](https://drive.google.com/file/d/1crD7jEBMiGkzx8SYV-TTFHnno9aMmrFl/view)

My role: computational lead, building the end-to-end pipeline that turns legal text into a measurable index of how protective it is.

## In brief

Does migration law weaken religious anti-discrimination protection in practice, even where the law on paper stays protective? The project uses natural language processing to measure how "protective" or "permissive" EU and UK legal language is towards religious minorities, across legislation, parliamentary debate and court judgments in about 25 jurisdictions from 2006 to 2026, and is designed to link that measure to real-world outcomes such as complaints, enforcement and case results.

## The approach

- **Three-tier corpus:** legislation (treaties, directives, UK statutory instruments, the Immigration Rules), debate (Hansard and European Parliament plenaries) and adjudication (CJEU, ECtHR, UK Supreme Court and Upper Tribunal judgments).
- **Segment-level scoring:** each paragraph, speech turn or clause is scored for its stance towards legal protection (protective, restrictive, mixed or neutral) and for the doctrinal frame it uses.
- **Protectiveness index:** the scores are combined into one figure per jurisdiction, year and tier, with bootstrap uncertainty intervals.
- **Implementation gap and drift:** the difference between formal law and the guidance that puts it into practice, and how terms such as "neutrality" and "integration" shift in meaning over time.

## Files

| File | What it is |
|---|---|
| `Pipeline.zip` | The pipeline: ingest, relevance filter, stance and frame scoring, embeddings, the protectiveness index, the implementation gap, semantic drift and the link to outcome data, with tests, a gold-standard codebook and its own README |

## Running it

Unzip `Pipeline.zip` and follow its `README.md`. The pipeline runs locally, and the stance scorer works without any API key by default. The legal corpus itself (about 9.6 GB) is not included.

## Licence

Released under the MIT licence (see [`LICENSE`](LICENSE)). Thank you to everyone in the group who contributed.
