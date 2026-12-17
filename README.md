# CGSB Track A: Yeast RNA-seq Pipeline (WT vs. Δsnf2)

Snakemake workflow for **Track A (RNA-seq differential expression in yeast)** analyzing 6 Wild Type vs. 6 Δsnf2 *Saccharomyces cerevisiae* samples (ENA `PRJEB5348`, Ensembl R64-1-1 transcriptome) using `fastp`, Salmon (`salmon_index`, `tx2gene`, `salmon_quant`), DESeq2, and MultiQC.

---

## How to Run

### 1. Activate the environment and Run
Activate the `cgsb` Conda environment (Snakemake ≥ 8, Graphviz, and PyYAML):
```bash
conda activate cgsb
cd /cgsb_project/rnaseq
snakemake -n
sbatch run_snakemake.sbatch

### 2. Run with custom parameters (`my_params.yaml`)
Do **not** edit `config.yaml`. Put only changed parameters in `my_params.yaml` (first lfc_threshold: 0.5, second kmer: 25), then dry-run and submit:
```bash
# Reproducibility probe (dry run)
snakemake -n --configfile my_params.yaml

# Submit the run
sbatch run_snakemake.sbatch my_params.yaml
```

---

## AI Use

In accordance with the assignment's academic integrity guidelines, AI assistance was used as declared below:

- **Tool used:** Google Gemini.
- **How it was used:** Guidance on Git initialization, `.gitignore` rules, and staging/committing files; troubleshooting errors; and drafting/refining `REPORT.md` and `README.md` based on own interpretations.

All Snakemake rules, cluster runs, parameter outputs, and reported numbers were executed, checked, and verified by me on the cluster.

