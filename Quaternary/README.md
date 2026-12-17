# Quaternary Chirality- Discrete Torsion and Rotation Index

The **Quaternary Chirality Measures** take as **input** an **ordered** set of coordinates that describe a **piecewise-linear, directed** curve with **endpoints** embedded in **3-space**. The **output** is a **numerical value** such that a **positive** value means **right-handed**, and a **negative** value means **left-handed** quaternary chirality, while a **zero** value means the curve is **planar**.

We define quaternary chirality with two measures,  **Discrete Torsion** and **Rotation Index**. In both cases, we consider the sequence of offset vectors associated with a translational unit of a connected curve in a crystal. Given an infinite periodic curve $C$, let $A(C)=(P_0, \ldots, P_k), P_i \in \mathbb{R}^3, k \geq 3$, be the sequence of endpoints of curve segments (connecting strands between blocks) within a translational unit of $C$. Consider vectors  $\overrightarrow{e_i} = P_{i+1} - P_{i}$. For $i=1, \ldots, k-3$ we call $A_i(C)=(P_{i}, P_{i+1}, P_{i+2}, P_{i+3})$ the _i-th window_ of $A(C)$. The three consecutive vectors $E_{i}(C)=(\overrightarrow{e_{i}}, \overrightarrow{e_{i+1}}, \overrightarrow{e_{i+2}})$ are the vectors associated with $i$-th window $A_i(C)$.

## Discrete Torsion:

Given a curve $C$ and its sequence of segment endpoints $A(C)$, the _discrete torsion_ of $C$ with respect to $A(C)$
is 

$T(C) = \sum_{i=1}^{k-3} (\overrightarrow{e_{i}} \times \overrightarrow{e_{i+1}}) \cdot \overrightarrow{e_{i+2}}$, where $\overrightarrow{e_{i}}=P_{i+1}-P_i$.

## Rotation Index:

Given a curve $C$ and its sequence of segment endpoints $A(C)$, let $\pi \colon \mathbb{R^3} \rightarrow \mathbb{R^2}$ be the orthogonal projection in direction of the vector $\overrightarrow{P_0P_k}$, that is $\pi(P_0)=\pi(P_k)=x_0$. Let $x_i=\pi(P_i) \in \pi(A)$, $i=0, \ldots, k$, be the projections of the segment endpoints $A(C)$.

Let $\overrightarrow{v_{i}}$ be the vector from $x_{i}$ to $x_{i+1}$, and let $\theta_i$, $-\pi < \theta_i < \pi$, $i=0, \ldots, k-1$,  be the angle from $\overrightarrow{v_{i}}$ to $\overrightarrow{v_{i+1}}$ considering counterclockwise direction as positive. The _rotation index_ of $C$ with respect to $A(C)$ is 

$r(C)= \frac 1{2\pi}\sum_{i=0}^{k-1} \theta_{i} $.

## Inflection:

Quaternary chirality accounts  for the accumulation of torsion or rotation index of the curve $C$ with respect to $A(C)$.  The piecewise linear curve connecting the points of $A(C)$ may **locally change 'handedness'**  within the translational unit.
The _discrete torsion inflection_ of $C$ with respect to $A(C)=(P_1,\ldots,P_k)$ is the number  of sign changes of the sequence $(\text{sgn} T(A_1),\ldots,\text{sgn} T(A_{k-3}))$ where $A_i$ is the $i$-th window of $A(C)$. We denote this number $\iota_{T}(C)$.
Similarly, the _rotation index inflection_ of $C$ with respect to $A(C)$, denoted $\iota_{r}(C)$, is the number of sign changes of the sequence $(\text{sgn}(\theta_1),\ldots,\text{sgn}(\theta_{k-1}))$.

## Tutorial
**Computation.nb** contains a description of all the procedures and a sample computation for a curve obtained from the traversal of crossover strands in the crystal structure of the **tensegrity triangle model with PDB ID: 9PGR**.

1. **Swap coordslist** in **Computation.nb** with your desired coordinates. 
2. Run all cells to compute **Discrete Torsion, Rotation Index, Discrete Torsion Inflection** and **Rotation Index Inflection**.

