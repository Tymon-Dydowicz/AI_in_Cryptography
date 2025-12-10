# S-Box Cryptanalytic Analysis Report

**Author:** Tymon Dydowicz\
**Student ID:** 151936\
**Date:** November 2025

This report summarizes the experiments performed on **8×8 S‑boxes**
using a variety of cryptanalytic criteria, including **nonlinearity**,
**differential uniformity (DU)**, **algebraic degree**, **SAC**,
**BIC**, and stochastic search techniques such as **random search**,
**hill‑ climbing**, and a **genetic algorithm (GA)**.

The goal of the project was to evaluate the statistical behaviour of
random S‑boxes and attempt to evolve stronger ones using heuristic
optimization.

------------------------------------------------------------------------

## 1. Cryptanalytic Criteria

### 1.1 Nonlinearity

For each S‑box, two types of nonlinearity were computed:

-   **Minimum component nonlinearity over all nonzero masks**\
    This checks the nonlinearity of all 255 linear combinations of
    output bits.
-   **Coordinate nonlinearity**\
    The nonlinearity of each individual output bit as a Boolean
    function.

Higher values correspond to better resistance against linear
cryptanalysis. The theoretical optimum for an 8×8 S‑box is **112**.

### 1.2 Differential Uniformity (DU)

Differential uniformity measures the predictability of output
differences when a fixed input difference is applied. Lower is better.

-   Ideal value: **2**  
-   Typical random S‑box: around **6--12**

### 1.3 Algebraic Degree

The algebraic degree of each coordinate function was computed using the
Algebraic Normal Form (ANF). Higher degree means better resistance
against algebraic attacks.

### 1.4 SAC and BIC Analysis

-   **SAC:** Measures the probability that flipping an input bit flips
    each output bit.\
    Ideal: **0.5** uniformly.

-   **BIC:** Measures correlations between output-bit changes.\
    Ideal: values close to **0**.

------------------------------------------------------------------------

## 2. Baseline Evaluation of 200 Random S‑Boxes

A set of 200 random S‑boxes was evaluated to establish reference
distributions.

-   Most random S‑boxes achieved **min component nonlinearity in the
    90--96 range**.
-   DU values clustered around **10--12**.

Plots:
![NL Distribution](results/MIN_NL_rand.png)
![DU Distribution](results/du_hist.png)

These baselines provide a comparison point for later heuristic searches.

------------------------------------------------------------------------

## 3. Stochastic Search Methods

Several heuristics were applied to find S‑boxes with better
cryptanalytic properties.

### 3.1 Random Search

Random search over 2000 S‑boxes found a few individuals with slightly
improved nonlinearity but remained limited by probability.

### 3.2 Hill‑Climbing

A steepest-ascent hill‑climber was applied for 20 000 iterations:

-   Improvement was extremely limited.
-   The search space is highly rugged for small mutations (pairwise
    swaps of S‑box entries).
-   The algorithm often became stuck in local maxima.

### 3.3 Genetic Algorithm (GA)

A GA with PMX crossover and swap mutation was run for 300 generations.

Parameters:

-   Population size: **30**
-   Crossover rate: **0.1**
-   Mutation rate: **0.3**

The GA showed:

-   Steady improvement in fitness values
-   Increase in minimum nonlinearity
-   Slight reduction in differential uniformity

### 3.4 Fitness Function
The fitness score \( F \) for an S-box is defined as:

$$
F = 1000 \cdot NL_{\min}
- 50 \cdot \max(0, DU - 4)
+ 10 \cdot \deg_{\max}
- 20 \cdot (FP + OFP)
$$

where:
- $NL_{\min}$ — minimum component nonlinearity over all nonzero masks  
- $DU$ — differential uniformity  
- $\deg_{\max}$ — maximum algebraic degree among coordinate functions  
- $FP$ — number of fixed points  
- $OFP$ — number of opposite fixed points

### 3.5 Plots:

![Fitness](results/fitness.png)
![Minimal Non-Linearity](results/MIN_NL_hist.png)

### Best S‑Box Found (Metrics Summary)

The best evolved S‑box showed improved characteristics relative to the
random baseline:

-   Increased minimal component nonlinearity
-   Algebraic degree near the upper typical range
-   DU lower than typical random S‑boxes

Its SAC matrix is visualized in:

![SAC Matrix](results/sac_matrix.png)

------------------------------------------------------------------------

## 4. Conclusions

-   Random S‑boxes generally show moderate cryptographic strength but
    rarely reach optimal theoretical values.
-   Hill‑climbing is ineffective due to the rugged fitness landscape and
    permutation‑based mutation space.
-   Genetic algorithms **successfully improved S‑box properties**,
    though not to near-optimal levels.
-   SAC and BIC analysis confirmed that the GA's improvements were
    meaningful: the best S‑box exhibited more uniform SAC behaviour and
    lower inter-bit correlations.

Overall, this project demonstrated that heuristic search methods can
improve S‑box cryptanalytic properties, but reaching highly optimal
values remains challenging without more specialized constructions.

------------------------------------------------------------------------
