# SAC & BIC Analysis Report

**Author:** Tymon Dydowicz  
**Student ID:** 151936   
**Date:** November 2025  

This report summarizes the work conducted in the laboratory exercise
analyzing the **Strict Avalanche Criterion (SAC)** and **Bit
Independence Criterion (BIC)** for both **SHA‑256** and a custom **toy
hash function**. It also includes experiments on near‑collision search
via hill‑climbing.

------------------------------------------------------------------------

## 1. Strict Avalanche Criterion (SAC)

SAC measures how flipping each individual input bit affects each output
bit.\
An ideal cryptographic hash should flip each output bit with probability
**0.5** on average.

### SAC Bar Plot (SHA‑256 vs Toy Hash)

![SAC Bar Plots](results/sac_bar_plots.png)

The bar plots summarize the flip probability across all output bits.
SHA‑256 stays close to the ideal 0.5, while the toy hash deviates
significantly.

### SAC Heatmaps

![SAC Heatmaps](results/sac_heatmaps.png)

The SHA‑256 heatmap appears uniform and random-looking, while the toy
hash shows visible structural patterns, indicating weaker diffusion.

------------------------------------------------------------------------

## 2. Bit Independence Criterion (BIC)

BIC measures correlations between output bits when flipping a specific
input bit.\
Cryptographically strong hashes should show **inter-bit correlations
near zero**.

### BIC Heatmap --- SHA‑256

![BIC SHA256](results/bic_sha256.png)

SHA‑256 demonstrates near-zero correlation between output bit pairs,
matching expected cryptographic properties.

### BIC Heatmap --- Toy Hash

![BIC Toy Hash](results/bic_toy.png)

The toy hash displays strong clusters and correlation patterns, showing
a lack of independence between output bits and confirming its structural
weaknesses.

------------------------------------------------------------------------

## 3. Collision / Near‑Collision Experiments

I applied a simple hill-climbing algorithm to test whether hash collisions could be found with modest effort. The version used was a steepest-ascent search, and the neighborhood was defined by flipping a single bit of the message. As expected, the method was unable to get close to the original hash or the original message. An interesting observation, however, was that it also failed to make any progress on the toy hash function. This is likely due to the very low sensitivity of individual input bits, which makes the fitness landscape flat when viewed through a single-bit neighborhood.

| N (executions) | SHA-256 | ToyHash |
|----------------|---------|---------|
| 1000           | 126     | 126     |
| 2000           | 103     | 126     |
| 3000           | 103     | 126     |
| 4000           | 103     | 126     |
| 5000           | 103     | 126     |

------------------------------------------------------------------------

## 4. Conclusions

-   SHA‑256 satisfies SAC and BIC properties, exhibiting strong
    diffusion and near‑independence of output bits.
-   The toy hash fails both criteria, with visible structure and
    dependencies.
-   These experiments clearly show why SAC and BIC measurements are
    essential tools for evaluating cryptographic hash quality.

------------------------------------------------------------------------
