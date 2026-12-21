# In Silico Analysis of NadC in *Bordetella pertussis*

> **Individual BSc Biotechnology course project**, Manipal University Jaipur, December 2024. Not peer-reviewed or published.

## Question
How conserved is NadC (nicotinate-nucleotide pyrophosphorylase / quinolinate phosphoribosyltransferase), a NAD biosynthesis enzyme of the whooping-cough pathogen, and which structural templates match it best?

## Workflow
NCBI protein **WP_003814746** (301 aa) → **BLASTp** → **Clustal Omega** and **MEGA 11** (alignment, Maximum Likelihood tree) → **SWISS-MODEL** templates → **PyMOL** superposition and RMSD.

## Key results
- BLASTp returned **19 homologs**, mostly bacterial NadC/QPRT structures, plus eukaryotic homologs including **human QPRT (~39% identity)**.
- Top templates and RMSD against reference model A0A484P5I1:

| Template | Identity | RMSD (Å) |
|---|---|---|
| A0A484P5I1 (reference) | 72.33% | – |
| 1x1o.1.D | 50.92% | 0.679 |
| 1qpo.3.A | 47.81% | 0.810 |
| 7xgl.1.A | 48.91% | 0.887 |
| 7xgm.1.A | 48.91% | 1.122 |

## Limitations
RMSD compares templates with the reference model and does not validate a model of NadC. No GMQE/QMEAN/Ramachandran metrics were reported, the tree has no bootstrap values, and the presence of human homologs means inhibitor design would need selectivity.

## Next steps
Build and quality-check SWISS-MODEL and AlphaFold models, add bootstrap support, map conserved residues in PyMOL, and dock substrates or known QPRT inhibitors.

## Contact
Ojas Bathla · [LinkedIn](https://www.linkedin.com/in/ojas-bathla)
