
<!-- README.md is generated from README.Rmd. Edit ONLY this file if you need to make a change in README.md. But, after you edit it, you run `rmarkdown::render("README.Rmd")` in order to create the new README.md, which is the thing which is actually used. -->

# The Elements of Statistical Learning Tutorials

<!-- badges: start -->

[![R build
status](https://github.com/learnr2-tutorials/hastie.esl/workflows/R-CMD-check/badge.svg)](https://github.com/learnr2-tutorials/hastie.esl/actions)
<!-- badges: end -->

Package website: <https://learnr2-tutorials.github.io/hastie.esl/>

## About this package

**hastie.esl** is a collection of tutorials, one per chapter,
accompanying [*The Elements of Statistical Learning: Data Mining,
Inference, and Prediction*](https://hastie.su.domains/ElemStatLearn/)
(2nd edition, 2009; 12th printing, 2017) by Trevor Hastie, Robert
Tibshirani, and Jerome Friedman. Students work through supervised
learning foundations, subset selection and shrinkage (**glmnet**),
linear and flexible discriminant classification (**MASS**), splines and
basis expansions (**splines**), kernel smoothing, cross-validation and
bootstrap inference (**boot**), generalized additive models (**mgcv**),
trees (**rpart**) and MARS (**earth**), gradient boosting (**xgboost**),
neural networks (**nnet**), support vector machines (**e1071**,
**kernlab**), nearest-neighbor and prototype methods (**class**,
**FNN**), unsupervised learning (**cluster**, **fastICA**), random
forests (**randomForest**), ensemble learning, undirected graphical
models (**igraph**), and $p \gg N$ high-dimensional inference in R,
using AI to build an analysis in their own Quarto document. Built with
**[learnr2](https://github.com/PPBDS/learnr2)**.

The book’s text is not openly licensed, so the tutorials restate its
ideas in their own words and copy no text, code, or figures from it. The
package is MIT licensed.

## Installation

``` r
remotes::install_github("learnr2-tutorials/hastie.esl", dependencies = TRUE)
```

## Suggested paths

Adapted from the structure and preface notes of [*The Elements of
Statistical Learning*](https://hastie.su.domains/ElemStatLearn/)
(including the second-edition preface recommendation to read Tutorials
10, 15, and 16 in sequence):

- **Core supervised learning and regularization:** Tutorials 1 through 4
  on supervised learning, linear regression, shrinkage, and linear
  classification, followed by Tutorials 7 and 8 on cross-validation,
  model selection, bootstrap inference, and bagging.
- **Nonparametric smoothing and additive models:** Tutorials 1 and 2 for
  foundations, Tutorials 5 and 6 on splines, reproducing kernels, and
  local polynomial smoothing, and Tutorial 9 on generalized additive
  models, CART trees, and MARS.
- **Tree ensembles and modern nonlinear learners:** Tutorials 1, 2, 7,
  and 9 for foundations, followed directly by Tutorials 10, 15, and 16
  on boosting, random forests, and ensemble learning (as recommended in
  the second-edition preface), alongside Tutorials 11 through 13 on
  neural networks, support vector machines, and
  prototype/nearest-neighbor classifiers.
- **Unsupervised, graphical, and high-dimensional learning:** Tutorials
  1 through 4 and 7 for foundations, followed by Tutorials 14, 17, and
  18 on clustering, PCA/ICA, sparse undirected graphical models, nearest
  shrunken centroids, and false discovery rates when $p \gg N$.

Note on shared data files: Tutorials 3, 7, and 16 download
`prostate.csv` shipped by Tutorial 1 (`introduction`); Tutorials 9, 10,
15, and 16 download `spam.csv` shipped by Tutorial 1 (`introduction`);
Tutorials 11, 12, and 13 download `mixture_train.csv` and
`mixture_grid.csv` shipped by Tutorial 2 (`supervised-learning`);
Tutorial 6 downloads `saheart.csv` and Tutorial 13 downloads `vowel.csv`
shipped by Tutorial 4 (`linear-classification`); Tutorial 9 downloads
`laozone.csv` shipped by Tutorial 8 (`model-inference`).

## Tutorials

``` r
learnr2::run_tutorial(name = "introduction",
                      package = "hastie.esl")
```

- *Introduction* (“introduction”). Chapter 1.
- *Overview of Supervised Learning* (“supervised-learning”). Chapter 2.
- *Linear Methods for Regression* (“linear-regression”). Chapter 3.
- *Linear Methods for Classification* (“linear-classification”). Chapter
  4.
- *Basis Expansions and Regularization* (“basis-expansions”). Chapter 5.
- *Kernel Smoothing Methods* (“kernel-smoothing”). Chapter 6.
- *Model Assessment and Selection* (“model-assessment”). Chapter 7.
- *Model Inference and Averaging* (“model-inference”). Chapter 8.
- *Additive Models, Trees, and Related Methods*
  (“additive-models-trees”). Chapter 9.
- *Boosting and Additive Trees* (“boosting-additive-trees”). Chapter 10.
- *Neural Networks* (“neural-networks”). Chapter 11.
- *Support Vector Machines and Flexible Discriminants*
  (“support-vector-machines”). Chapter 12.
- *Prototype Methods and Nearest-Neighbors* (“nearest-neighbors”).
  Chapter 13.
- *Unsupervised Learning* (“unsupervised-learning”). Chapter 14.
- *Random Forests* (“random-forests”). Chapter 15.
- *Ensemble Learning* (“ensemble-learning”). Chapter 16.
- *Undirected Graphical Models* (“graphical-models”). Chapter 17.
- *High-Dimensional Problems* (“high-dimensional”). Chapter 18.
