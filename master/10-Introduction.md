---
document_id: university_bioinformatics_en:introduction
series_id: university_bioinformatics_en:_index
series_part: 1
document_version: 0.1.0
created: '2026-12-05'
updated: '2026-12-05'
title: Introduction – Bioinformatics
author: Stephan Kühn
document_type: Companion material
project_name: Learning Courses
course: bioinformatics
language: en
group: Course support
study_level: Bachelor
study_role: Subject introduction
categories:
- Education/Learning Courses
- University/Bioinformatics
keywords:
- Bioinformatics
- Introduction
website: https://monowlith.com
github: https://github.com/monowlith-com/learning-courses-university-bioinformatics-en
license: CC BY-NC-SA 4.0 International
---

# Introduction – Bioinformatics {#introduction}

## Biological information as a research subject {#S1}

Bioinformatics develops and uses computational methods to investigate biological data. Sequences, annotations, expression matrices and structural models are different representations of biological information. A data object is not the biological system itself: it represents selected properties under particular measurement and modelling assumptions.

## Significance {#S2}

Computational methods make it possible to compare biological observations and systematically investigate large datasets. Even precisely calculated results can be misleading without information about provenance, measurement quality and uncertainty. Bioinformatics therefore combines efficient computation with critical biological interpretation.

## Research questions {#S3}

Which sequence similarities are informative? How can we distinguish measurement noise from biological variation? Which properties of a statistical model persist with new data? These questions require clear definitions, suitable comparisons and transparent assumptions.

## Foundations and subfields {#S4}

Sequence analysis compares strings; genomics investigates extensive sequence and annotation data; transcriptomics examines expression measurements. Structural and systems bioinformatics extend the perspective to spatial models and relationships among components. Algorithms, probability and statistics provide common methodological foundations.

## Methods and reasoning {#S5}

Data are first read in documented formats and checked for plausible values. An algorithm solves a defined problem, whereas a statistical model additionally makes assumptions about data generation. Tests, versioned analyses and independent validation help identify implementation errors, data leakage and unjustified generalizations.

## Applications {#S6}

Typical tasks include interpreting database matches, comparing expression profiles and evaluating classification models. A match or predicted class initially provides a clue; its meaning depends on reference data, evaluation methods and biological context. Exercises use public or synthetic data.

## Connections with other disciplines {#S7}

Molecular biology and biochemistry supply the scientific context. Computer science investigates data structures and algorithms, while statistics addresses uncertainty in estimates and comparisons. Bioinformatics integrates these perspectives for specific biological questions without replacing experimental research or subject-matter validation.

## Outlook {#S8}

A defensible analysis includes not only a result but also data provenance, computational steps, assumptions and limitations. The course progresses from biological data formats through mathematical and algorithmic foundations to reproducible research interpretation.

[Course overview](20-Overview.md)

## Sources {#S9}

- [EMBL-EBI – Job Dispatcher Documentation: Example formats](https://www.ebi.ac.uk/jdispatcher/docs//formats/) · FASTA section: header and multi-line sequence; original short model sequence · Last accessed: 2026-12-04
- [Python Software Foundation – An Informal Introduction to Python](https://docs.python.org/3/tutorial/introduction.html) · Text, indexing, slicing and lists · Last accessed: 2026-12-04
- [OpenStax – Introductory Statistics 2e, 3.1 Terminology](https://openstax.org/books/introductory-statistics-2e/pages/3-1-terminology) · Events, conditional probability; reference sets · Last accessed: 2026-12-04
- [EMBL-EBI – Pairwise sequence alignment](https://www.ebi.ac.uk/training/online/courses/guide-to-sequence-analysis-tools/sequence-alignment/pairwise-sequence-alignment/) · Alignment types; scoring; dynamic programming · Last accessed: 2026-12-05
- [EMBL-EBI – Bioinformatics FAQs – Job Dispatcher Documentation](https://ebi-biows.gitdocs.ebi.ac.uk/documentation/faqs/bioinformatics/) · Percentage identity conventions; alignment symbols; global alignment · Last accessed: 2026-12-05
- [EMBL-EBI – What is ENA?](https://www.ebi.ac.uk/training/online/courses/ena-quick-tour/what-is-ena/) · Archive, reads, assemblies and annotation · Last accessed: 2026-12-05
- [EMBL-EBI – The UniProt databases](https://www.ebi.ac.uk/training/online/courses/uniprot-exploring-protein-sequence-and-functional-info/what-is-uniprot/the-uniprot-databases/) · Knowledgebase, review status, reference proteomes and archives · Last accessed: 2026-12-05
- [Batut, Kucher & Rasche / Galaxy Training Network – Quality Scores](https://training.galaxyproject.org/training-material/topics/sequence-analysis/faqs/quality_score.html) · Phred scale and encoding · Last accessed: 2026-12-05
- [EMBL-EBI – Genome bioinformatics: NGS, raw read pre-processing, quality control, and read mapping](https://www.ebi.ac.uk/training/materials/genome-bioinformatics-materials/raw-read-preprocessing-qc-read-mapping/) · Context of data quality and reference assignment (course overview) · Last accessed: 2026-12-05
- [EMBL-EBI – Functional genomics II: Design considerations](https://www.ebi.ac.uk/training/online/courses/functional-genomics-ii-common-technologies-and-data-analysis-methods/rna-sequencing/performing-a-rna-seq-experiment/design-considerations/) · Measurement design and count totals · Last accessed: 2026-12-05
- [EMBL-EBI – Functional genomics II: Number of replicates](https://www.ebi.ac.uk/training/online/courses/functional-genomics-ii-common-technologies-and-data-analysis-methods/rna-sequencing/performing-a-rna-seq-experiment/design-considerations/number-of-replicates/) · Technical and biological replicates · Last accessed: 2026-12-05
- [wwPDB – PDBx/mmCIF User Guide](https://mmcif.wwpdb.org/docs/user-guide/guide.html) · Atomic coordinates, numbering and metadata · Last accessed: 2026-12-05
- [RCSB PDB – Assessing the Quality of 3D Structures](https://www.rcsb.org/docs/general-help/assessing-the-quality-of-3d-structures) · Model character and missing regions · Last accessed: 2026-12-05
- [EMBL-EBI – Single Cell Expression Atlas: Download](https://www.ebi.ac.uk/gxa/sc/download) · Raw and normalised count files and metadata · Last accessed: 2026-12-05
- [EMBL-EBI – Dry-lab overview](https://www.ebi.ac.uk/training/materials/single-cell-rna-seq-analysis-using-python-materials/planing-your-experiment/pipeline-overview/) · Expression data and overview of clustering; conceptual only · Last accessed: 2026-12-05
- [scikit-learn – Common pitfalls and recommended practices](https://scikit-learn.org/stable/common_pitfalls.html) · Data leakage, section 12.2, lines 120–141 · Last accessed: 2026-12-05
- [GO FAIR Foundation – The FAIR Guiding Principles](https://www.gofair.foundation/fair-principles) · Findable, Accessible, Interoperable, Reusable, lines 34–144 · Last accessed: 2026-12-05
