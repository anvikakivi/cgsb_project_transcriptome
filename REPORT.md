# RNA-seq Differential Expression: Wild Type (WT) vs. Δsnf2 Knockout

**Course:** CGSB Assignment – Track A (RNA-seq, *Saccharomyces cerevisiae*, ENA PRJEB5348)

---

## 1. Overview & Pipeline Execution

We analyzed *Saccharomyces cerevisiae* RNA-seq data from the Schurch/Gierliński experiment (ENA PRJEB5348) comparing 6 Wild Type (WT) biological replicates and 6 Δsnf2 knockout biological replicates (50 bp single-end reads, ~1.5 million reads per sample, all from the same lane) against the Ensembl *Saccharomyces cerevisiae* R64-1-1 cDNA transcriptome[cite: 1, 6].

The Snakemake pipeline runs `fastp` per sample, builds the Salmon index (`salmon_index`) and transcript-to-gene map (`tx2gene`), runs `salmon_quant` per sample, performs gene-level summarization and differential expression (`deseq2`), and aggregates QC metrics (`multiqc`.

- **Dry run & SLURM submission:** We checked the workflow with `snakemake -n` (29 total jobs: 12 `fastp`, 12 `salmon_quant`, 1 `salmon_index`, 1 `tx2gene`, 1 `deseq2`, 1 `multiqc`, 1 `all`) and submitted runs to the cluster via `sbatch run_snakemake.sbatch` on the `cpu_student` partition (8 cores).

---

## 2. Task 5: Reproducibility Probe (`snakemake -n --configfile my_params.yaml`)

- **Parameter changed in probe:** lfc_threshold as 0.5.
- **Dry-run job summary:** 
Job stats:
job             count
------------  -------
fastp              12
salmon_index        1
tx2gene             1
salmon_quant       12
deseq2              1
multiqc             1
all                 1
total              29
- **Why those jobs re-run:** Snakemake is incremental and re-runs a job only if its outputs are missing or older than its inputs, or if its code or configuration parameters changed. Changing a downstream parameter like `lfc_threshold` only invalidates `deseq2` (and `all`), whereas changing `kmer` invalidates `salmon_index` and cascades to `salmon_quant`, `deseq2`, and `all` while keeping unaffected upstream steps like `fastp` untouched.

---

## 3. Task 6: Default Results & Sanity Checks
  
### Sanity Check 1: *SNF2* (`YOR290C`) Deletion
  *SNF2* corresponds to yeast gene ID `YOR290C` and was deleted in the Δsnf2 group[cite: 2, 7]. In the default DESeq2 run, `YOR290C` shows strong downregulation in Δsnf2 (`baseMean = 126.7097638`, `log2FoldChange = -10.14379871`, `lfcSE = 0.8399462648`, `stat = -12.0767234`, `pvalue = 1.40e-33`, `padj = 1.53e-31`)[cite: 2, 12]. This confirms the sample sheet, quantification, and `WT`/`snf2` condition labels match the knockout[cite: 2, 7].
  
### Sanity Check 2: PCA Grouping & Within-Group Spread
  In the default PCA (`pca.pdf`), PC1 accounts for **72%** of the variance and cleanly separates WT (negative PC1) from Δsnf2 (positive PC1), while PC2 accounts for **11%** (83% total). Notably, WT samples show wider spread along PC2 (three with positive PC2 values and three with negative PC2 values) compared with the tighter Δsnf2 cluster—a pattern we report directly and interpret alongside sample QC and biological variability rather than hiding[cite: 2, 7].

### Sanity Check 3: `fastp` Filtering Survival & Salmon Mapping Rates
- **Read survival after `fastp`:** Across all 12 samples, `99.5%–99.6%` of reads passed filtering (`% PF (Reads)`), with `1.1M–2.7M` reads retained after filtering (`~1.09M–2.70M` passed in `fastp`; only `~4.7k–11.2k` low quality, `0–2` too many `N`, and `0` too short/long)[cite: 2].
- **Salmon mapping fraction (`% Aligned`):** In the default run, alignment rates ranged from **78.5%** (`snf2_5`) to **85.8%** (`snf2_3`) across the 12 samples (`WT_1`: 85.7%, `WT_2`: 82.8%, `WT_3`: 80.9%, `WT_4`: 83.5%, `WT_5`: 82.2%, `WT_6`: 83.3%; `snf2_1`: 83.6%, `snf2_2`: 85.2%, `snf2_3`: 85.8%, `snf2_4`: 83.0%, `snf2_5`: 78.5%, `snf2_7`: 82.0%).

### Main Biological Interpretation at Defaults
Deleting *SNF2* (a SWI/SNF chromatin-remodelling subunit) causes a substantial shift in the *S. cerevisiae* transcriptome, with widespread significant changes in both directions and strong downregulation among strongly affected genes[cite: 2, 6]. Because counts reflect relative transcript abundance normalized via DESeq2 size factors under a negative binomial model, these findings show major expression changes associated with *SNF2* loss rather than direct proof of genomic deletion or direct chromatin occupancy alone[cite: 9].

---
  
## 4. Parameter Exploration (`lfc_threshold = 0.5` and `kmer = 25`)
  
Starting from `results_default/`, we changed one parameter at a time in `my_params.yaml` (`sbatch run_snakemake.sbatch my_params.yaml`) and saved each run's outputs[cite: 2].

| Run | Parameter Changed | `% Aligned` Range Across Samples | `YOR290C` (`SNF2`) Results | Sig. Genes (`padj < 0.05`) | Effect & Explanation |
| --- | --- | --- | --- | --- | --- |
| **Default** | `config.yaml` defaults[cite: 2] | `78.5%–85.8%` (`snf2_5` to `snf2_3`) | `log2FC = -10.1438`, `lfcSE = 0.8399`, `stat = -12.0767`, `pvalue = 1.40e-33`, `padj = 1.53e-31`[cite: 12] | `[N_default]`[cite: 2] | Baseline WT vs. Δsnf2 separation on PC1 (72%) and PC2 (11%). |
| **`lfc` run** | `lfc_threshold: 0.5`[cite: 2] | `80.3%–87.6%` (`snf2_5` to `snf2_3`) | `log2FC = -10.1438`, `lfcSE = 0.8399`, `stat = -12.0767`, `pvalue = 8.18e-31`, `padj = 1.90e-28`[cite: 12] | `[N_lfc]`[cite: 2] | Applies a stricter fold-change threshold (`lfc_threshold = 0.5`), changing hypothesis testing/adjusted p-values while `YOR290C` stays strongly downregulated[cite: 2, 9, 12]. |
| **`kmer` run** | `kmer: 25`[cite: 2] | `78.5%–85.8%` (`snf2_5` to `snf2_3`) | `baseMean = 128.8054`, `log2FC = -10.1674`, `lfcSE = 0.8398`, `stat = -12.1064`, `pvalue = 9.77e-34`, `padj = 1.09e-31`[cite: 12] | `[N_kmer]`[cite: 2] | Rebuilds the Salmon index with `k = 25`[cite: 2, 7]. With 50 bp reads[cite: 2, 9], k-mer length alters matching specificity/sensitivity and slightly shifts `baseMean`, `log2FoldChange`, and p-values[cite: 12]. |

### What Stayed the Same vs. What Depended on Parameters
- **Invariant across runs:** WT and Δsnf2 separate along PC1, *SNF2* (`YOR290C`) remains strongly downregulated in Δsnf2, and both up- and downregulated genes are present[cite: 2, 12].
- **Parameter-dependent:** Exact significant gene counts and volcano plot classification (`lfc_threshold` and `kmer`), exact `YOR290C` `pvalue`/`padj`/`log2FoldChange`/`baseMean` values, and per-sample mapping/quantification metrics (`kmer`)[cite: 2, 12].

---

## 5. References

1. Schurch et al. Yeast RNA-seq experimental dataset, ENA accession PRJEB5348[cite: 6].
2. Chen et al. (2023). fastp: an ultra-fast all-in-one FASTQ preprocessor. *Bioinformatics*.
3. Patro et al. (2017). Salmon provides fast and bias-aware quantification of transcript expression. *Nature Methods*.
4. Love, Huber and Anders (2014). Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2. *Genome Biology*[cite: 11].
5. Ewels et al. (2016). MultiQC: summarize analysis results for multiple tools and samples in a single report. *Bioinformatics*.
6. Köster and Rahmann (2012). Snakemake—a scalable bioinformatics workflow engine. *Bioinformatics*.
7. Saccharomyces Genome Database (SGD): https://www.yeastgenome.org/