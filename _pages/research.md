---
layout: archive
title: "Research"
permalink: /research/
author_profile: true
---

<style>
.archive h2 {
  margin-top: 2.5em;
  padding-bottom: 0.3em;
  border-bottom: 2px solid #007f9e;
}
.archive h3 {
  margin-top: 1.8em;
}
</style>

## Overview

My research interests lie in approximation theory, scientific machine learning, and mathematical data science. My research is driven by a fundamental question: **What can we learn and compute from limited information, and how can we do so accurately, efficiently, and reliably?** 
My long-term goal is to establish a rigorous mathematical foundation for scientific machine learning, where computational methods come with provable accuracy, well-understood limitations, and computable certificates of reliability.

![Research Framework](/images/research_framework.png)



## Scientific Machine Learning

Scientific machine learning (SciML), which is a rapidly emerging field, combines data-driven methods with traditional scientific modeling to solve complex physical and engineering problems.
It bridges the gap between traditional approaches that rely on explicit physical laws, and modern machine learning techniques that derive patterns from data. 

I am interested in the **theoretical foundations** of Scientific Machine Learning and the development of **novel computational methods** that are reliable, efficient, and broadly applicable across scientific domains.
Some recent work with reproducible files and public resources can be found [here](https://github.com/liaochunyang/SciML).

### Physics-informed Machine Learning
Physics-informed Machine Learning (PIML) is an approach that integrates physical laws and governing equations directly into data-driven models. By combining the flexibility of machine learning with the structure and interpretability of physical principles, PIML can enable more accurate, robust, and physically consistent predictions. 

One example is the use of physics-informed neural networks (PINNs) to solve partial differential equations (PDEs). Instead of relying solely on large amounts of labeled simulation data, a neural network can be trained while enforcing the underlying PDE, together with its initial and boundary conditions, as part of the learning objective. This provides a way to approximate solutions to complex physical systems directly from their governing equations.

My current focus is **physics-informed random feature methods**. Random feature model can be viewed as a special class of shallow neural networks whose hidden-layer parameters are randomly sampled and then fixed and only the output coefficients are trained. This offers several advantages:

- **Simpler training.** The model is linear in its unknown coefficients, so linear PDEs lead to a linear least-squares problem, and nonlinear PDEs to a nonlinear least-squares problem that can be solved by Newton-type methods.
- **Rigorous analysis.** The connection to kernel methods makes it possible to prove error bounds for the computed solutions.
- **Control over spectral bias.** The distribution of the random features determines which frequencies the model represents well, so it can be adapted to the PDE.
- **Flexibility.** The method is mesh-free and applies to both forward and inverse problems.

![Random features and a PINN on the wave equation](/images/PIRF.png)
*Solving a wave equation with the same training points: random features capture the oscillations that a standard PINN misses. See [Chen, Liao, and Zhong, 2026](https://arxiv.org/abs/2609.16406).*


### Operator Learning

Operator learning focuses on learning mappings between infinite-dimensional function spaces, rather than conventional mappings between finite-dimensional inputs and outputs. A representative example is learning the solution operator of a partial differential equation (PDE), which maps input functions such as initial conditions, boundary conditions, or source terms to the corresponding PDE solutions.

This ambitious framework provides a powerful approach for learning families of PDE solutions and can enable efficient surrogate models for repeated simulations across varying initial conditions, parameters, and physical settings.

My research focuses on developing the theoretical foundations of operator learning, understanding its approximation, generalization, and computational properties, and designing novel and efficient operator-learning methods that are reliable across different physical systems and problem settings. Ultimately, I aim to develop principled operator-learning approaches that combine mathematical theory with computational efficiency and enable applications to challenging problems in scientific computing.

![Operator learning with Cauchy random features](/images/Operator_Learning.png)
*Cauchy random features predict solutions of the Navier–Stokes and Helmholtz equations for unseen inputs. See [Liao, Needell, and Schaeffer, 2025](https://arxiv.org/abs/2503.00300).*



## Optimal Recovery

Optimal Recovery (OR), which is a subfield of Approximation Theory, can be viewed as a non-statistical learning framework. The main task is to approximate an unknown function from observations and an explicit model assumption on the function to be recovered. 

$$
\underbrace{F}_{Function Space } \overset{N}{\longrightarrow} \mathbb{R}^n \overset{\varphi}{\longrightarrow} \underbrace{Z}_{Target Space}, \qquad\qquad \mathrm{wce}(\phi) := \inf_{\varphi} \sup_{f\in \mathcal{K}} \| Q(f) - \varphi(N(f)) \|_Z.
$$

The problem is considered under deterministic problem setting where we assume function inputs are fixed quantities (even unfavorable) and observational errors are bounded not random. To assess the performance, we adopt worst-case error perspective which is key to Optimal Recovery.

![Optimal Recovery](/images/OR.png)

Beyond the general setting described above, we may also consider several more specific settings in which either the information $N$ or the recovery method $\varphi$ is restricted to be linear. Some of these settings are closely related to classical approximation theory, as summarized in the table below.

| | Linear recovery | Arbitrary recovery |
|---|---|---|
| Linear information <br>(point evaluation) | Approximation number/ Linear width  | Gelfand width <br>(Sampling number) |
| Arbitrary information | Kolmogorov width | Manifold width |


We observed that the optimal recovery framework has a closed relation to Learning Theory (kernel method and Gaussian process regression), Numerical Analysis (Quadrature Rule), Inverse Problem, and Estimation Theory. It has been used to explain many practical problems, but the development of optimal recovery slowed down due to the lack of computational advantages.

**The goal of my research is to make optimal recovery more computational-embracing.** Some recent papers with reproducible files can be found [here](https://github.com/liaochunyang/Optimal_Recovery). 

![Worst-case error of regularized recovery](/images/OR_parm.png)
*With the right parameter, regularization attains the smallest worst-case error of any recovery method. See [Foucart and Liao, 2023](https://arxiv.org/abs/2111.02601).*



