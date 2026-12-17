# Levels of Chirality in DNA Nanostructures
This repository contains Mathematica procedures to compute chirality at Tertiary and Quaternary levels of DNA self-assembly. For the Tertiary level, we have End-matched Linking Triples, and for the Quaternary level we have Discrete Torsion and Rotation Index:

## Tertiary Chirality-Endmatched Linking Triples
This folder contains Mathematica procedures to compute the End-matched Linking triple measure for a given set of directed embedded piecewise-linear curves with endpoints.

The **Endmatched Linking Triples** takes as **input** an **ordered set** of sets of coordinates that describe **piecewise-linear, directed** curves with **endpoints** embedded in **3-space**. The **output** is a **table of end-matched linking triples** for all the curves taken pairwise. The End-matched linking triple is defined as below:

For an ordered pair of curves $(a,b)$, we consider all possible projections obtained by mapping endpoints of these curves onto each other. For each such projection diagram $D$, we record three values **$(C_1, C_2, \epsilon)$**:

- $C_1$ : The sum of signed crossings in $D$ such that arc in **$a$ is the under-arc**, and the arc in **$b$ is over-arc**.
- $C_2$ : The sum of signed crossings in $D$ such that arc in **$a$ is the over-arc**, and the arc in **$b$ is under-arc**.
- $\epsilon$ : The sign of the crossing obtained at the end-matching after a **small perturbation** of the **projection direction**.

The 3-tuple **$(C_1, C_2, \epsilon)$** is the **End-matched Linking Triple**.

For two endpoints on each curve, there are eight such projections. Half of these projections are redundant since a projection projecting $\iota_a \in a$ onto $\iota_b \in b$ will give the same sign of crossings as the projection projecting $\iota_b$ onto $\iota_a$. So, we consider the convention that the endpoint of the second curve is projected onto the endpoint of the first curve. Therefore, for each pair of curves we have four End-matched projections, and hence four End-matched Linking Triples.

### Tutorial
**ExampleComputation.nb** contains a description of all the procedures and a sample computation for a pair of curves in the **tensegrity triangle model 3T12(PDB ID: 8SJM)**.

- All the procedures can be found in **procedures.m**.
- **SampleCoords\Coord.nb** contains some **sample coordinates** extracted from Tensegrity triangle data deposited in the PDB database.

To view the **intermediate steps** in the sample computation:
1. **Swap curve1 and curve2** in **ExampleComputation.nb** with your desired coordinates. 
2. **Choose the desired end-matched projection** by changing the values of **p1 and p2** among {ini1,ini2,term1,term2}.
3.  Running all cells will **generate the end-matched projection**, the **crossing information**, and finally the **End-matched Linking Triples** for the pair {curve1, curve2}

To compute for **any desired list** of piecewise linear curves: 
1. Define the **list of coordinates** for the curves, say curve1, curve2, curve3 ... curven
2. Then, use the following procedure:

    **Computelinkingtriplesendmatched[{curve_1, curve_2, ..., curve_n}]**

    This will return the **end-matched linking triples for all four end-matchings** and for all the **curves taken pairwise**.

## Quaternary Chirality- Discrete Torsion and Rotation Index

The **Quaternary Chirality Measures** take as **input** an **ordered** set of coordinates that describe a **piecewise-linear, directed** curve with **endpoints** embedded in **3-space**. The **output** is a **numerical value** such that a **positive** value means **right-handed**, and a **negative** value means **left-handed** quaternary chirality, while a **zero** value means the curve is **planar**.

We define quaternary chirality with two measures,  **Discrete Torsion** and **Rotation Index**. In both cases, we consider the sequence of offset vectors associated with a translational unit of a connected curve in a crystal. Given an infinite periodic curve $C$, let $A(C)=(P_0, \ldots, P_k), P_i \in \mathbb{R}^3, k \geq 3$, be the sequence of endpoints of curve segments (connecting strands between blocks) within a translational unit of $C$. Consider vectors  $\overrightarrow{e_i} = P_{i+1} - P_{i}$. For $i=1, \ldots, k-3$ we call $A_i(C)=(P_{i}, P_{i+1}, P_{i+2}, P_{i+3})$ the _i-th window_ of $A(C)$. The three consecutive vectors $E_{i}(C)=(\overrightarrow{e_{i}}, \overrightarrow{e_{i+1}}, \overrightarrow{e_{i+2}})$ are the vectors associated with $i$-th window $A_i(C)$.

### Discrete Torsion:

Given a curve $C$ and its sequence of segment endpoints $A(C)$, the _discrete torsion_ of $C$ with respect to $A(C)$
is 

$T(C) = \sum_{i=1}^{k-3} (\overrightarrow{e_{i}} \times \overrightarrow{e_{i+1}}) \cdot \overrightarrow{e_{i+2}}$, where $\overrightarrow{e_{i}}=P_{i+1}-P_i$.

### Rotation Index:

Given a curve $C$ and its sequence of segment endpoints $A(C)$, let $\pi \colon \mathbb{R^3} \rightarrow \mathbb{R^2}$ be the orthogonal projection in direction of the vector $\overrightarrow{P_0P_k}$, that is $\pi(P_0)=\pi(P_k)=x_0$. Let $x_i=\pi(P_i) \in \pi(A)$, $i=0, \ldots, k$, be the projections of the segment endpoints $A(C)$.

Let $\overrightarrow{v_{i}}$ be the vector from $x_{i}$ to $x_{i+1}$, and let $\theta_i$, $-\pi < \theta_i < \pi$, $i=0, \ldots, k-1$,  be the angle from $\overrightarrow{v_{i}}$ to $\overrightarrow{v_{i+1}}$ considering counterclockwise direction as positive. The _rotation index_ of $C$ with respect to $A(C)$ is 

$r(C)= \frac 1{2\pi}\sum_{i=0}^{k-1} \theta_{i} $.

### Inflection:

Quaternary chirality accounts  for the accumulation of torsion or rotation index of the curve $C$ with respect to $A(C)$.  The piecewise linear curve connecting the points of $A(C)$ may **locally change 'handedness'**  within the translational unit.
The _discrete torsion inflection_ of $C$ with respect to $A(C)=(P_1,\ldots,P_k)$ is the number  of sign changes of the sequence $(\text{sgn} T(A_1),\ldots,\text{sgn} T(A_{k-3}))$ where $A_i$ is the $i$-th window of $A(C)$. We denote this number $\iota_{T}(C)$.
Similarly, the _rotation index inflection_ of $C$ with respect to $A(C)$, denoted $\iota_{r}(C)$, is the number of sign changes of the sequence $(\text{sgn}(\theta_1),\ldots,\text{sgn}(\theta_{k-1}))$.

### Tutorial
**Computation.nb** contains a description of all the procedures and a sample computation for a curve obtained from the traversal of crossover strands in the crystal structure of the **tensegrity triangle model with PDB ID: 9PGR**.

1. **Swap coordslist** in **Computation.nb** with your desired coordinates. 
2. Run all cells to compute **Discrete Torsion, Rotation Index, Discrete Torsion Inflection** and **Rotation Index Inflection**.

## Citation
If you use **Levels-of-Chirality-DNA-Nanostructures** in your research, please cite the following:

N. Jonoska, Y. Ohayon, V. Pham, B. Saini, M. Saito, R. Sha, S. Vecchioni, K. Woloszyn, Levels of Chirality in DNA Nanostructures (to appear) UCNC 2026 proceedings

## Acknowledgements
This work was supported by NSF grants DMS-2054321, CCF-2505771, and CCF-2107267.
