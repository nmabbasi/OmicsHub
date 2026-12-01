# The Omics Hub

Source code for [theomicshub.com](https://theomicshub.com/), a free 27-tutorial computational biology curriculum guiding life scientists from Linux HPC and reproducible workflows into R/Python single-cell multi-omics, spatial transcriptomics, and cancer genomics.

[![Website: Live](https://img.shields.io/badge/Website-theomicshub.com-0284c7.svg)](https://theomicshub.com/)
[![Tutorials: 27 Lessons](https://img.shields.io/badge/Tutorials-27%20Lessons-10b981.svg)](https://theomicshub.com/tutorials.html)
[![Stack: Vanilla HTML5 / CSS / JS](https://img.shields.io/badge/Stack-Vanilla%20Web-f59e0b.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## Curriculum Roadmap & Direct Links

- [Start Here Learning Roadmap](https://theomicshub.com/start-here.html)
- [Full 27-Tutorial Catalogue](https://theomicshub.com/tutorials.html)

### Foundations, Shell & Programming (8)

Core computing, Linux CLI, environments, Python, R, and statistics.

- [Introduction to Bioinformatics](https://theomicshub.com/tutorials/introduction-to-bioinformatics.html)
- [Computer and Data Fundamentals for Biologists](https://theomicshub.com/tutorials/computer-data-fundamentals.html)
- [Command-Line Navigation for Bioinformatics](https://theomicshub.com/tutorials/command-line-part1.html)
- [Command-Line Text Processing for Bioinformatics](https://theomicshub.com/tutorials/command-line-part2.html)
- [Micromamba Environments for Bioinformatics](https://theomicshub.com/tutorials/conda-mamba-part1.html)
- [Python Fundamentals for Bioinformatics](https://theomicshub.com/tutorials/python-fundamentals-bioinformatics.html)
- [R and Tidyverse Fundamentals](https://theomicshub.com/tutorials/r-tidyverse-fundamentals.html)
- [Statistics for Bioinformatics](https://theomicshub.com/tutorials/statistics-for-bioinformatics.html)

### HPC Clusters & Reproducible Pipelines (5)

SSH access, Slurm scheduling, troubleshooting, and Snakemake / Nextflow.

- [Connecting to HPC](https://theomicshub.com/tutorials/hpc-connection.html)
- [Basic Slurm Commands](https://theomicshub.com/tutorials/hpc-basic-commands.html)
- [Writing Slurm Job Scripts](https://theomicshub.com/tutorials/hpc-submission-part1.html)
- [HPC Troubleshooting and Support](https://theomicshub.com/tutorials/hpc-support.html)
- [Reproducible Workflows: Snakemake and Nextflow](https://theomicshub.com/tutorials/reproducible-workflows-snakemake-nextflow.html)

### Sequencing QC, Design, Visualization & WES (5)

FASTQ QC, experimental design, ggplot2/Seurat visuals, and variant calling.

- [Quality Control Fundamentals](https://theomicshub.com/tutorials/quality-control-fundamentals.html)
- [Experimental Design and Batch Effects](https://theomicshub.com/tutorials/experimental-design-batch-effects.html)
- [Data Visualization Fundamentals](https://theomicshub.com/tutorials/data-visualization-fundamentals.html)
- [Visualizing Single-Cell Data with R Packages](https://theomicshub.com/tutorials/advanced-visualization-packages.html)
- [Whole Exome Sequencing (WES): Variant Calling](https://theomicshub.com/tutorials/wes-variant-calling-pipeline.html)

### Single-Cell RNA-seq, Spatial & Multi-Omics (9)

End-to-end scRNA-seq, integration, annotation, pseudobulk DE, CNV, CITE-seq, and Visium.

- [scRNA-seq Basics](https://theomicshub.com/tutorials/scrna-seq-basics.html)
- [Single-Cell RNA-seq Downstream Analysis](https://theomicshub.com/tutorials/scrna-seq-downstream-analysis.html)
- [scRNA-seq Integration: Harmony, RPCA, and CCA](https://theomicshub.com/tutorials/scrna-seq-integration-strategies.html)
- [scRNA-seq Integration QC: LISI and Silhouette](https://theomicshub.com/tutorials/scrna-seq-quality-control.html)
- [Choosing and Checking Cell-Type Annotations](https://theomicshub.com/tutorials/cell-type-annotation-methods.html)
- [Pseudobulk Differential Expression for scRNA-seq](https://theomicshub.com/tutorials/transcriptomics-differential-expression.html)
- [Inferring Copy Number Variation (inferCNV)](https://theomicshub.com/tutorials/infercnv-copy-number-variation.html)
- [Multi-Omics: CITE-seq & WNN Integration](https://theomicshub.com/tutorials/cite-seq-wnn-multiomics.html)
- [Spatial Transcriptomics in R and Python: Visium](https://theomicshub.com/tutorials/spatial-transcriptomics-r-python.html)

---

## Architecture & Design Principles

Built as a fast static web application with semantic HTML5, responsive CSS (`style.css` + PurgeCSS-generated `home-page.min.css`), and lightweight modular client-side JavaScript (`script.js`, `tutorials.js`, `tutorial-code-groups.js`, `start-here-path.js`).

---

## Local Preview & Verification

```bash
# Clone and preview locally
git clone https://github.com/nmabbasi/OmicsHub.git
cd OmicsHub
python3 -m http.server 8000
```

Run the same automated checks executed by GitHub Actions (`.github/workflows/static.yml`):

```bash
npm run --prefix tools build:home-css
python3 tools/generate_legacy_redirects.py --check
python3 tools/generate_learning_paths.py --check
python3 tools/generate_catalogue_learning.py --check
python3 tools/generate_tutorial_ui.py --check
python3 tests/validate_tutorials.py
python3 -m unittest discover -s tests -v
node --test tests/*.js
```

---

## Directory Structure

```text
OmicsHub/
├── index.html              # Main landing page + complete 27-lesson index
├── start-here.html         # Curriculum roadmap and guided learning path
├── tutorials.html          # Interactive 27-tutorial catalogue and filters
├── tutorials/              # 27 full bioinformatics tutorial HTML pages
├── tools/                  # Homepage CSS builder and HTML/metadata generators
├── tests/                  # Python and Node automated verification suites
├── sitemap.xml             # XML sitemap (32 canonical URLs)
├── feed.xml                # Atom/RSS feed of site tutorials
└── .github/workflows/      # Automated GitHub Pages CI/CD pipeline
```

---

## Author & Contact

**Nasir Mahmood Abbasi, PhD**  
Computational Biologist & Bioinformatics Educator  
- Website: [theomicshub.com](https://theomicshub.com/)  
- ORCID: [0009-0005-0083-1984](https://orcid.org/0009-0005-0083-1984)  
- Email: [nmabbasi@gmail.com](mailto:nmabbasi@gmail.com)
