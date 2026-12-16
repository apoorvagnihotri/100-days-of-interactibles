# Causal Inference in Life-Science Models

## The Core Gap
- **Observational models** learn correlation: $P(Y \mid X)$ (e.g., genes A and B are co-expressed).
- **Biological experiments** ask about intervention: $P(Y \mid \text{do}(X))$ (what happens if we knock out gene A?).
- **Counterfactuals** ask: *what would this specific cell's state be if gene A had been perturbed instead?*

Most foundation models (`ESM`, `scGPT`, `Geneformer`) are pre-trained on **observational** data (natural sequences, cell atlases). They learn biological grammar, not necessarily causal mechanisms.

## How Causal Inference Fits Into Current Models
1. **Interventional Data (`Perturb-seq`)**
   - Pooled CRISPR screens + scRNA-seq measure actual cellular responses to `do(gene knockout)`.
2. **Causal Structure as Inductive Bias (`GEARS`)**
   - Combines deep learning with Gene Regulatory Networks (GRNs) / pathway graphs to predict unseen single and double perturbations.
3. **Foundation Models + Perturbation Fine-Tuning (`Virtual Cell`)**
   - Models like `Geneformer` and `scGPT` embed cell states into a latent space, then fine-tune on Perturb-seq to simulate interventions.
4. **Closed-Loop & Benchmarks**
   - Benchmarks like *Virtual Cell Challenge* and *Open Problems* test whether models actually beat simple baselines on unseen perturbations.

## Where Current Models Still Struggle
- **Out-of-distribution (OOD) transfer**: predicting a perturbation in a cell type never seen during training.
- **Spurious correlations**: noisy scRNA-seq data makes models memorize co-expression rather than causal direction.
- **Combinatorial effects**: epistasis when perturbing multiple genes or drug + gene pairs together.
