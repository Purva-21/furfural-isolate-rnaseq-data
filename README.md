# furfural-isolate-rnaseq-data

Simulated input tables for an RNA-seq analysis exercise on a furfural-adapted
*Lactiplantibacillus plantarum* isolate and its passage control. The values were
generated for the exercise and are not measurements.

| File | Contents |
|---|---|
| `culture_plan.tsv` | planned strain and furfural dose of each culture |
| `harvest_record.tsv` | harvest time, OD600 and supernatant furans of each culture |
| `library_sheet.tsv` | sequencing libraries and their read statistics |
| `gene_counts.tsv` | read-pair counts per gene and library |
| `gene_annotation.tsv` | gene symbol, product, biotype and replicon |
| `isolate_variants.tsv` | variant sites called in the adapted isolates |
| `genotype_check.tsv` | RNA reads at those sites, per library |
| `resequencing_coverage.tsv` | relative resequencing depth of each gene per genome |

All files are tab-separated with a header row.
