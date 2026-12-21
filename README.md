
# In Silico Analysis of NadC in Bordetella pertussis
> BSc Biotechnology course project (BT3170), Manipal University Jaipur, Dec 2024. Supervisor: Dr Sandeep Kumar Srivastava. Not published.

## Question
How conserved is NadC (quinolinate phosphoribosyltransferase), and which structural templates best match it?

## Workflow
NCBI WP_003814746 (301 aa) → BLASTp → Clustal Omega + MEGA 11 (Maximum Likelihood tree) → SWISS-MODEL templates → PyMOL alignment/RMSD

## Results
- 19 homologs retrieved, including human QPRT
- Top templates by identity: A0A484P5I1 (72.3%), 1x1o (50.9%), 7xgl/7xgm (48.9%), 1qpo (47.8%)
- RMSD vs A0A484P5I1 (Å): 1x1o 0.679, 1qpo 0.810, 7xgl 0.887, 7xgm 1.122

## Limitations
No model-quality scores (GMQE/QMEAN/Ramachandran); RMSD compares templates, it doesn't validate a model; human homologs mean inhibitor selectivity would matter.

## Next steps
Compare with an AlphaFold model, add quality checks, dock known inhibitors.
## Contribution
Individual project. Sequence retrieval, alignment, phylogeny, template comparison and write-up by me.
