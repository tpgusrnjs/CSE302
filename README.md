## 1. CSE 302 Assignment 1
### 1. Linear Regression

<p align="center">
  <img src="./assets/hw1_1_lr.png" width="60%" />
</p>
<p align="center">
  <img src="./assets/hw1_1_outliers.png" width="60%" />
</p>
<p align="center">
  <img src="./assets/hw1_1_penalty.png" width="60%" />
</p>
<p align="center">
  <img src="./assets/hw1_1_100samples.png" width="60%" />
</p>

### 2. Logistic Regression

<p align="center">
  <img src="./assets/hw1_2_lr_mnist.png" width="60%" />
</p>

## 2. CSE 302 Assignment 2
### 1. MNIST Classification with Scikit-learn

#### Best Model Summary
| | Logistic Regression | K-NN | SVM | Random Forest | 
|---|---|---|---|---|
| Accuracy | 0.8801 | 0.9438 | 0.9592 | 0.9426 |

### 2. MNIST Classification with Feed-Forward Neural Network

<p align="center">
  <img src="./assets/hw2_2_loss.png" width="60%" />
</p>
<p align="center">
  <img src="./assets/hw2_2_act.png" width="60%" />
</p>
<p align="center">
  <img src="./assets/hw2_2_layers.png" width="30%" />
  <img src="./assets/hw2_2_best.png" width="30%" />
</p>
<p align="center">
  <img src="./assets/hw2_2_scaler.png" width="60%" />
</p>

#### Best Model Summary
| | Logistic Regression | K-NN | SVM | Random Forest | Feed-Forward NN |
|---|---|---|---|---|---|
| Accuracy | 0.8801 | 0.9438 | 0.9592 | 0.9426 | 0.9658 |

## 3. CSE 302 Assignment 3
### 1. Clustering & Dimensionality Reduction (MNIST)

#### MNIST Clustering
| Method | Agglomerative | K-Means | GMM | Spectral |
|---|---|---|---|---|
| Accuracy | 56.93 | 57.76 | 55.66 | 62.89 |

#### PCA & Kernel PCA
<p align="center">
  <img src="./assets/hw3_1_1-nnacc.png" width="60%" />
</p>
<p align="center">
  <img src="./assets/hw3_1_eigenvalues.png" width="60%" />
</p>

#### Q1 Results Summary
| Method | Accuracy (%) | Method | Accuracy (%) |
|---------|------------:|---------|------------:|
| Agglomerative | 56.93 | K-Means + PCA | 53.16 |
| K-Means | 57.76 | K-Means + Kernel PCA | 59.25 |
| GMM | 55.66 | 1-NN on PCA features | 89.72 |
| Spectral | 62.89 | 1-NN on Kernel PCA features | 89.82 |

### 2. Collaborative Filtering

#### Item-Item Recommender & Distance Metrics
<table align="center" width="100%">
  <thead>
    <tr align="center">
      <th>Cosine Similarity</th>
      <th>Euclidean distance</th>
      <th>Pearson correlation</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><i>Toy Story 2 (1999)</i><br>
          <i>Jurassic Park (1993)</i><br>
          <i>Independence Day (a.k.a. ID4)<br>(1996)</i>
      </td>
      <td><i>Toy Story 2 (1999)</i><br>
          <i>Mission: Impossible (1996)</i><br>
          <i>Independence Day (a.k.a. ID4)<br>(1996)</i>
      </td>
      <td><i>Toy Story 2 (1999)</i><br>
          <i>Groundhog Day (1993)</i><br>
          <i>Independence Day (a.k.a. ID4)<br>(1996)</i>
      </td>
    </tr>
  </tbody>
</table>

#### ALS-based Matrix Factorization
_Top 5 similar movies to Toy Story (1995): Aladdin (1992), Big (1988), Back to the Future (1985), Princess
Bride, The (1987), Lion King, The (1994)_
<p align="center">
  <img src="./assets/hw3_2_ALSconvergence.png" width="60%" />
</p>

### 3. Algorithm Implementation from Scratch

#### K-Means Clustering
<p align="center">
  <img src="./assets/hw3_3_inertia.png" width="60%" />
</p>

#### Linear Regression with Gradient Descent
<p align="center">
  <img src="./assets/hw3_3_cost_function_lr.png" width="70%" />
</p>

#### PCA (Principal Component Analysis)
<p align="center">
  <img src="./assets/hw3_3_PCA_eigenvectors(scratch_vs_sklearn).png" width="70%" />
</p>