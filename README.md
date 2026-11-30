# Do Predicted Free-State Ensembles of CsoS2 Sample the Bound Conformation of the [IV]TG Motifs?

A quantitative structural biology benchmark evaluating whether computational free-state ensembles of the intrinsically disordered carboxysome scaffold protein **CsoS2** pre-organize the bound backbone conformations of its conserved C-terminal `[IV]TG` contact hooks observed in cryo-EM structure **8B12**.

## Background & Research Question
CsoS2 is an intrinsically disordered protein (IDP) essential for α-carboxysome assembly and size regulation. In cryo-EM structure `8B12`, C-terminal fragments of CsoS2 bind to CsoS1A shell hexamers via conserved `[IV]TG` motifs (all five resolved motifs in `8B12` are `ITG`: I713, I724, I795, I806, and I848), forming conserved backbone and side-chain hydrogen bonds with shell residues Ala78, His79, and Ile80.

**Research Question:** I am curious how frequently predicted free-state conformational ensembles from the Protein Ensemble Database (PED) sample the bound-like local geometry of these `ITG` motifs, and how does this propensity vary between physics-based coarse-grained models and machine-learning ensemble generators?

## Methods
1. **Experimental Reference (`8B12`):** Extracted the bound C-terminal CsoS2 fragments (Chain X) and defined motif windows (`motif ± 3` residues, clipped to resolved fragment boundaries: 7 residues for motif 713; 9 residues for motifs 724, 795, and 806).
2. **Free-State PED Ensembles (`604–839` region, 100 models each):**
   - **ML / Conformer Generators:** `IDPForge` (`PED25955`), `AFX-IDPCG` (`PED13467`), `AFFLECTO-FRESA` (`PED14263`), `COCOEMU` (`PED26154`)
   - **Physics-Based Coarse-Grained Models:** `HyRes` (`PED07660`), `bAIes` (`PED10105`)
3. **Structural Observables:**
   - **Window Backbone Kabsch RMSD (`N, CA, C, O`):** Vectorized SVD Kabsch alignment comparing true motif windows against non-overlapping arbitrary same-length windows within each ensemble as an internal length-matched control.
   - **Joint Backbone Dihedrals (φ, ψ):** Evaluated simultaneous 3-residue `I-T-G` Ramachandran sampling within 35° of the bound `8B12` geometry.

## Findings
- **Minimal Pre-Organization Across Methods:** Across all six methods (600 total models), 9-residue motif windows exhibit median backbone RMSDs of **2.79–3.41 Å**, closely matching arbitrary same-length control windows (**3.08–3.43 Å**). Only **0–7%** of free-state models fall below `2.0 Å` for motifs 724, 795, and 806.
- **Method-Specific Local Differences:** `AFX-IDPCG` samples bound-like conformations more frequently at motif 713 (`median 2.37 Å` vs. `2.90 Å` control; `29% < 2.0 Å`, evaluated over its shorter 7-residue resolved window) and shifts toward lower RMSDs at motif 795 (`median 2.79 Å` vs. `3.33 Å` control), whereas `HyRes` modestly shifts median RMSDs downward across motifs 713, 724, and 795 (`2.58–3.01 Å` vs. `2.78–3.16 Å` control).
- **Ramachandran Bottleneck at Glycine (0–7% Joint Pre-Organization):** While `Ile` and `Thr` occupy standard extended β-strand basins in the bound `8B12` structure, the conserved `Gly` adopts a sharp positive-φ turn (`φ ≈ +89° to +134°`) that is rarely populated in free-state ensembles. Requiring all three residues (`I-T-G`) to simultaneously match their bound `(φ, ψ)` angles within 35° occurs in only **0–7%** of models across all four motifs and six methods, providing strong geometric evidence for a **shell-templated induced-fit** mechanism rather than pre-formed rigid hooks.

![Backbone Kabsch RMSD Distributions](results/rmsd_distributions.png)

![Ramachandran Sampling of ITG Motifs](results/itg_ramachandran.png)

## Repository Structure
- `CsoS2-free-state-ensembles.ipynb` — End-to-end structural parsing, symmetry contact verification, vectorized Kabsch RMSD, dihedral analysis, and visualization.
- `data/8B12.cif` — Reference cryo-EM structure.
- `data/ped/manifest.csv` — Metadata manifest for the six `604–839` PED ensembles (large `.pdb` files excluded via `.gitignore`).
- `results/` — Summary tables (`ped_methods_summary.csv`, `motif_itg_triad_dihedral_match.csv`) and figures (`rmsd_distributions.png`, `itg_ramachandran.png`).
- `notes.md` — Detailed project log, verified structural contacts, and methodological notes.

## Scope & Limitations
- **Unbound Ensemble Context:** Evaluated conformers represent isolated free-state ensembles without explicit CsoS1A shell interactions.
- **Finite Ensemble Size:** Each PED entry provides 100 deposited conformers, which limits statistical resolution for rare (`< 1%`) conformational states.
- **Sequence Coverage:** The `604–839` PED construct covers four of the five `8B12`-resolved `ITG` motifs (`I713`, `I724`, `I795`, `I806`) and excludes C-terminal motif `I848`, which is present only in full-length PED entries.
