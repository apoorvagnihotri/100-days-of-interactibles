# Open Life-Science Models Map

A quick map of open-weights / open-source biological foundation models by modality.

| Model | Modality | What it does | Openness |
| :--- | :--- | :--- | :--- |
| **ESM-2** | Protein sequence | Embeddings, variant effect, structure features | Open weights (MIT) |
| **ESM3 / ESMC** | Protein (seq + struct + func) | Multimodal protein generation & representation | Partial (1.4B/7B non-commercial; 98B closed) |
| **Boltz-1 / Boltz-2** | Biomolecular complexes | Protein + DNA/RNA/ligand co-folding + binding affinity | Open source & weights (MIT) |
| **OpenFold / OpenFold3** | Protein / complexes | Reproducible, trainable AlphaFold-style co-folding | Open source & weights (Apache 2.0) |
| **Evo / Evo 2** | DNA / whole genomes | Nucleotide-scale generation & mutation effect | Open weights & code |
| **Geneformer** | Single-cell RNA | Gene network inference & perturbation prediction | Open weights |
| **scGPT** | Single-cell multi-omics | Cell annotation, batch integration, perturbation | Open weights |

## Key Axes to Compare When Trying Them
- **Scale of biology**: nucleotide (`Evo`) → amino acid (`ESM`) → 3D complex (`Boltz`, `OpenFold`) → cell state (`Geneformer`, `scGPT`).
- **Representation vs. generation**: encoder embeddings (`ESM-2`, `ESMC`) vs. generative design (`ESM3`, `Evo 2`) vs. structure/interaction (`Boltz-2`).
- **Practicality**: check license (MIT/Apache vs. non-commercial) and VRAM footprint before fine-tuning.

<!-- Add any specific models from your earlier search here -->
