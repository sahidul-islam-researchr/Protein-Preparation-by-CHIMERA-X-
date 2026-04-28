# Protein-Preparation-by-CHIMERA-X-
Protein Preparation & Virtual Screening

This repository contains the standardized computational workflow for protein preparation 
## Prerequisites
Ensure you have the following software installed:
- [UCSF ChimeraX](https://www.rbvi.ucsf.edu/chimerax/) (Protein Preparation)
- [PyRx](https://pyrx.sourceforge.io/) (Virtual Screening/Docking)
- [Discovery Studio Visualizer](https://www.3dsbiovia.com/) (Interaction Analysis)

## Methodology

### 1. Protein Preparation (ChimeraX)
Raw crystal structures often contain impurities. We process them to ensure reliable binding site analysis.

**One-line preparation command:**
```bash
delete solvent; delete ions; addh; addcharge; minimize nsteps 500
