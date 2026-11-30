## Project Contributors

| Student ID | Name | GitHub Username |
| --- | --- | --- |
| s263504 | António Eduardo Gaspar | antonioegaspar|
| s263496 | Ioannis Thymianidis | YiannisTh |
| s263737 | Santiago Makoszay Castañon | santiagomakoszay-stack |
| s263481 | Theodoros Desiniotis | teo752 |
| s252698 | Vigneswaran Sekar | vishwaa13 |

---

## Baseline gene expression and later bronchial dysplasia (GSE114489)

Bronchial dysplasia is a pre-cancerous change in the airway lining that can
persist, progress or heal. Using the public dataset from Merrick et al.
(2018), we ask whether gene expression in a baseline biopsy differs between
sites that are dysplastic and sites that are non-dysplastic at follow-up
(32 vs 31 biopsies), and how much of that difference remains after
accounting for how abnormal the tissue already looked. We fit one linear
model per gene (19,998 genes), with and without adjustment for the baseline
histological grade, and compare our results with the original paper.

## Presentation

[View the presentation](https://raw.githack.com/rforbiodatascience26/group_23_project/main/doc/presentation.html)
(`doc/presentation.html`, rendered from `doc/presentation.qmd`)

## How to run the project

Render `R/00_all.qmd`. It renders `01_load` to `06_analysis_2` in order,
saves each report in `results/`, and then renders the presentation. The
Bioconductor packages `GEOquery`, `Biobase` and
`hugene10sttranscriptcluster.db` must be installed with
`BiocManager::install()`.

---

## Data Retrieval
The raw data files are excluded from this repository. The retrieval happens automatically by downloading the Series Matrix from NCBI GEO with 01_load.qmd. The packages `GEOquery` and `Biobase`are used for this purpose and internet connection is required for this step. 

Information about the data used and related links:
* **Source:** NCBI GEO
* **Accession ID:** `GSE114489`
* **Direct Link:** https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE114489
* **Original paper:** https://aacrjournals.org/cancerres/article/78/17/4971/657524/Altered-Cell-Cycle-Control-Inflammation-and

---

## Declaration of AI Use

We used generative AI tools during the project. After discussing it with
our teaching assistant, we also used AI to help draft parts of the code.
All AI-assisted code was run, checked and edited by us, and we reviewed the
code together so that every group member can explain it.

**Tools**

- Claude (Anthropic; Claude Opus models), including Claude Code
- ChatGPT (OpenAI)
- GitHub Copilot
- Google Gemini

**Purpose**

- Understanding the paper and the background biology (dysplasia, genes,
  microarrays)
- Planning the project structure and checking it against the course FAQ
  and project description
- Debugging R, Quarto and Git problems
- Drafting code, plots, slides and text that we then reviewed and edited

**Scope**

| Part of the project | How AI was used |
|:--|:--|
| `01_load`, `02_meta_clean`, `02_expression_clean` | Copilot: choosing the probe-to-gene annotation package; troubleshooting |
| `03_augment`, `04_describe` | Claude Code: drafting the age-group column and exploratory plots |
| `05_analysis_1`, `06_analysis_2`, `00_all` | Claude: drafting the per-gene model pipeline (`nest()`, `map()`, `lm()`, `tidy()`), the result plots and the run-all document; tested on test data before running on the real data |
| `doc/presentation.qmd` | ChatGPT: first template of the Quarto slides; Claude: results and discussion slides and speaker notes |
| README and Git | Copilot and Claude: wording and Git troubleshooting |

The scientific choices (outcome definition, adjusting for baseline grade,
averaging probes per gene, comparison with the paper) were decided by the
group; AI was used to explore and explain the options.

**Verification**

- Every script was run on the real data and the outputs were checked
  against known facts (63 biopsies, 32 vs 31 per outcome group, all 63
  groups reconstructed correctly, 19,998 genes).
- Key results were compared with the paper (direction of PLK1, DSG3 and
  JUP).
- Code was checked against the course rules: tidyverse only, no loops,
  lines of at most 80 characters, numbers in the presentation read from
  files.
- AI suggestions that were wrong were corrected, for example factor levels
  lost when saving to `.tsv` and invalid YAML copied from formatted text.

**Impact**

AI tools made setup, debugging and drafting faster, which left more time
for the analysis and its interpretation. The structure of the analysis
code and parts of the presentation were shaped by AI drafts, but every
result was checked and interpreted by the group. Some AI suggestions
introduced errors that we only caught by testing, which is why all
AI-assisted work was verified before use.
