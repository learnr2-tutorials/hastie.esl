# Project guide: hastie.esl

`hastie.esl` is a learnr2 tutorial package with one tutorial per chapter
of *The Elements of Statistical Learning: Data Mining, Inference, and
Prediction* (2nd edition, 2009; 12th printing, 2017) by Trevor Hastie,
Robert Tibshirani, and Jerome Friedman, covering supervised learning
foundations, subset selection and shrinkage (**glmnet**), linear
classification (**MASS**), splines and basis expansions (**splines**),
kernel smoothing, model assessment and cross-validation, bootstrap and
EM inference (**boot**), generalized additive models (**mgcv**), trees
(**rpart**) and MARS (**earth**), boosting (**xgboost**), neural
networks (**nnet**), support vector machines (**e1071**, **kernlab**),
prototype and nearest-neighbor methods (**class**, **FNN**),
unsupervised learning (**cluster**, **fastICA**), random forests
(**randomForest**), ensemble learning, undirected graphical models
(**igraph**), and $`p \gg N`$ high-dimensional problems.

## Read first: making-tutorials

The rules for every tutorial live in
**[learnr2-tutorials/making-tutorials](https://github.com/learnr2-tutorials/making-tutorials)**
(locally:
[`../making-tutorials/`](https://learnr2-tutorials.github.io/making-tutorials/)):
its
[guide](https://github.com/learnr2-tutorials/making-tutorials/blob/main/guide.md)
and [style
rules](https://github.com/learnr2-tutorials/making-tutorials/blob/main/style.md).
Read them first. They are the default wherever this file is silent.

## The source

**[*The Elements of Statistical Learning: Data Mining, Inference, and
Prediction*](https://hastie.su.domains/ElemStatLearn/)** (2nd edition,
2009; corrected 12th printing, January 2017; Springer) by Trevor Hastie,
Robert Tibshirani, and Jerome Friedman. The book has no public source
files; work from the free 12th-printing PDF on the book’s website, whose
PDF page numbers run `19` ahead of the book’s.

**License: All rights reserved (“Copyright in this book is held by
Springer Science+Business Media, LLC, who has agreed to allow us to keep
the book available on the web.”).**

**The guide’s *restate* rules apply** (§7, *The source’s license*).
Restate every chapter’s points in our own words and write original R
code and graphics rather than copying prose, code, or figures from the
book. There is no license acknowledgment sentence in Summary: the
Introduction’s first sentence names the chapter and links
`<https://hastie.su.domains/ElemStatLearn/>`, and the Summary repeats
that link in the past tense. Every tutorial is checked against the
chapter’s extracted PDF text with
`python3 tools/overlap.py <tutorial.qmd> <chapter.txt>`, which must
report `0 copied run(s) of 8+ words`.

Each chapter’s tutorial:

| \# | Directory | Chapter | Book pages | PDF pages |
|----|----|----|----|----|
| 1 | `introduction` | Chapter 1: Introduction | 1-8 | 20-27 |
| 2 | `supervised-learning` | Chapter 2: Overview of Supervised Learning | 9-42 | 28-61 |
| 3 | `linear-regression` | Chapter 3: Linear Methods for Regression | 43-100 | 62-119 |
| 4 | `linear-classification` | Chapter 4: Linear Methods for Classification | 101-138 | 120-157 |
| 5 | `basis-expansions` | Chapter 5: Basis Expansions and Regularization | 139-190 | 158-209 |
| 6 | `kernel-smoothing` | Chapter 6: Kernel Smoothing Methods | 191-218 | 210-237 |
| 7 | `model-assessment` | Chapter 7: Model Assessment and Selection | 219-260 | 238-279 |
| 8 | `model-inference` | Chapter 8: Model Inference and Averaging | 261-294 | 280-313 |
| 9 | `additive-models-trees` | Chapter 9: Additive Models, Trees, and Related Methods | 295-336 | 314-355 |
| 10 | `boosting-additive-trees` | Chapter 10: Boosting and Additive Trees | 337-388 | 356-407 |
| 11 | `neural-networks` | Chapter 11: Neural Networks | 389-416 | 408-435 |
| 12 | `support-vector-machines` | Chapter 12: Support Vector Machines and Flexible Discriminants | 417-458 | 436-477 |
| 13 | `nearest-neighbors` | Chapter 13: Prototype Methods and Nearest-Neighbors | 459-484 | 478-503 |
| 14 | `unsupervised-learning` | Chapter 14: Unsupervised Learning | 485-586 | 504-605 |
| 15 | `random-forests` | Chapter 15: Random Forests | 587-604 | 606-623 |
| 16 | `ensemble-learning` | Chapter 16: Ensemble Learning | 605-624 | 624-643 |
| 17 | `graphical-models` | Chapter 17: Undirected Graphical Models | 625-648 | 644-667 |
| 18 | `high-dimensional` | Chapter 18: High-Dimensional Problems | 649-698 | 668-717 |

## What this package sets

- **Package name:** `hastie.esl` takes lead author Trevor Hastie’s
  surname and the book’s universally used initials, `esl`, matching
  `james.islr`, `bishop.prml`, and `gelman.bda`.
- **Reference tutorial:** `inst/tutorials/introduction/`. Copy its
  patterns.
- **Data:** Every dataset comes from the official companion data archive
  at `<https://hastie.su.domains/ElemStatLearn/data.html>`, shipped
  whole and once in the first tutorial that uses it (`spam.csv` and
  `prostate.csv` in `introduction`; `mixture_train.csv` and
  `mixture_grid.csv` in `supervised-learning`; `vowel.csv` and
  `saheart.csv` in `linear-classification`; `phoneme.csv.gz` and
  `bone.csv` in `basis-expansions`; `galaxy.csv` in `kernel-smoothing`;
  `em_mixture.csv` and `laozone.csv` in `model-inference`;
  `zip_test.csv.gz` in `neural-networks`; `waveform.csv` in
  `support-vector-machines`; `countries.csv` and `nci.rds` in
  `unsupervised-learning`; `sachs.csv` in `graphical-models`; and
  `srbct.rds` in `high-dimensional`), documented in `data/README.txt`.
  Later tutorials download shared files from the home tutorial’s GitHub
  raw URL and copy them at render via
  `system.file(..., package = "hastie.esl")`. Where a chapter relies on
  a known-truth simulation (curse of dimensionality in Chapter 2,
  wrong-vs-right cross-validation in Chapter 7, the 10D chi-square
  sphere in Chapter 10, and bet-on-sparsity in Chapter 16), prompts and
  answer chunks share an explicit
  [`set.seed()`](https://rdrr.io/r/base/Random.html) so every tutorial
  renders in under 15 seconds with no `cache: true`.
- **Voice questions:** every tutorial has three
  (`allow_audio = TRUE, allow_text = FALSE, max_seconds = 45`), usually
  one after each topic’s finished plot and one on a recent knowledge
  drop. The Introduction tells students to open the tutorial in Chrome
  or Edge.
- **Help-page exercises:** Each of the first two tutorials (Chapters 1
  and 2) has exactly one help-page exercise (`?<function>`); Chapters 3
  to 18 have none.

## Departures from the guide

None.
