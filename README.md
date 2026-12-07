# Comparative Transcriptomics of Cancer-Resistant Species: Kidney RNA-seq Across Human, Naked Mole-Rat and Bowhead Whale

## Overview
Some long-lived mammals show unusually strong resistance to cancer. This project
compares kidney transcriptomes of three species, human (*Homo sapiens*), naked
mole-rat (*Heterocephalus glaber*) and bowhead whale (*Balaena mysticetus*), to
identify genes and molecular mechanisms that may contribute to cancer resistance.
All analyses were run on the Galaxy platform.

## Aims
1. Compare gene expression across species separated by large evolutionary distances
   and identify genes and pathways that may contribute to cancer resistance.
2. Assess the relevance of these genes to humans.
3. Investigate whether variation in these genes is associated with differences in
   human cancer susceptibility.
4. Long term: identify candidate biomarkers that could help recognise people at
   higher cancer risk and support personalised prevention strategies.

*This repository covers the transcriptomic comparison (aims 1-2). Variant and
susceptibility analysis (aims 3-4) are [planned future work / in progress].*

## Study design
- Tissue: kidney, normal (non-diseased) samples
- Replicates: 3 biological replicates per species (9 samples total)
- Reads were **not trimmed**; quality was assessed with FastQC and MultiQC.

## Datasets
| Species | SRA accessions | Layout | Reference |
| Human | SRR5885319, SRR5885321, SRR5885325 | Paired-end | GRCh38, Ensembl release 116 annotation |
| Naked mole-rat | SRR5517195, SRR5517205, SRR5517216 | Single-end | HetGla_female_1.0 (GCF_000247695.1) |
| Bowhead whale | SRR1614140, SRR1614142, SRR1614143 | Paired-end | De novo transcriptome assembly |

## Workflows

### 1. Human and naked mole-rat (reference-based)
### 2. Bowhead whale (de novo, no reference genome)

### 3. Cross-species comparison
1. **Ortholog identification:** [tool, e.g. OrthoFinder] was used to find orthologous
   genes among the three species (human proteome, naked mole-rat proteome, and
   bowhead whale TransDecoder-predicted proteins).
2. **Count table:** expression values were merged for [one-to-one] orthologs
   across species.
3. **Differential expression:** DESeq2 [version] was used with [design / comparison,
   e.g. each cancer-resistant species vs human]. Significance thresholds:
   [adjusted p < 0.05, |log2FC| > 1].
4. **Downstream:** [GO / KEGG enrichment, if done].

## Tools and versions
| Step | Tool | Version |
|---|---|---|
| Download | fasterq-dump | 3.1.1+galaxy1 |
| QC | FastQC / MultiQC | [version] |
| Alignment | HISAT2 | [version] |
| Counting | featureCounts | [version] |
| De novo assembly | rnaSPAdes | [version] |
| Assembly QC | rnaQUAST | [version] |
| ORF prediction | TransDecoder | [version] |
| Quantification | Salmon | [version] |
| Orthology | [OrthoFinder] | [version] |
| Differential expression | DESeq2 | [version] |

## Repository structure
