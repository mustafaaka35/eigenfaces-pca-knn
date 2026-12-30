# eigenfaces-pca-knn
Eigenfaces face recognition on Olivetti Faces: PCA (via SVD) + 1-NN, comparing accuracy, speed and memory with and without dimensionality reduction. MATH 494 project.


# Face Recognition with PCA (Eigenfaces)

This project studies how Principal Component Analysis affects a simple face
recognizer on the Olivetti Faces data set (40 people, 400 photos). Each
$64 \times 64$ photo is a vector $x \in \mathbb{R}^{4096}$.

## Method

With the mean face $\mu$ of the $n = 320$ training photos, we factor the
centered data matrix by SVD:

$$X_c = W \Sigma U, \qquad \lambda_j = \frac{\sigma_j^2}{n-1}$$

The rows of $U$ are the eigenfaces. Keeping the first $k$ of them ($U_k$),
each face is described by $k$ weights and approximately rebuilt from them:

$$z = U_k (x - \mu), \qquad x \approx \mu + U_k^{\top} z$$

Recognition is done with 1-nearest neighbour:

$$\hat{y} = y_{i^{\ast}}, \qquad i^{\ast} = \arg\min_{i} \lVert z - z_{i} \rVert_{2}$$

## Results

With $k = 150$ (96% of the training variance), on the first split:

| | No PCA | PCA |
|---|---|---|
| Accuracy | 93.75% | 93.75% |
| Model size | 5.00 MB | 2.55 MB |
| Prediction (80 photos) | 22.1 ms | 4.9 ms |
| Training time | 1.9 ms | 418 ms |
| Training peak memory | 5.0 MB | 25.8 MB |

PCA did not make the system smarter; it made it more efficient.
