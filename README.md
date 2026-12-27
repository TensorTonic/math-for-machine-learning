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
| [Dot product](https://www.tensortonic.com/ml-math/linear-algebra/dot-norm?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | The length of two vectors and the angle between them | [Implement Dot Product](https://www.tensortonic.com/problems/dot-product?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| [Determinant](https://www.tensortonic.com/ml-math/linear-algebra/determinants-inverses?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | The four entries of a 2 by 2 matrix | [Matrix Inverse](https://www.tensortonic.com/problems/matrix-inverse?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| [Gradient descent](https://www.tensortonic.com/ml-math/calculus/backpropagation?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | The starting point and the learning rate | [Implement Gradient Descent for a 1D Quadratic](https://www.tensortonic.com/problems/gradient-descent-quadratic?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| [Bayes' theorem](https://www.tensortonic.com/ml-math/probability/bayes-theorem?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | The prior, the sensitivity and the false positive rate | [Gaussian Naive Bayes](https://www.tensortonic.com/problems/gaussian-naive-bayes?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| [Central limit theorem](https://www.tensortonic.com/ml-math/statistics/central-limit-theorem?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | The source distribution and the sample size | [Bootstrap Mean & Confidence Interval](https://www.tensortonic.com/problems/bootstrap-mean?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| [Entropy](https://www.tensortonic.com/ml-math/information-theory/shannon-entropy?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | The probability of heads in a coin flip | [Compute Entropy for a Node](https://www.tensortonic.com/problems/entropy-node?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |

Other resources work well alongside this roadmap. Seeing Theory from Brown University has interactive visuals for probability and statistics, 3Blue1Brown explains linear algebra and calculus in animated videos, and the free textbook Mathematics for Machine Learning covers the same ground with full derivations.

## How to use this roadmap

Each stage builds on the ones before it. Calculus is written in the language of vectors and matrices, optimization needs gradients, and the later stages reuse all of it.

For each topic, open the lesson, work with its visual, and then solve one of the practice problems. If a problem feels too hard, the lesson usually shows the exact formula you need. Topics without a practice link are still worth reading because later topics build on them.

## Stage 1: Statistics and Probability

Models make predictions under uncertainty, and you need statistics to tell whether a result is real or noise. This stage starts with describing data, moves through probability and distributions, and ends with the tools used to test models and estimate their parameters.

| Topic | Interactive lesson | Practice |
| --- | --- | --- |
| Descriptive statistics | [What are descriptive statistics?](https://www.tensortonic.com/ml-math/statistics/basic-statistics?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Mean, Median and Mode](https://www.tensortonic.com/problems/mean-median-mode?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning), [Sample Variance & Standard Deviation](https://www.tensortonic.com/problems/sample-var-std?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Population and sample | [What is the difference between a population and a sample?](https://www.tensortonic.com/ml-math/statistics/population-sample?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Stratified Train/Test Split](https://www.tensortonic.com/problems/stratified-split?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Random variables | [What is a random variable?](https://www.tensortonic.com/ml-math/probability/random-variables?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Expected Value (Discrete Distribution)](https://www.tensortonic.com/problems/expected-value-discrete?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Conditional probability | [What is conditional probability?](https://www.tensortonic.com/ml-math/probability/conditional-probability?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Bigram Probabilities (Add-1 Smoothing)](https://www.tensortonic.com/problems/bigram-probabilities?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Bayes' theorem | [What is Bayes' theorem?](https://www.tensortonic.com/ml-math/probability/bayes-theorem?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Gaussian Naive Bayes](https://www.tensortonic.com/problems/gaussian-naive-bayes?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning), [Naive Bayes Log-Likelihood (Bernoulli)](https://www.tensortonic.com/problems/naive-bayes-bernoulli?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Distributions | [PMF vs PDF vs CDF](https://www.tensortonic.com/ml-math/probability/distributions?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Bernoulli Probability Mass Function & Moments](https://www.tensortonic.com/problems/bernoulli-pmf?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning), [Binomial PMF and CDF](https://www.tensortonic.com/problems/binomial-pmf-cdf?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Joint and marginal probability | [Joint vs marginal vs conditional](https://www.tensortonic.com/ml-math/probability/joint-marginal?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Chi-Square Test](https://www.tensortonic.com/problems/chi2-independence?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Covariance matrix | [What is a covariance matrix?](https://www.tensortonic.com/ml-math/probability/covariance-matrix?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Compute Covariance Matrix](https://www.tensortonic.com/problems/covariance-matrix?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Correlation | [Correlation](https://www.tensortonic.com/ml-math/statistics/correlation?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Compute Pearson Correlation Matrix](https://www.tensortonic.com/problems/pearson-correlation?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Sampling distributions | [What is a sampling distribution?](https://www.tensortonic.com/ml-math/statistics/sampling-distribution?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | |
| Law of large numbers | [What is the law of large numbers?](https://www.tensortonic.com/ml-math/probability/lln?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | |
| Chebyshev's inequality | [What does Chebyshev's inequality say?](https://www.tensortonic.com/ml-math/probability/chebyshev-inequality?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | |
| Central limit theorem | [What is the CLT?](https://www.tensortonic.com/ml-math/statistics/central-limit-theorem?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | |
| Confidence intervals | [What is a confidence interval?](https://www.tensortonic.com/ml-math/statistics/confidence-interval?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Bootstrap Mean & Confidence Interval](https://www.tensortonic.com/problems/bootstrap-mean?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Resampling and the bootstrap | [What is resampling?](https://www.tensortonic.com/ml-math/statistics/resampling?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Bootstrap Mean & Confidence Interval](https://www.tensortonic.com/problems/bootstrap-mean?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Hypothesis testing and p-values | [What is hypothesis testing?](https://www.tensortonic.com/ml-math/statistics/hypothesis-testing?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning), [What is a p-value?](https://www.tensortonic.com/ml-math/statistics/p-value?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [A/B Test on Conversion Rates](https://www.tensortonic.com/problems/ab-test-conversion-rates?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| One-sample t-test | [What is a one-sample t-test?](https://www.tensortonic.com/ml-math/statistics/t-test?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [One-Sample t-Test](https://www.tensortonic.com/problems/t-test-one-sample?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Type 1 and type 2 errors | [What is the difference between a type 1 and type 2 error?](https://www.tensortonic.com/ml-math/statistics/type-one-vs-two?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Compute Confusion Matrix with Normalization](https://www.tensortonic.com/problems/confusion-matrix-norm?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| ANOVA | [What is ANOVA?](https://www.tensortonic.com/ml-math/statistics/anova?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | |
| A/B testing | [A/B testing](https://www.tensortonic.com/ml-math/statistics/ab-testing?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [A/B Test on Conversion Rates](https://www.tensortonic.com/problems/ab-test-conversion-rates?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Maximum likelihood estimation | [What is MLE?](https://www.tensortonic.com/ml-math/statistics/maximum-likelihood-estimation?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Gaussian Naive Bayes](https://www.tensortonic.com/problems/gaussian-naive-bayes?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Bayesian vs frequentist | [Bayesian vs frequentist](https://www.tensortonic.com/ml-math/statistics/bayesian-frequentist?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | |
| Monte Carlo methods | [What are Monte Carlo methods?](https://www.tensortonic.com/ml-math/probability/monte-carlo?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Monte Carlo Policy Evaluation](https://www.tensortonic.com/problems/mc-policy-evaluation?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Markov chains | [What is a Markov chain?](https://www.tensortonic.com/ml-math/probability/markov-chains?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Bigram Probabilities (Add-1 Smoothing)](https://www.tensortonic.com/problems/bigram-probabilities?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning), [Value Iteration: One Bellman Update](https://www.tensortonic.com/problems/value-iteration-step?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |

## Stage 2: Linear Algebra

Data, model weights and activations are all vectors and matrices, so almost every line of ML code is linear algebra. Focus on what each operation does geometrically. You will rarely compute a decomposition by hand, but you will need to know which one to reach for.

| Topic | Interactive lesson | Practice |
| --- | --- | --- |
| Dot product and norms | [What is the dot product?](https://www.tensortonic.com/ml-math/linear-algebra/dot-norm?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Implement Dot Product](https://www.tensortonic.com/problems/dot-product?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning), [Implement Cosine Similarity](https://www.tensortonic.com/problems/cosine-similarity?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning), [Compute 3D Vector Norm](https://www.tensortonic.com/problems/vector-norm-3d?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Matrix multiplication | [How matmul works](https://www.tensortonic.com/ml-math/linear-algebra/matrix-multiplication?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Linear Layer Forward Pass](https://www.tensortonic.com/problems/linear-layer-forward?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning), [Matrix Transpose](https://www.tensortonic.com/problems/matrix-transpose?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Determinants and inverses | [What the determinant tells you](https://www.tensortonic.com/ml-math/linear-algebra/determinants-inverses?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Matrix Inverse](https://www.tensortonic.com/problems/matrix-inverse?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Orthogonality | [What does orthogonal mean?](https://www.tensortonic.com/ml-math/linear-algebra/orthogonality?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | |
| Projections and least squares | [What is least squares?](https://www.tensortonic.com/ml-math/linear-algebra/projections-least-squares?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Linear Regression Closed Form](https://www.tensortonic.com/problems/linear-regression-closed-form?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| LU and QR decomposition | [What are LU and QR?](https://www.tensortonic.com/ml-math/linear-algebra/lu-qr-decomposition?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | |
| Eigenvalues and eigenvectors | [What are eigenvalues?](https://www.tensortonic.com/ml-math/linear-algebra/eigenvalue-eigenvector?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Calculate Eigenvalues of a Matrix](https://www.tensortonic.com/problems/eigenvalues?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Positive definite matrices | [What is positive definite?](https://www.tensortonic.com/ml-math/linear-algebra/positive-definite?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | |
| SVD | [What is SVD?](https://www.tensortonic.com/ml-math/linear-algebra/svd?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | |
| PCA | [What is PCA?](https://www.tensortonic.com/ml-math/linear-algebra/pca?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [PCA Projection onto Principal Components](https://www.tensortonic.com/problems/pca-projection?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Matrix calculus | [What is matrix calculus?](https://www.tensortonic.com/ml-math/linear-algebra/matrix-calculus?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Apply Local Vector-Jacobian Rules](https://www.tensortonic.com/problems/autograd-l05-local-vjp-rules?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |

## Stage 3: Calculus

Training a model means changing its weights to lower a loss, and derivatives tell you which way to change them. The chain rule is the one idea to understand deeply, because backpropagation is the chain rule applied to a whole network.

| Topic | Interactive lesson | Practice |
| --- | --- | --- |
| Limits and continuity | [What is a limit?](https://www.tensortonic.com/ml-math/calculus/limits-continuity?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Finite Difference Derivative in Python](https://www.tensortonic.com/problems/autograd-l01-finite-difference-derivative?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Partial derivatives and gradients | [What is a partial derivative?](https://www.tensortonic.com/ml-math/calculus/partial-derivatives?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Measure Scalar Expression Partials](https://www.tensortonic.com/problems/autograd-l01-scalar-expression-partials?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning), [Apply a Gradient-Descent Step](https://www.tensortonic.com/problems/autograd-l01-gradient-descent-step?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Chain rule | [What is the chain rule?](https://www.tensortonic.com/ml-math/calculus/chain-rule?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Backpropagate Through a Scalar Neuron](https://www.tensortonic.com/problems/autograd-l04-neuron-backward?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning), [Check a Product-Chain Gradient](https://www.tensortonic.com/problems/autograd-l01-gradient-check-product-chain?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Vector fields and directional derivatives | [Vector fields](https://www.tensortonic.com/ml-math/calculus/vector-fields?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | |
| Jacobian and Hessian | [Jacobian vs Hessian](https://www.tensortonic.com/ml-math/calculus/jacobian-hessian?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Apply Local Vector-Jacobian Rules](https://www.tensortonic.com/problems/autograd-l05-local-vjp-rules?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Taylor series | [What is a Taylor series?](https://www.tensortonic.com/ml-math/calculus/taylor-series?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | |
| Minima and saddle points | [Minimum vs saddle](https://www.tensortonic.com/ml-math/calculus/local-vs-saddle?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | |
| Integration and AUC | [How AUC is calculated](https://www.tensortonic.com/ml-math/calculus/integration-auc?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Compute ROC Curve from Scores](https://www.tensortonic.com/problems/roc-curve?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning), [Compute AUC (Area Under ROC)](https://www.tensortonic.com/problems/auc?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Backpropagation | [How backpropagation works](https://www.tensortonic.com/ml-math/calculus/backpropagation?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Run Reverse-Mode Autodiff](https://www.tensortonic.com/problems/autograd-l05-reverse-mode-autodiff?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning), [Accumulate Shared-Path Gradients](https://www.tensortonic.com/problems/autograd-l06-shared-path-gradient-accumulation?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |

## Stage 4: Optimization

Optimization is where the earlier stages come together. Gradients from calculus, matrices from linear algebra and losses from statistics combine into the update rules that train every model, and most of the practical tricks of training live here.

| Topic | Interactive lesson | Practice |
| --- | --- | --- |
| Gradient descent and convexity | [Convex optimization](https://www.tensortonic.com/ml-math/optimization/convex-optimization?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Implement Gradient Descent for a 1D Quadratic](https://www.tensortonic.com/problems/gradient-descent-quadratic?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Loss landscapes | [What is a loss landscape?](https://www.tensortonic.com/ml-math/optimization/loss-landscapes?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | |
| Batch, mini-batch and SGD | [Batch vs mini-batch vs SGD](https://www.tensortonic.com/ml-math/optimization/sgd-variants?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Batch Shuffling & Mini-Batch Generator](https://www.tensortonic.com/problems/batch-generator?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning), [Apply One Full SGD Training Step](https://www.tensortonic.com/problems/autograd-l08-sgd-training-step?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning), [Cosine Annealing LR Scheduler](https://www.tensortonic.com/problems/cosine-annealing-lr?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Momentum | [Momentum vs Nesterov](https://www.tensortonic.com/ml-math/optimization/momentum-nesterov?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Implement Nesterov Momentum (NAG)](https://www.tensortonic.com/problems/nesterov-momentum?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Adaptive learning rates | [Adam vs RMSprop vs AdaGrad](https://www.tensortonic.com/ml-math/optimization/adaptive-rates?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [AdaGrad Optimizer](https://www.tensortonic.com/problems/adagrad-optimizer?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning), [RMSProp Optimizer (Single Update Step)](https://www.tensortonic.com/problems/rmsprop-optimizer?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning), [Implement Adam Optimizer Step](https://www.tensortonic.com/problems/adam-optimizer?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Newton's method | [How Newton's method works](https://www.tensortonic.com/ml-math/optimization/newtons-method?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [L-BFGS Two-Loop Recursion](https://www.tensortonic.com/problems/lbfgs-two-loop?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Regularization | [L1 vs L2](https://www.tensortonic.com/ml-math/optimization/regularization?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Ridge Regression: Closed-Form Solution](https://www.tensortonic.com/problems/ridge-regression?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Lagrange multipliers | [What are Lagrange multipliers?](https://www.tensortonic.com/ml-math/optimization/lagrange-multipliers?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | |
| Batch normalization | [What is batch norm?](https://www.tensortonic.com/ml-math/optimization/batch-normalization?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Batch Normalization (Forward)](https://www.tensortonic.com/problems/batch-normalization?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |

## Stage 5: Graph Theory

Graphs describe how things connect, from users and items in a recommender to atoms in a molecule. They also describe computation itself, since every autograd library records a model as a graph and walks it backwards to compute gradients.

| Topic | Interactive lesson | Practice |
| --- | --- | --- |
| Graph representations | [Matrix vs list](https://www.tensortonic.com/ml-math/graph-theory/graph-representations?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | |
| Computational graphs | [What is a computational graph?](https://www.tensortonic.com/ml-math/graph-theory/computational-graphs?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Build a Scalar Expression Graph](https://www.tensortonic.com/problems/autograd-l02-build-expression-graph?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning), [Topologically Sort a Computation DAG](https://www.tensortonic.com/problems/autograd-l05-topological-sort?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Random walks | [What is a random walk?](https://www.tensortonic.com/ml-math/graph-theory/random-walks?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | |
| Spectral graph theory | [What is spectral graph theory?](https://www.tensortonic.com/ml-math/graph-theory/spectral-graph?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [K-Means Assignment Step](https://www.tensortonic.com/problems/k-means-assignment?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning), [K-Means Centroid Update](https://www.tensortonic.com/problems/k-means-centroid-update?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Message passing | [What is message passing in GNNs?](https://www.tensortonic.com/ml-math/graph-theory/message-passing?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | |
| Graph neural networks | [What is a GNN?](https://www.tensortonic.com/ml-math/graph-theory/gnn-intro?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | |

## Stage 6: Information Theory

Information theory explains the losses used to train classifiers and language models. Cross-entropy, KL divergence and perplexity all come from the same idea of measuring how surprised a model is by the data.

| Topic | Interactive lesson | Practice |
| --- | --- | --- |
| Entropy | [What is Shannon entropy?](https://www.tensortonic.com/ml-math/information-theory/shannon-entropy?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Compute Entropy for a Node](https://www.tensortonic.com/problems/entropy-node?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Cross-entropy | [What is cross-entropy?](https://www.tensortonic.com/ml-math/information-theory/cross-entropy?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Implement Cross-Entropy Loss](https://www.tensortonic.com/problems/cross-entropy-loss?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| KL divergence | [What is KL divergence?](https://www.tensortonic.com/ml-math/information-theory/kl-divergence?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Implement KL Divergence](https://www.tensortonic.com/problems/kl-divergence?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Jensen-Shannon divergence | [Jensen-Shannon divergence](https://www.tensortonic.com/ml-math/information-theory/jensen-shannon?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | |
| Mutual information | [What is mutual information?](https://www.tensortonic.com/ml-math/information-theory/mutual-information?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | |
| Information gain | [What is information gain?](https://www.tensortonic.com/ml-math/information-theory/information-gain?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Compute Information Gain for a Split](https://www.tensortonic.com/problems/information-gain?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning), [Decision Tree Best Split](https://www.tensortonic.com/problems/decision-tree-split?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |
| Perplexity | [What is perplexity?](https://www.tensortonic.com/ml-math/information-theory/perplexity?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) | [Perplexity Computation](https://www.tensortonic.com/problems/perplexity-computation?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) |

## What's next

Once the math feels familiar, the next step is to use it to build models. The [problem list](https://www.tensortonic.com/problems?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) has problems that go from a single loss function up to full training loops, and the [ML Math](https://www.tensortonic.com/ml-math?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) page has every lesson above in one place.

For a written overview of how much math you need and in what order, read the [What Maths Do You Need for Machine Learning?](https://www.tensortonic.com/guides/maths-for-machine-learning?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) guide. The [ML Math Formula Sheet](https://www.tensortonic.com/guides/ml-math-formula-sheet?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) collects the statistics, linear algebra and calculus formulas from these stages on one page, and the [linear algebra guide](https://www.tensortonic.com/guides/learn-linear-algebra-for-machine-learning?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) shows how to learn Stage 2 through code if your math is shaky.

Stage 1 is also the subject of the [Statistics Interview Questions](https://www.tensortonic.com/guides/statistics-interview-questions?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) guide, which covers the probability and statistics questions asked in machine learning and data science interviews.

To see where this math shows up in interviews, the [Machine Learning Interview Questions](https://www.tensortonic.com/guides/machine-learning-interview-questions?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) guide covers the core theory questions, and the [NumPy Interview Questions](https://www.tensortonic.com/guides/numpy-interview-questions?utm_source=github&utm_medium=official&utm_campaign=math-for-machine-learning) guide covers the array and linear algebra questions that test the same ideas in code.

## License

MIT
