# lord-research-chemistry

Twenty-one agent skills for a chemistry project, on top of the 128-skill research pipeline: cheminformatics and property prediction, docking and molecular dynamics, NMR and mass-spectrometry processing, analytical method validation, and the bench automation around them.

It is for a medicinal or computational chemist, a drug-discovery team, or an analytical lab: hit finding, property prediction, docking, MD, NMR and MS processing, method validation, and the robots and notebooks that record it all. The path from a SMILES string to a validated assay runs through skills that are here, and the ones that are not are named below.

The twenty-one field skills are vendored from public repositories, unchanged, with their upstream commits in `CREDITS.md`. The 128 lifecycle skills are the shared pipeline at core commit `5d2103f` (5d2103f352596a5cafe91886802c20c6b7b75a2b).

## Start

```bash
git clone https://github.com/LORDOOLAA/lord-research-chemistry
cd lord-research-chemistry
python3 skills/capability-profile/scripts/profile.py --init        # writes capabilities.yaml
python3 skills/capability-profile/scripts/profile.py --interview   # the entry interview, eleven questions
python3 skills/capability-profile/scripts/profile.py --check       # blocks on anything unanswered
python3 skills/capability-profile/scripts/profile.py --route       # which journey, and how deep the study can go
```

Then follow the route it prints. If you already have a research question, ideation is skipped and you start at the prior-art check; if you only have an area, ideation runs first. The weeks to your deadline set the depth tier, and the tier caps how many experiments, baselines and ablations the plan may contain.

## What this area covers

- Molecules and properties: `rdkit`, `datamol`, `molfeat`, `medchem`, `pytdc`, `deepchem`, `torchdrug`.
- Structure and binding: `diffdock`, `molecular-dynamics`, `rowan`, `tamarind`.
- Spectroscopy and mass spec: `nmrglue`, `matchms`, `pyopenms`.
- Analytical validation: `analytical-method-validation`, with ICH Q2(R2)/Q14, ICH M10, USP and CLSI cited by designation.
- Wet-lab automation and records: `benchling-integration`, `labarchive-integration`, `opentrons-integration`, `pylabrobot`, `protocolsio-integration`, `ginkgo-cloud-lab`.
- Materials and alloy thermodynamics: not here. `pymatgen` and `pycalphad` are in the physics repository.

## Field skills in this repository (21)

| Skill | What it does |
|---|---|
| `analytical-method-validation` | Plans, executes, and documents validation, verification, and transfer of analytical procedures under the governing framework - ICH Q2(R2) and Q14, USP <1220>/<1225>/<1226>, ICH M10 bioanalytical, CLSI EP, or ISO/IEC 17025. |
| `benchling-integration` | Benchling Python SDK and REST API integration for registry entities, inventory, ELN entries, workflows, Benchling Apps, and Data Warehouse queries. |
| `datamol` | Pythonic wrapper around RDKit with simplified interface and sensible defaults. |
| `deepchem` | Builds molecular property prediction and MoleculeNet workflows with DeepChem, including SMILES featurization, scaffold or grouped holdouts, masked labels, graph models and explicit pretrained encoder transfer. |
| `diffdock` | Predicts protein-small-molecule binding poses with DiffDock and DiffDock-L from PDB or sequence plus SMILES/SDF/MOL2. |
| `ginkgo-cloud-lab` | Guides protocol selection, input preparation, pricing checks, and browser ordering on Ginkgo Bioworks Cloud Lab (cloud.ginkgo.bio). |
| `labarchive-integration` | Integrates with the official LabArchives ELN REST-like API and Inventory API v1. |
| `matchms` | Processes, cleans, compares, and searches tandem mass spectra with matchms. |
| `medchem` | Applies medicinal chemistry filters for compound triage, using drug-likeness rules (Lipinski, Veber, CNS), structural alert catalogs (PAINS, NIBR, ChEMBL), complexity metrics, and the medchem query language for library filtering. |
| `molecular-dynamics` | Runs and analyzes molecular dynamics simulations with OpenMM and MDAnalysis. |
| `molfeat` | Featurizes small molecules with Molfeat for QSAR/QSPR, chemical similarity, virtual screening, and molecular ML. |
| `nmrglue` | Processes calibrated one-dimensional complex NMR free-induction decays with nmrglue into phased spectra, peak candidates, and signed integration regions. |
| `opentrons-integration` | Authors, reviews, migrates, simulates, and troubleshoots official Opentrons Python Protocol API v2 protocols for Flex and OT-2 robots. |
| `protocolsio-integration` | Reads, validates, and safely exports protocols.io data with current official REST/MCP contracts, or creates non-executing mutation plans. |
| `pylabrobot` | Develops and reviews PyLabRobot lab-automation resources, liquid-handling plans, offline simulations, and supported-device integrations. |
| `pyopenms` | Processes mass spectrometry data with pyOpenMS. |
| `pytdc` | Provides Therapeutics Data Commons workflows through PyTDC for registry discovery, dataset access, task-aware splits, evaluator metrics, benchmark groups, and bounded molecular-oracle scoring. |
| `rdkit` | Cheminformatics toolkit for fine-grained molecular control. |
| `rowan` | Rowan is a cloud-native molecular modeling and medicinal-chemistry workflow platform with a Python API. |
| `tamarind` | Provides access to a collection of open-source molecular design and structural biology tools on the Tamarind Bio platform, via its REST API or MCP server — no local GPUs required. |
| `torchdrug` | Builds and troubleshoots TorchDrug 0.2.1 workflows for molecular graphs, property prediction, self-supervised pretraining, molecule generation, retrosynthesis, protein representation learning, and knowledge graph reasoning. |

## What this repository does not cover

- No materials, crystallography or alloy thermodynamics: `pymatgen` and `pycalphad` are in the physics repository.
- No dedicated retrosynthesis planner: retrosynthesis appears only inside `torchdrug` and `tamarind`.
- No process-chemistry scale-up or reaction-engineering model.
- No crystallographic structure solution (SHELX, Olex2).

## How this pipeline changes for this field

Chemistry changes the pipeline at the design and run stages. The unit of work is a molecule or a spectrum rather than a dataset, so `capability-profile` has to record which instruments and licences are actually available before a method is chosen, and `metric-choice` becomes a question of which assay and which acceptance criteria rather than which loss function. Contamination and batch effects replace leakage as the main threat, which is why `analytical-method-validation` and the core's `consistency-audit` sit close together. Where a model predicts a property, `data-leakage-audit` still applies, because scaffold splits leak in chemistry exactly as group splits do elsewhere.

The field layer is the broadest of the eleven after bio: twenty-one skills covering cheminformatics, structure prediction, spectroscopy and bench automation, with materials chemistry deliberately left to the physics repository.

## Licence and credits

MIT for the 21 skills written for the pipeline and for everything written for this repository (`LICENSE`, Copyright 2026 Adel Abbas). The vendored skills keep their own licences: MIT for all twenty-one field skills here, and MIT or Apache-2.0 across the lifecycle layer. Each is recorded with its upstream commit in `CREDITS.md` and `upstream.lock`, and every vendored folder carries `ORIGIN.md` and `LICENSE-UPSTREAM`. Nothing vendored has been modified.

Changes to this repository are listed in `CHANGELOG.md`.
