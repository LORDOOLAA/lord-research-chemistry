# lord-research-chemistry

The full research lifecycle plus the cheminformatics, molecular modelling and analytical chemistry skills a chemistry project runs on, from SMILES to a validated assay. 21 field skills sit on the same pipeline, checkers and review panel as every other area.

For a medicinal or computational chemist, a drug-discovery team, or an analytical lab: hit finding, property prediction, docking, MD, NMR and MS processing, method validation, and the automation that runs the bench.

This repository is self-contained: 21 field skills plus 128 lifecycle skills, all in `skills/`. It carries the shared pipeline at core commit `d67fd6b` (d67fd6b866dce621627515ed32f5d143d8ca2208).

## Start

```bash
git clone https://github.com/LORDOOLAA/lord-research-chemistry
cd lord-research-chemistry
python3 skills/capability-profile/scripts/profile.py --interview   # the entry interview, eleven questions
python3 skills/capability-profile/scripts/profile.py --check       # blocks on anything unanswered
python3 skills/capability-profile/scripts/profile.py --route       # which journey, and how deep the study can go
```

Then follow the route it prints. If you already have a research question, ideation is skipped and you start at the prior-art check; if you only have an area, ideation runs first. The weeks to your deadline set the depth tier, and the tier caps how many experiments, baselines and ablations the plan may contain.

## What this area covers

- Molecules and properties: `rdkit`, `datamol`, `molfeat`, `medchem`, `pytdc`, `deepchem`, `torchdrug`.
- Structure and binding: `diffdock`, `molecular-dynamics`, `rowan`, `tamarind`.
- Spectroscopy and mass spec: `nmrglue`, `matchms`, `pyopenms`.
- Analytical validation: `analytical-method-validation` (ICH Q2(R2)/Q14, ICH M10, USP and CLSI cited by designation).
- Wet-lab automation and records: `benchling-integration`, `labarchive-integration`, `opentrons-integration`, `pylabrobot`, `protocolsio-integration`, `ginkgo-cloud-lab`.

## Field skills in this repository (21)

| Skill | What it does |
|---|---|
| `rdkit` | Cheminformatics toolkit for fine-grained molecular control. |
| `datamol` | Pythonic wrapper around RDKit with simplified interface and sensible defaults. |
| `molfeat` | Featurizes small molecules with Molfeat for QSAR/QSPR, chemical similarity, virtual screening, and molecular ML. |
| `nmrglue` | Processes calibrated one-dimensional complex NMR free-induction decays with nmrglue into phased spectra, peak candidates, and signed integration regions. |
| `deepchem` | Builds molecular property prediction and MoleculeNet workflows with DeepChem, including SMILES featurization, scaffold or grouped holdouts, masked labels, graph models and explicit pretrained... |
| `torchdrug` | Builds and troubleshoots TorchDrug 0.2.1 workflows for molecular graphs, property prediction, self-supervised pretraining, molecule generation, retrosynthesis, protein representation learning, and... |
| `diffdock` | Predicts protein-small-molecule binding poses with DiffDock and DiffDock-L from PDB or sequence plus SMILES/SDF/MOL2. |
| `molecular-dynamics` | Runs and analyzes molecular dynamics simulations with OpenMM and MDAnalysis. |
| `rowan` | Rowan is a cloud-native molecular modeling and medicinal-chemistry workflow platform with a Python API. |
| `medchem` | Applies medicinal chemistry filters for compound triage, using drug-likeness rules (Lipinski, Veber, CNS), structural alert catalogs (PAINS, NIBR, ChEMBL), complexity metrics, and the medchem... |
| `pytdc` | Provides Therapeutics Data Commons workflows through PyTDC for registry discovery, dataset access, task-aware splits, evaluator metrics, benchmark groups, and bounded molecular-oracle scoring. |
| `tamarind` | Provides access to a collection of open-source molecular design and structural biology tools on the Tamarind Bio platform, via its REST API or MCP server — no local GPUs required. |
| `matchms` | Processes, cleans, compares, and searches tandem mass spectra with matchms. |
| `pyopenms` | Processes mass spectrometry data with pyOpenMS. |
| `analytical-method-validation` | Plans, executes, and documents validation, verification, and transfer of analytical procedures under the governing framework - ICH Q2(R2) and Q14, USP <1220>/<1225>/<1226>, ICH M10 bioanalytical,... |
| `benchling-integration` | Benchling Python SDK and REST API integration for registry entities, inventory, ELN entries, workflows, Benchling Apps, and Data Warehouse queries. |
| `labarchive-integration` | Integrates with the official LabArchives ELN REST-like API and Inventory API v1. |
| `opentrons-integration` | Authors, reviews, migrates, simulates, and troubleshoots official Opentrons Python Protocol API v2 protocols for Flex and OT-2 robots. |
| `pylabrobot` | Develops and reviews PyLabRobot lab-automation resources, liquid-handling plans, offline simulations, and supported-device integrations. |
| `protocolsio-integration` | Reads, validates, and safely exports protocols.io data with current official REST/MCP contracts, or creates non-executing mutation plans. |
| `ginkgo-cloud-lab` | Guides protocol selection, input preparation, pricing checks, and browser ordering on Ginkgo Bioworks Cloud Lab (cloud.ginkgo.bio). |

## What this repository does not cover

- No quantum chemistry (DFT, coupled cluster) and no electronic-structure package. `rowan` and `tamarind` are hosted services you call, not local theory.
- No materials, crystallography or alloy thermodynamics: `pymatgen` and `pycalphad` are in the physics repo.
- No process chemistry, scale-up or reaction engineering.
- `analytical-method-validation` prepares and checks evidence; it never certifies a method or replaces a qualified reviewer.

It also does not carry the upstream catalogue's cross-field extras: paper-search APIs, poster and slide templates, image generation, market research. The shared pipeline already does those jobs (`literature-research`, `paper-reader`, `latex-posters`, `scientific-slides`, `scientific-visualization`), so they are not duplicated here. The full list of what was left out and why is in `CREDITS.md`.

## Licence

MIT for the pipeline and for everything written for this repository (`LICENSE`, Copyright 2026 Adel Abbas). The vendored skills keep their own licences: MIT for the 21 field skills from `K-Dense-AI/scientific-agent-skills`, and MIT or Apache-2.0 for the lifecycle skills, each recorded in `CREDITS.md` and `upstream.lock`, with `ORIGIN.md` and `LICENSE-UPSTREAM` in every vendored folder. Nothing vendored has been modified.

Changes to this repository are listed in `CHANGELOG.md`.
