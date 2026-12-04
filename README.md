# CodeBERT Distillation for Multi-Source SATD Classification

This study compares a 12-layer CodeBERT Teacher with two six-layer Students: Cross-Entropy Only and Knowledge Distillation. It evaluates classification quality, the contribution of distillation, and inference cost.

- [`dataset/`](dataset/README.md): four raw CSVs from Li et al., covering code comments, commit messages, issue sections, and pull request sections.
- [`prisma/`](prisma/prisma-flow.svg): literature selection diagram, stage-by-stage TSV files, and bibliography.
- [`notebook/fold-method/`](notebook/fold-method/): stratified 10-fold cross-validation with text grouping.
- [`notebook/holdout-method/`](notebook/holdout-method/): project-based holdout targeting a 70/15/15 split, with AdamW and five epochs.
- [`notebook/result/`](notebook/result/): reserved for experiment results.
