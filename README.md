[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24605937.svg)](https://doi.org/10.5281/zenodo.24605937)

# Protein–ligand molecular dynamics on Google Colab

Molecular dynamics notebooks for protein–ligand systems using **OpenMM** with **AMBER** force fields,
run entirely on a free Google Colab GPU session, plus a project application to a PFAS–protein system.

> **Attribution.** Both notebooks are built on **Making-it-rain** by Pablo R. Arantes, Marcelo D.
> Polêto, Conrado Pedebos and Rodrigo Ligabue-Braun
> ([github.com/pablo-arantes/making-it-rain](https://github.com/pablo-arantes/making-it-rain)).
> If you use them, cite the original work:
>
> Arantes P. R., Polêto M. D., Pedebos C., Ligabue-Braun R.
> *Making it Rain: Cloud-Based Molecular Simulations for Everyone.*
> **J. Chem. Inf. Model.** 2021, 61(10), 4852–4856. [doi:10.1021/acs.jcim.1c00998](https://doi.org/10.1021/acs.jcim.1c00998)
>
> `protein_ligand.ipynb` is the upstream protein–ligand notebook with minor environment fixes.
> `PFAS_Project_Protein_ligand.ipynb` is that notebook applied to a PFAS-binding study — the
> project-specific work in this repository.

## Notebooks

| Notebook | Purpose | Open |
| --- | --- | --- |
| `protein_ligand.ipynb` | General protein–ligand MD: topology, solvation, equilibration, production | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MazenSherif4/MD_simulations1/blob/main/protein_ligand.ipynb) |
| `PFAS_Project_Protein_ligand.ipynb` | The same protocol applied to a PFAS–protein system | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MazenSherif4/MD_simulations1/blob/main/PFAS_Project_Protein_ligand.ipynb) |

## Simulation protocol

| Stage | Settings |
| --- | --- |
| Protein force field | AMBER ff19SB (ff14SB selectable) |
| Ligand force field | GAFF2, parameterised with AmberTools |
| Water model | TIP3P |
| Equilibration | NPT, restrained, to equilibrate temperature and pressure while preserving the experimental conformation |
| Production | NPT, trajectory written for analysis |
| Analysis | PyTraj and MDAnalysis; ProLIF/LigPlot interaction fingerprints |

## Requirements

A Colab GPU runtime (`Runtime → Change runtime type → GPU`) and a Google Drive folder for inputs and
trajectories — Colab does not persist files between sessions, so Drive is mounted and used as the
working directory. Inputs are a protein PDB and a correctly protonated ligand; **ligand protonation
state is the most common source of bad parameterisation** and should be checked before running.

## Reporting results

A production run is only meaningful alongside its convergence evidence: RMSD and RMSF traces, radius of
gyration, and the persistence of key contacts across the trajectory. Report the simulation length,
replicate count and random seeds with any result taken from these notebooks.

## Licence

See `LICENSE`. The upstream Making-it-rain notebooks remain under their original licence and are
credited above.
