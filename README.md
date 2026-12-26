![Math for Machine Learning](images/banner.svg)

<div align="center">

# Math for Machine Learning

![Lessons](https://img.shields.io/badge/lessons-67-1fc16b) ![Stages](https://img.shields.io/badge/stages-6-1fc16b) ![License](https://img.shields.io/badge/license-MIT-lightgrey)

</div>

This is a free roadmap for learning the math behind machine learning with interactive visuals and code instead of lectures. It has 67 lessons across six stages, from statistics and probability to information theory, in the order you are likely to need them.

Every lesson runs in the browser and has at least one visual you can control, so you can change a value and see what happens to the math. Most topics also link to free problems where you implement the idea in Python and check your code against tests.

![The roadmap](images/roadmap.svg)

## Table of Contents

- [Who this is for](#who-this-is-for)
- [How to learn ML math with interactive visuals and code](#how-to-learn-ml-math-with-interactive-visuals-and-code)
- [How to use this roadmap](#how-to-use-this-roadmap)
- [Stage 1: Statistics and Probability](#stage-1-statistics-and-probability)
- [Stage 2: Linear Algebra](#stage-2-linear-algebra)
- [Stage 3: Calculus](#stage-3-calculus)
- [Stage 4: Optimization](#stage-4-optimization)
- [Stage 5: Graph Theory](#stage-5-graph-theory)
- [Stage 6: Information Theory](#stage-6-information-theory)
- [What's next](#whats-next)

## Who this is for

This roadmap is for anyone who wants to understand why ML models work instead of only calling library functions.

- If you are a **student**, go through the stages in order and solve a problem wherever a topic links to one.
- If you are **preparing for interviews**, the statistics, linear algebra and optimization stages cover most of the math questions that come up.
- If you already **work in ML**, use the tables as a checklist and jump straight to the topics you have never implemented yourself.

You need basic Python and some high school algebra. You do not need a math degree, and you do not need to finish every stage before you start building models.

## How to learn ML math with interactive visuals and code

The best way to learn the math for machine learning without lectures is to take one concept at a time, change its inputs in an interactive visual until you can predict the result, and then write the same calculation in Python. The visual shows you what the formula does, and the code shows you whether you understood it.

These six lessons are good places to try it:

| Concept | What you change in the visual | What to code next |
| --- | --- | --- |
| [Dot product](https://www.tensortonic.com/ml-math/linear-algebra/dot-norm) | The length of two vectors and the angle between them | [Implement Dot Product](https://www.tensortonic.com/problems/dot-product) |
| [Determinant](https://www.tensortonic.com/ml-math/linear-algebra/determinants-inverses) | The four entries of a 2 by 2 matrix | [Matrix Inverse](https://www.tensortonic.com/problems/matrix-inverse) |
| [Gradient descent](https://www.tensortonic.com/ml-math/calculus/backpropagation) | The starting point and the learning rate | [Implement Gradient Descent for a 1D Quadratic](https://www.tensortonic.com/problems/gradient-descent-quadratic) |
| [Bayes' theorem](https://www.tensortonic.com/ml-math/probability/bayes-theorem) | The prior, the sensitivity and the false positive rate | [Gaussian Naive Bayes](https://www.tensortonic.com/problems/gaussian-naive-bayes) |
| [Central limit theorem](https://www.tensortonic.com/ml-math/statistics/central-limit-theorem) | The source distribution and the sample size | [Bootstrap Mean & Confidence Interval](https://www.tensortonic.com/problems/bootstrap-mean) |
| [Entropy](https://www.tensortonic.com/ml-math/information-theory/shannon-entropy) | The probability of heads in a coin flip | [Compute Entropy for a Node](https://www.tensortonic.com/problems/entropy-node) |

Other resources work well alongside this roadmap. Seeing Theory from Brown University has interactive visuals for probability and statistics, 3Blue1Brown explains linear algebra and calculus in animated videos, and the free textbook Mathematics for Machine Learning covers the same ground with full derivations.

## How to use this roadmap

Each stage builds on the ones before it. Calculus is written in the language of vectors and matrices, optimization needs gradients, and the later stages reuse all of it.

For each topic, open the lesson, work with its visual, and then solve one of the practice problems. If a problem feels too hard, the lesson usually shows the exact formula you need. Topics without a practice link are still worth reading because later topics build on them.

## Stage 1: Statistics and Probability

Models make predictions under uncertainty, and you need statistics to tell whether a result is real or noise. This stage starts with describing data, moves through probability and distributions, and ends with the tools used to test models and estimate their parameters.

| Topic | Interactive lesson | Practice |
| --- | --- | --- |
| Descriptive statistics | [What are descriptive statistics?](https://www.tensortonic.com/ml-math/statistics/basic-statistics) | [Mean, Median and Mode](https://www.tensortonic.com/problems/mean-median-mode), [Sample Variance & Standard Deviation](https://www.tensortonic.com/problems/sample-var-std) |
| Population and sample | [What is the difference between a population and a sample?](https://www.tensortonic.com/ml-math/statistics/population-sample) | [Stratified Train/Test Split](https://www.tensortonic.com/problems/stratified-split) |
| Random variables | [What is a random variable?](https://www.tensortonic.com/ml-math/probability/random-variables) | [Expected Value (Discrete Distribution)](https://www.tensortonic.com/problems/expected-value-discrete) |
| Conditional probability | [What is conditional probability?](https://www.tensortonic.com/ml-math/probability/conditional-probability) | [Bigram Probabilities (Add-1 Smoothing)](https://www.tensortonic.com/problems/bigram-probabilities) |
| Bayes' theorem | [What is Bayes' theorem?](https://www.tensortonic.com/ml-math/probability/bayes-theorem) | [Gaussian Naive Bayes](https://www.tensortonic.com/problems/gaussian-naive-bayes), [Naive Bayes Log-Likelihood (Bernoulli)](https://www.tensortonic.com/problems/naive-bayes-bernoulli) |
| Distributions | [PMF vs PDF vs CDF](https://www.tensortonic.com/ml-math/probability/distributions) | [Bernoulli Probability Mass Function & Moments](https://www.tensortonic.com/problems/bernoulli-pmf), [Binomial PMF and CDF](https://www.tensortonic.com/problems/binomial-pmf-cdf) |
| Joint and marginal probability | [Joint vs marginal vs conditional](https://www.tensortonic.com/ml-math/probability/joint-marginal) | [Chi-Square Test](https://www.tensortonic.com/problems/chi2-independence) |
| Covariance matrix | [What is a covariance matrix?](https://www.tensortonic.com/ml-math/probability/covariance-matrix) | [Compute Covariance Matrix](https://www.tensortonic.com/problems/covariance-matrix) |
| Correlation | [Correlation](https://www.tensortonic.com/ml-math/statistics/correlation) | [Compute Pearson Correlation Matrix](https://www.tensortonic.com/problems/pearson-correlation) |
| Sampling distributions | [What is a sampling distribution?](https://www.tensortonic.com/ml-math/statistics/sampling-distribution) | |
| Law of large numbers | [What is the law of large numbers?](https://www.tensortonic.com/ml-math/probability/lln) | |
| Chebyshev's inequality | [What does Chebyshev's inequality say?](https://www.tensortonic.com/ml-math/probability/chebyshev-inequality) | |
| Central limit theorem | [What is the CLT?](https://www.tensortonic.com/ml-math/statistics/central-limit-theorem) | |
| Confidence intervals | [What is a confidence interval?](https://www.tensortonic.com/ml-math/statistics/confidence-interval) | [Bootstrap Mean & Confidence Interval](https://www.tensortonic.com/problems/bootstrap-mean) |
| Resampling and the bootstrap | [What is resampling?](https://www.tensortonic.com/ml-math/statistics/resampling) | [Bootstrap Mean & Confidence Interval](https://www.tensortonic.com/problems/bootstrap-mean) |
| Hypothesis testing and p-values | [What is hypothesis testing?](https://www.tensortonic.com/ml-math/statistics/hypothesis-testing), [What is a p-value?](https://www.tensortonic.com/ml-math/statistics/p-value) | [A/B Test on Conversion Rates](https://www.tensortonic.com/problems/ab-test-conversion-rates) |
| One-sample t-test | [What is a one-sample t-test?](https://www.tensortonic.com/ml-math/statistics/t-test) | [One-Sample t-Test](https://www.tensortonic.com/problems/t-test-one-sample) |
| Type 1 and type 2 errors | [What is the difference between a type 1 and type 2 error?](https://www.tensortonic.com/ml-math/statistics/type-one-vs-two) | [Compute Confusion Matrix with Normalization](https://www.tensortonic.com/problems/confusion-matrix-norm) |
| ANOVA | [What is ANOVA?](https://www.tensortonic.com/ml-math/statistics/anova) | |
| A/B testing | [A/B testing](https://www.tensortonic.com/ml-math/statistics/ab-testing) | [A/B Test on Conversion Rates](https://www.tensortonic.com/problems/ab-test-conversion-rates) |
| Maximum likelihood estimation | [What is MLE?](https://www.tensortonic.com/ml-math/statistics/maximum-likelihood-estimation) | [Gaussian Naive Bayes](https://www.tensortonic.com/problems/gaussian-naive-bayes) |
| Bayesian vs frequentist | [Bayesian vs frequentist](https://www.tensortonic.com/ml-math/statistics/bayesian-frequentist) | |
| Monte Carlo methods | [What are Monte Carlo methods?](https://www.tensortonic.com/ml-math/probability/monte-carlo) | [Monte Carlo Policy Evaluation](https://www.tensortonic.com/problems/mc-policy-evaluation) |
| Markov chains | [What is a Markov chain?](https://www.tensortonic.com/ml-math/probability/markov-chains) | [Bigram Probabilities (Add-1 Smoothing)](https://www.tensortonic.com/problems/bigram-probabilities), [Value Iteration: One Bellman Update](https://www.tensortonic.com/problems/value-iteration-step) |

## Stage 2: Linear Algebra

Data, model weights and activations are all vectors and matrices, so almost every line of ML code is linear algebra. Focus on what each operation does geometrically. You will rarely compute a decomposition by hand, but you will need to know which one to reach for.

| Topic | Interactive lesson | Practice |
| --- | --- | --- |
| Dot product and norms | [What is the dot product?](https://www.tensortonic.com/ml-math/linear-algebra/dot-norm) | [Implement Dot Product](https://www.tensortonic.com/problems/dot-product), [Implement Cosine Similarity](https://www.tensortonic.com/problems/cosine-similarity), [Compute 3D Vector Norm](https://www.tensortonic.com/problems/vector-norm-3d) |
| Matrix multiplication | [How matmul works](https://www.tensortonic.com/ml-math/linear-algebra/matrix-multiplication) | [Linear Layer Forward Pass](https://www.tensortonic.com/problems/linear-layer-forward), [Matrix Transpose](https://www.tensortonic.com/problems/matrix-transpose) |
| Determinants and inverses | [What the determinant tells you](https://www.tensortonic.com/ml-math/linear-algebra/determinants-inverses) | [Matrix Inverse](https://www.tensortonic.com/problems/matrix-inverse) |
| Orthogonality | [What does orthogonal mean?](https://www.tensortonic.com/ml-math/linear-algebra/orthogonality) | |
| Projections and least squares | [What is least squares?](https://www.tensortonic.com/ml-math/linear-algebra/projections-least-squares) | [Linear Regression Closed Form](https://www.tensortonic.com/problems/linear-regression-closed-form) |
| LU and QR decomposition | [What are LU and QR?](https://www.tensortonic.com/ml-math/linear-algebra/lu-qr-decomposition) | |
| Eigenvalues and eigenvectors | [What are eigenvalues?](https://www.tensortonic.com/ml-math/linear-algebra/eigenvalue-eigenvector) | [Calculate Eigenvalues of a Matrix](https://www.tensortonic.com/problems/eigenvalues) |
| Positive definite matrices | [What is positive definite?](https://www.tensortonic.com/ml-math/linear-algebra/positive-definite) | |
| SVD | [What is SVD?](https://www.tensortonic.com/ml-math/linear-algebra/svd) | |
| PCA | [What is PCA?](https://www.tensortonic.com/ml-math/linear-algebra/pca) | [PCA Projection onto Principal Components](https://www.tensortonic.com/problems/pca-projection) |
| Matrix calculus | [What is matrix calculus?](https://www.tensortonic.com/ml-math/linear-algebra/matrix-calculus) | [Apply Local Vector-Jacobian Rules](https://www.tensortonic.com/problems/autograd-l05-local-vjp-rules) |

## Stage 3: Calculus

Training a model means changing its weights to lower a loss, and derivatives tell you which way to change them. The chain rule is the one idea to understand deeply, because backpropagation is the chain rule applied to a whole network.

| Topic | Interactive lesson | Practice |
| --- | --- | --- |
| Limits and continuity | [What is a limit?](https://www.tensortonic.com/ml-math/calculus/limits-continuity) | [Finite Difference Derivative in Python](https://www.tensortonic.com/problems/autograd-l01-finite-difference-derivative) |
| Partial derivatives and gradients | [What is a partial derivative?](https://www.tensortonic.com/ml-math/calculus/partial-derivatives) | [Measure Scalar Expression Partials](https://www.tensortonic.com/problems/autograd-l01-scalar-expression-partials), [Apply a Gradient-Descent Step](https://www.tensortonic.com/problems/autograd-l01-gradient-descent-step) |
| Chain rule | [What is the chain rule?](https://www.tensortonic.com/ml-math/calculus/chain-rule) | [Backpropagate Through a Scalar Neuron](https://www.tensortonic.com/problems/autograd-l04-neuron-backward), [Check a Product-Chain Gradient](https://www.tensortonic.com/problems/autograd-l01-gradient-check-product-chain) |
| Vector fields and directional derivatives | [Vector fields](https://www.tensortonic.com/ml-math/calculus/vector-fields) | |
| Jacobian and Hessian | [Jacobian vs Hessian](https://www.tensortonic.com/ml-math/calculus/jacobian-hessian) | [Apply Local Vector-Jacobian Rules](https://www.tensortonic.com/problems/autograd-l05-local-vjp-rules) |
| Taylor series | [What is a Taylor series?](https://www.tensortonic.com/ml-math/calculus/taylor-series) | |
| Minima and saddle points | [Minimum vs saddle](https://www.tensortonic.com/ml-math/calculus/local-vs-saddle) | |
| Integration and AUC | [How AUC is calculated](https://www.tensortonic.com/ml-math/calculus/integration-auc) | [Compute ROC Curve from Scores](https://www.tensortonic.com/problems/roc-curve), [Compute AUC (Area Under ROC)](https://www.tensortonic.com/problems/auc) |
| Backpropagation | [How backpropagation works](https://www.tensortonic.com/ml-math/calculus/backpropagation) | [Run Reverse-Mode Autodiff](https://www.tensortonic.com/problems/autograd-l05-reverse-mode-autodiff), [Accumulate Shared-Path Gradients](https://www.tensortonic.com/problems/autograd-l06-shared-path-gradient-accumulation) |

## Stage 4: Optimization

Optimization is where the earlier stages come together. Gradients from calculus, matrices from linear algebra and losses from statistics combine into the update rules that train every model, and most of the practical tricks of training live here.

| Topic | Interactive lesson | Practice |
| --- | --- | --- |
| Gradient descent and convexity | [Convex optimization](https://www.tensortonic.com/ml-math/optimization/convex-optimization) | [Implement Gradient Descent for a 1D Quadratic](https://www.tensortonic.com/problems/gradient-descent-quadratic) |
| Loss landscapes | [What is a loss landscape?](https://www.tensortonic.com/ml-math/optimization/loss-landscapes) | |
| Batch, mini-batch and SGD | [Batch vs mini-batch vs SGD](https://www.tensortonic.com/ml-math/optimization/sgd-variants) | [Batch Shuffling & Mini-Batch Generator](https://www.tensortonic.com/problems/batch-generator), [Apply One Full SGD Training Step](https://www.tensortonic.com/problems/autograd-l08-sgd-training-step), [Cosine Annealing LR Scheduler](https://www.tensortonic.com/problems/cosine-annealing-lr) |
| Momentum | [Momentum vs Nesterov](https://www.tensortonic.com/ml-math/optimization/momentum-nesterov) | [Implement Nesterov Momentum (NAG)](https://www.tensortonic.com/problems/nesterov-momentum) |
| Adaptive learning rates | [Adam vs RMSprop vs AdaGrad](https://www.tensortonic.com/ml-math/optimization/adaptive-rates) | [AdaGrad Optimizer](https://www.tensortonic.com/problems/adagrad-optimizer), [RMSProp Optimizer (Single Update Step)](https://www.tensortonic.com/problems/rmsprop-optimizer), [Implement Adam Optimizer Step](https://www.tensortonic.com/problems/adam-optimizer) |
| Newton's method | [How Newton's method works](https://www.tensortonic.com/ml-math/optimization/newtons-method) | [L-BFGS Two-Loop Recursion](https://www.tensortonic.com/problems/lbfgs-two-loop) |
| Regularization | [L1 vs L2](https://www.tensortonic.com/ml-math/optimization/regularization) | [Ridge Regression: Closed-Form Solution](https://www.tensortonic.com/problems/ridge-regression) |
| Lagrange multipliers | [What are Lagrange multipliers?](https://www.tensortonic.com/ml-math/optimization/lagrange-multipliers) | |
| Batch normalization | [What is batch norm?](https://www.tensortonic.com/ml-math/optimization/batch-normalization) | [Batch Normalization (Forward)](https://www.tensortonic.com/problems/batch-normalization) |

## Stage 5: Graph Theory

Graphs describe how things connect, from users and items in a recommender to atoms in a molecule. They also describe computation itself, since every autograd library records a model as a graph and walks it backwards to compute gradients.

| Topic | Interactive lesson | Practice |
| --- | --- | --- |
| Graph representations | [Matrix vs list](https://www.tensortonic.com/ml-math/graph-theory/graph-representations) | |
| Computational graphs | [What is a computational graph?](https://www.tensortonic.com/ml-math/graph-theory/computational-graphs) | [Build a Scalar Expression Graph](https://www.tensortonic.com/problems/autograd-l02-build-expression-graph), [Topologically Sort a Computation DAG](https://www.tensortonic.com/problems/autograd-l05-topological-sort) |
| Random walks | [What is a random walk?](https://www.tensortonic.com/ml-math/graph-theory/random-walks) | |
| Spectral graph theory | [What is spectral graph theory?](https://www.tensortonic.com/ml-math/graph-theory/spectral-graph) | [K-Means Assignment Step](https://www.tensortonic.com/problems/k-means-assignment), [K-Means Centroid Update](https://www.tensortonic.com/problems/k-means-centroid-update) |
| Message passing | [What is message passing in GNNs?](https://www.tensortonic.com/ml-math/graph-theory/message-passing) | |
| Graph neural networks | [What is a GNN?](https://www.tensortonic.com/ml-math/graph-theory/gnn-intro) | |

## Stage 6: Information Theory

Information theory explains the losses used to train classifiers and language models. Cross-entropy, KL divergence and perplexity all come from the same idea of measuring how surprised a model is by the data.

| Topic | Interactive lesson | Practice |
| --- | --- | --- |
| Entropy | [What is Shannon entropy?](https://www.tensortonic.com/ml-math/information-theory/shannon-entropy) | [Compute Entropy for a Node](https://www.tensortonic.com/problems/entropy-node) |
| Cross-entropy | [What is cross-entropy?](https://www.tensortonic.com/ml-math/information-theory/cross-entropy) | [Implement Cross-Entropy Loss](https://www.tensortonic.com/problems/cross-entropy-loss) |
| KL divergence | [What is KL divergence?](https://www.tensortonic.com/ml-math/information-theory/kl-divergence) | [Implement KL Divergence](https://www.tensortonic.com/problems/kl-divergence) |
| Jensen-Shannon divergence | [Jensen-Shannon divergence](https://www.tensortonic.com/ml-math/information-theory/jensen-shannon) | |
| Mutual information | [What is mutual information?](https://www.tensortonic.com/ml-math/information-theory/mutual-information) | |
| Information gain | [What is information gain?](https://www.tensortonic.com/ml-math/information-theory/information-gain) | [Compute Information Gain for a Split](https://www.tensortonic.com/problems/information-gain), [Decision Tree Best Split](https://www.tensortonic.com/problems/decision-tree-split) |
| Perplexity | [What is perplexity?](https://www.tensortonic.com/ml-math/information-theory/perplexity) | [Perplexity Computation](https://www.tensortonic.com/problems/perplexity-computation) |

## What's next

Once the math feels familiar, the next step is to use it to build models. The [problem list](https://www.tensortonic.com/problems) has problems that go from a single loss function up to full training loops, and the [ML Math](https://www.tensortonic.com/ml-math) page has every lesson above in one place.

For a written overview of how much math you need and in what order, read the [What Maths Do You Need for Machine Learning?](https://www.tensortonic.com/guides/maths-for-machine-learning) guide. The [ML Math Formula Sheet](https://www.tensortonic.com/guides/ml-math-formula-sheet) collects the statistics, linear algebra and calculus formulas from these stages on one page, and the [linear algebra guide](https://www.tensortonic.com/guides/learn-linear-algebra-for-machine-learning) shows how to learn Stage 2 through code if your math is shaky.

Stage 1 is also the subject of the [Statistics Interview Questions](https://www.tensortonic.com/guides/statistics-interview-questions) guide, which covers the probability and statistics questions asked in machine learning and data science interviews.

To see where this math shows up in interviews, the [Machine Learning Interview Questions](https://www.tensortonic.com/guides/machine-learning-interview-questions) guide covers the core theory questions, and the [NumPy Interview Questions](https://www.tensortonic.com/guides/numpy-interview-questions) guide covers the array and linear algebra questions that test the same ideas in code.

## License

MIT
