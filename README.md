

# group_23_project

## Project Contributors

| Student ID | Name | GitHub Username |
| --- | --- | --- |
| s263504 | António Eduardo Gaspar | antonioegaspar|
| s263496 | Ioannis Thymianidis | YiannisTh |
| s263737 | Santiago Makoszay Castañon | santiagomakoszay-stack |
| s263481 | Theodoros Desiniotis | teo752 |
| s252698 | Vigneswaran Sekar | vishwaa13 |

---

## [Project Title]

[summary of the project in a few sentences]

## Presentation
****we will put the link to the presentation here****

---

## Data Retrieval
The raw data files are excluded from this repository. The retrieval happens automatically by downloading the Series Matrix from NCBI GEO with 01_load.qmd. The packages `GEOquery` and `Biobase`are used for this purpose and internet connection is required for this step. 

Information about the data used and related links:
* **Source:** NCBI GEO
* **Accession ID:** `GSE114489`
* **Direct Link:** https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE114489
* **Original paper:** https://aacrjournals.org/cancerres/article/78/17/4971/657524/Altered-Cell-Cycle-Control-Inflammation-and

---

## AI Use Declaration

**Tools:** We used GitHub Copilot, Google Gemini and Claude during this project.

**Purpose:** We used those AI tools to understand the scientific literature, to debug errors when we ran into them, and to brainstorm which plots could be made from the data.

**Scope:** In the Describe (visualisation) part of the project, Copilot helped us understand what the different columns of the dataset mean, what a gene is, and what dysplasia is. It supported our understanding of the background and did not produce the final analysis for us. For cleaning it helped us to identify the specific package that is suitable to use for the mapping of probes to genes and also for troubleshooting.

**Verification:** We checked the generated answers against the actual data to see whether they made sense. We also checked whether each suggestion added value to our project before we used it.

**Impact:** Those AI tools helped us solve issues faster and move past problems when we were stuck. One example was running a teammate's code in our own RStudio, where some statements had been left out of the code even though it ran locally for them. This saved us time and let us spend more of it on the analysis itself.
