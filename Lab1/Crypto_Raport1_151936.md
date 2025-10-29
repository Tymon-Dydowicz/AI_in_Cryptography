# AI in Cryptography – Laboratory 1  
### Detecting Encrypted vs. Unencrypted Data Using Machine Learning  

**Author:** Tymon Dydowicz  
**Student ID:** 151936   
**Date:** October 2025  

---

## 1. Project Overview

The goal of this laboratory was to build a **binary classifier** that determines whether a 32 KB data window is **structured (plaintext)** or **high-entropy (encrypted/compressed/random)**.  

---

## 2. Dataset and Preprocessing

**Plaintext sources:** source code files, CSVs, images (raw pixels), and non-sensitive binaries.  
Each file was sliced into **32 KB windows**.

**Encryption Algorithms:**  
- AES-CBC
- AES-CTR
- AES-ECB  


---

## 3. Feature Extraction

For each 32 KB sample, the following features were computed:

| Feature | Description |
|----------|-------------|
| **Shannon entropy** | Measures uniformity of byte distribution |
| **Chi-square statistic** | Tests deviation from uniform randomness |
| **Compression ratio** | Using `zlib`; high entropy → low compressibility |
| **Serial correlation** | Correlation between adjacent bytes |
| **FFT flatness** | Spectral uniformity |
| **Duplicate 16-byte blocks** | Indicates ECB-like repetition |

---

## 4. Results and Visual Analysis

### Entropy Distribution
- **Interpretation:** Plaintext files show a wide entropy range (typically 4–7 bits/byte), depending on structure and content type.  
- **Encrypted and random data** cluster near **8 bits/byte**, the theoretical maximum for uniformly distributed bytes.  
- This separation makes entropy a strong feature for detecting unencrypted content.
![](./data/processed/figs/entropy_hist_by_label.png)

### Entropy vs. Chi-square
- **Interpretation:** Points representing encrypted and random data group in the **high-entropy, low-chi²** region (near-uniform distribution).  
- Plaintext samples deviate significantly, producing **higher chi-square values**.  
- This scatter plot visually confirms that combining entropy and chi-square increases discriminative power. 
![](./data/processed/figs/entropy_vs_chi2_scatter.png)

### Correlation Plots for Encryption Modes
Here an interesting pattern emerges:
ECB and CTR exhibit clearely different correlation structures compared to CBC and unencrypted data. For CBC the correlation looked equal for all the features. However for ECB and CTR any kind of correlation between features and Chi-square is almost non-existent. Which could also work as a good indicator feature for distinguishing between encrypted vs plain data.

![](./data/processed/figs/correlation_none.png)
![](./data/processed/figs/correlation_aes-ecb.png)
![](./data/processed/figs/correlation_aes-cbc.png)
![](./data/processed/figs/correlation_aes-ctr.png)

### Entropy by Algorithm
Boxplots illustrate distribution differences between encryption modes.  
Here we can clearly see that ECB has a slightly lower entropy on average compared to other encryption modes which could be caused by the presence of duplicate blocks. This could prove to be an important feature when distinguishing between different encryption algorithms.
![](./data/processed/figs/entropy_by_algorithm_box.png)  

### Duplicate Blocks (ECB Indicator)
As expected, AES-ECB and plaintext exhibit presence of duplicate blocks, and AES-CBC/CTR do not.  
![](./data/processed/figs/block_dup_frac_by_algorithm_violin.png)  

### ROC Curve
The classifier achieves strong separability between classes, especially when trained with Logistic Regression.  
![](./data/processed/figs/roc_curve_zoom.png)

**Key metrics:**  
Logistic Regression:  
- **Accuracy:** = 100%
- **ROC–AUC:** ≈ 1  
- **TPR @ FPR = 1 %:** ≈ 1.0

Random Forest:
- **Accuracy:** = 98.77%
- **ROC–AUC:** ≈ 0.9998
- **TPR @ FPR = 1 %:** ≈ 0.9908

---

## 5. Discussion and Reflection

The model successfully learned to distinguish encrypted vs. plain data using simple statistical features.  
Entropy, compressibility, and duplicate-block fraction were the most discriminative metrics.

**Observations:**
- AES-ECB is easily detected due to repeated ciphertext blocks.  
- AES-CBC and AES-CTR are nearly indistinguishable from eachother.  
- Surprisingly Logistic Regression performed better than Random Forest and reached 100% accuracy which can suggest that linear decision boundaries were sufficient for this task.

**Limitations:**
- AES-ECB can sometimes trick the model to think that the data is unencrypted, probably due to the presence of repeated blocks, which causes the entropy to be more similar to that of plaintext.

---

## 6. Conclusions

Machine learning methods can effectively **detect unencrypted or poorly encrypted data** by exploiting measurable features of the text. Additionaly, the problem of detecting whether data is encrypted or not seems to be a very easy task for ML models as even simple models like Logistic Regression can achieve perfect results.

---
