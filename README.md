# AI Jam Japan Demo

Demonstration of Claude's life sciences capabilities for single-cell RNA-seq analysis and exploratory data analysis. These demos can be run in either **Claude Code** (CLI) or **Claude.ai** (web).

## Overview

This project showcases two analysis workflows:
1. **Single-Cell RNA QC** - Automated quality control on scRNA-seq data
2. **Diabetes EDA** - Exploratory data analysis on tabular clinical data

## Data

| File | Description |
|------|-------------|
| `data/pbmc_10k.h5ad` | 10,000 cell PBMC dataset in AnnData format ([download instructions](https://vsn-pipelines-examples.readthedocs.io/en/latest/PBMC10k.html#prepare-10x-input-data)) |
| `data/diabetes_data_raw.csv` | 442 patient diabetes regression dataset |

> **Note:** The PBMC dataset is not included in this repo due to size. Download from 10x Genomics and convert to h5ad format, or use scanpy's built-in datasets.

---

## Run in Claude Code

Claude Code is a CLI tool that brings Claude into your terminal with access to your local files, MCP servers, and Skills.

### What are MCPs and Skills?

**MCP (Model Context Protocol)** servers extend Claude Code with specialized tools and data access:
- **PubMed** - Search biomedical literature and research articles
- **BioRender** - Create scientific illustrations
- **Synapse.org** - Access data management platforms
- **10x Genomics Cloud** - Retrieve genomics analysis data

**[Skills](https://code.claude.com/docs/en/skills)** are modular capabilities that extend Claude's functionality. Each skill contains instructions that Claude reads when relevant to your task. Unlike slash commands which require explicit invocation, skills are "model-invoked"—Claude autonomously decides when to use them based on your request and the skill's description.

### Setup

1. Install the life-sciences marketplace:
   ```bash
   claude mcp add-from-marketplace life-sciences
   ```

2. Install the single-cell RNA QC skill:
   ```bash
   claude skill add life-sciences/single-cell-rna-qc
   ```

### Demo 1: Single-Cell RNA QC

The **Single-Cell RNA-seq QC Skill** provides automated quality control using MAD-based filtering and comprehensive visualizations.

**Prompt:**
```
Perform comprehensive quality control on this single-cell RNA-seq dataset.
Filter out low-quality cells using MAD-based thresholds, identify doublets,
and generate QC visualizations showing distributions of genes per cell,
counts per cell, and mitochondrial content.
```

**What the skill does:**
1. **MAD-based filtering** - Uses median absolute deviation to identify outlier cells
2. **Doublet detection** - Identifies and flags potential doublets
3. **QC visualizations** - Generates plots for genes/cell, counts/cell, and mitochondrial %
4. **Filtering recommendations** - Suggests thresholds for removing low-quality cells

### Demo 2: Diabetes EDA

**Prompt:**
```
Using the attached diabetes dataset, plot the data to help me explore
the features and generate hypotheses.
```

---

## Run in Claude.ai

You can run the same analyses in [Claude.ai](https://claude.ai) by uploading the data files directly. Skills are also available for Pro, Max, Team, and Enterprise users.

### Installing Skills (Optional)

Skills are available for Pro, Max, Team, and Enterprise plans. To install the single-cell RNA QC skill:

**Step 1: Download the skill from GitHub**

1. Go to the [Life Sciences Marketplace](https://github.com/anthropics/life-sciences)
2. Navigate to the skill folder (e.g., `skills/single-cell-rna-qc`)
3. Download the folder and create a ZIP file containing:
   ```
   single-cell-rna-qc/
   └── SKILL.md
   ```
   > **Important:** The ZIP must contain a folder with `SKILL.md` inside—not just the file directly.

**Step 2: Upload to Claude.ai**

1. Go to [claude.ai](https://claude.ai) and open **Settings > Capabilities**
2. Ensure **Code execution and file creation** is enabled
3. Scroll to **Skills** and click **Upload skill**
4. Select your ZIP file
5. Toggle the skill **ON** in the skills list to activate it

Once activated, Claude will automatically invoke the skill when you ask relevant questions.

> **Note:** Skills are optional. Even without them, Claude can analyze your data using its built-in analysis tool.

### Demo 1: Single-Cell RNA QC

1. Go to [claude.ai](https://claude.ai)
2. Upload `data/pbmc_10k.h5ad` using the attachment button
3. Use this prompt:

```
Perform comprehensive quality control on this single-cell RNA-seq dataset.
Filter out low-quality cells using MAD-based thresholds, identify doublets,
and generate QC visualizations showing distributions of genes per cell,
counts per cell, and mitochondrial content.
```

Claude will use its analysis tool to run Python code, inspect the data, and generate QC plots.

### Demo 2: Diabetes EDA

1. Go to [claude.ai](https://claude.ai)
2. Upload `data/diabetes_data_raw.csv` using the attachment button
3. Use this prompt:

```
Using the attached diabetes dataset, plot the data to help me explore
the features and generate hypotheses.
```

Claude will generate visualizations to help identify:
- Feature distributions and outliers
- Correlations between predictors
- Relationships with disease progression
- Potential predictive factors

### About the Diabetes Dataset

The [scikit-learn diabetes dataset](https://scikit-learn.org/stable/datasets/toy_dataset.html#diabetes-dataset) contains baseline measurements from 442 diabetes patients.

| Feature | Description |
|---------|-------------|
| Age | Age in years |
| Sex | Sex of patient |
| BMI | Body mass index |
| BP | Average blood pressure |
| S1 | Total serum cholesterol |
| S2 | Low-density lipoproteins (LDL) |
| S3 | High-density lipoproteins (HDL) |
| S4 | Total cholesterol / HDL ratio |
| S5 | Log of serum triglycerides |
| S6 | Blood sugar level |

**Target:** Quantitative measure of disease progression one year after baseline.

## Resources

- [Life Sciences Marketplace](https://github.com/anthropics/life-sciences)
- [Claude Code Documentation](https://docs.anthropic.com/claude-code)
- [Skills Documentation](https://code.claude.com/docs/en/skills)
