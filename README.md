# RNA-seq of a furfural-adapted *Lactiplantibacillus plantarum* isolate: input tables

Input tables for a data-analysis exercise on how a furfural-adapted isolate of
*Lactiplantibacillus plantarum* differs in gene expression from its passage control.

**The expression, culture and coverage tables are simulated. They are not measurements.**
The variant calls and the gene annotation come from public sources, listed under
[Sources](#sources).

## The experiment the tables describe

A *L. plantarum* strain was evolved for ten weeks by daily serial transfer in modified MRS
broth with furfural, raised stepwise to 8 g/L. A passage control (PC) was transferred
alongside without the inhibitor. Two isolates were picked from each of the three evolved
populations (F1, F2, F3).

One adapted isolate, F1a, was profiled by RNA-seq together with the PC:

- Each strain was grown as six independent cultures at 37 °C: three without furfural and
  three with 3.5 g/L furfural added at inoculation.
- Cultures were harvested after 16 h. The supernatant went to GC analysis of furfural and
  furfuryl alcohol, and the cells to RNA extraction.
- Ribosomal RNA was depleted and stranded libraries were sequenced. Read pairs were aligned
  to the *L. plantarum* WCFS1 genome and counted per gene.
- RNA reads were also counted at the variant sites that whole-genome resequencing called in
  the six adapted isolates.
- The resequencing reads of the PC and of each isolate were aligned to WCFS1, and their depth
  over each gene is given relative to the median depth of that genome.

## Files

All files are tab-separated text with a header row.

| File | One row per | Columns |
|---|---|---|
| `culture_plan.tsv` | culture | `culture_id`; `strain` (planned strain); `furfural_g_per_L` (planned dose); `replicate` |
| `harvest_record.tsv` | culture | `culture_id`; `harvest_h` (hours from inoculation to harvest); `od600`; `furfural_g_per_L` and `furfuryl_alcohol_g_per_L` (measured in the supernatant at harvest) |
| `library_sheet.tsv` | library | `library_id`; `culture_id`; `prep_number` (order of library preparations from the culture's RNA); `read_pairs`; `pct_aligned`; `reads_assigned` (read pairs assigned to genes); `sense_fraction` (fraction of assigned read pairs in the protocol's strand orientation) |
| `gene_counts.tsv` | gene | `gene_id`; one column of read-pair counts per library |
| `gene_annotation.tsv` | gene | `gene_id` (locus tag); `symbol`; `product`; `gene_biotype`; `replicon` |
| `isolate_variants.tsv` | variant site | `site_id`; `position` (bp); `gene_id`; `nucleotide_change`; `amino_acid_change`; `mutation_type`; `product`; `F1a`, `F1e`, `F2a`, `F2d`, `F3d`, `F3e` (1 if called in that isolate, 0 if not) |
| `genotype_check.tsv` | library and variant site | `library_id`; `site_id`; `ref_reads` and `alt_reads` (RNA reads showing the reference and the variant allele) |
| `resequencing_coverage.tsv` | gene | `gene_id`; `PC`, `F1a`, `F1e`, `F2a`, `F2d`, `F3d`, `F3e` (depth over the gene relative to that genome's median depth) |

## Sources

- **Design and variant calls.** The experimental design follows Sharma et al. 2026,
  *Bioresources and Bioprocessing* 13:108,
  [doi:10.1186/s40643-026-01106-4](https://doi.org/10.1186/s40643-026-01106-4) (CC BY 4.0).
  `isolate_variants.tsv` holds the resequencing variant calls from that article's Additional
  file 2, with per-isolate presence recoded to 1 and 0 and a `site_id` added.
- **Gene annotation.** `gene_annotation.tsv` is taken from the *L. plantarum* WCFS1 RefSeq
  annotation (NCBI NC_004567.2 and its plasmids), reduced to five columns.
- **Everything else** was generated for this exercise.

## Licence

The simulated tables are released under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The variant calls keep the CC BY 4.0
licence of the source article.
