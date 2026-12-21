# GenAI Evidence Hub

The GenAI Evidence Hub is a structured literature review of recent research into using Generative AI in automated scoring, item generation, and formative feedback. For more information about the study, see the pre-registration at https://doi.org/10.17605/OSF.IO/AR3YG.

This repository houses the project's public deliverables: protocol documents, coding materials, coded datasets, research tools, and reports.

- **Project website:** https://www.learningdatainsights.com/our-projects/genai-evidence-hub
- **Pre-registration (OSF):** https://doi.org/10.17605/OSF.IO/AR3YG
- **Repository DOI:** https://doi.org/10.5281/zenodo.24168291
- **Conducted by:** Learning Data Insights (LDI)

## Start here

| If you want to... | Go to |
|---|---|
| Understand how the study was conducted, start to finish | [`docs/`](docs/) |
| See which papers were included and why | [`docs/`](docs/) and [`data/`](data/) |
| Learn how papers were coded | [`docs/`](docs/) |
| Use or adapt our coding sheet templates | [`docs/`](docs/) |
| Explore or reuse the coded dataset | [`data/`](data/) |
| Use our paper screening and inter-rater reliability tools | [`apps/`](apps/) |
| Read findings and practical guidance | [`reports/`](reports/) |

## Document map

| Folder | Contents | Status |
|---|---|---|
| [`docs/`](docs/) | Study workflow, selection criteria, paper flow diagram, training manual, codebook definitions, coding sheet templates, and changelogs; links to the OSF pre-registration | Partially published; codebook definitions and paper flow diagram forthcoming |
| [`data/`](data/) | Coded datasets (paper level and research-question level), data dictionary and field lists, and the screening record of all identified papers | Partially published; paper-level coding available, others forthcoming |
| [`apps/`](apps/) | triageQ (LLM paper selection tool) and the IRR Calculator, with white papers | Published; IRR Calculator white paper forthcoming |
| [`reports/`](reports/) | Practitioner report, IRAISE short paper, and the overall synthesis report | Partially published; synthesis report forthcoming |

## Repository structure

```
genai-evidence-hub/
├── README.md
├── LICENSE                 # CC BY 4.0
├── CITATION.cff            # Enables GitHub's "Cite this repository"
├── docs/
├── data/
│   └── coding-sheet/
├── apps/
└── reports/
```

## Scope

The review covers research on generative AI in three areas of educational assessment:

1. **Automated scoring**
2. **Item generation**
3. **Formative feedback**

Research date window: papers published after 2020 and written in January 2023 or later. Full eligibility criteria are in [`docs/`](docs/) and the OSF pre-registration.

## Versioning

Version numbers apply only to the **coding sheet** (see [`data/`](data/)). Other documents are not versioned individually; refer to each document's date and front matter.

## Related resources

- [Evidence Hub Repository](https://aievidencehub.org)
- [Zotero library](https://www.zotero.org/groups/5536035/genai_evidence_hub_working_group/collections/MXYUPWKC/collection)
- [IRR Calculator](https://learning-data-insights.github.io/genai-irr-calculator/)
- [triageQ](https://triageq.ld-insights.com)

## How to cite

If you use this repository or its data, please cite:

Whitmer, J., Andres, A., Kurimchak, M., Beiting-Parrish, M., Wong, A., Li, W., Choi, H., Steadman, C., White, A., & Nasiar, N. (2026). *GenAI Evidence Hub for Assessment* (Version 1.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24168291

Machine-readable citation metadata is in `CITATION.cff`, which GitHub uses for its "Cite this repository" option.

## Author Contributions
 
Contributions follow the [CRediT (Contributor Roles Taxonomy)](https://credit.niso.org/).
 
| Author | CRediT roles |
|---|---|
| [John Whitmer](https://orcid.org/0000-0002-3622-9822) | Conceptualization, Supervision, Project Administration, Funding Acquisition, Investigation, Data Curation, Writing – Review & Editing |
| [Alexis Andres](https://orcid.org/0000-0001-7509-1574) | Methodology, Software, Data Curation, Formal Analysis, Investigation, Visualization, Writing – Original Draft, Writing – Review & Editing, Supervision |
| [Melanie Kurimchak](https://orcid.org/0009-0003-9000-299X) | Project Administration, Resources, Formal Analysis, Visualization, Methodology, Writing – Original Draft, Writing – Review & Editing |
| [Magdalen Beiting-Parrish](https://orcid.org/0000-0002-3998-8672) | Methodology, Investigation, Data Curation, Validation, Supervision, Writing – Original Draft |
| [Aaron Wong](https://orcid.org/0000-0001-5611-3213) | Investigation, Data Curation, Methodology, Validation, Supervision |
| [Warren Li](https://orcid.org/0000-0003-3120-7728) | Investigation, Data Curation, Validation |
| [Heeryung Choi](https://orcid.org/0000-0001-8955-8905) | Investigation, Data Curation, Validation |
| [Christopher Steadman](https://orcid.org/0009-0003-8506-9049) | Investigation, Data Curation, Validation |
| [Alexander White](https://orcid.org/0009-0004-1505-2193) | Investigation, Data Curation, Validation |
| [Nidhi Nasiar](https://orcid.org/0009-0006-7063-5433) | Investigation, Data Curation, Validation |

## License

Unless otherwise noted, materials in this repository are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

## Contact

https://www.learningdatainsights.com/contact-us
