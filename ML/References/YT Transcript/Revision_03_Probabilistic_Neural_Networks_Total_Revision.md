# Revision 03 · Probabilistic Neural Networks (Total Revision)

[Video](https://www.youtube.com/watch?v=Xui0eCzOBa4&list=PLW5Q_JcFMZa8&index=32) · [Gemini conversation](https://gemini.google.com/app/86be427d3fad3550)

**URL:** <http://www.youtube.com/watch?v=Xui0eCzOBa4>

#### Core Concepts & Key Takeaways

- **Complete Module 5 Comparison**,:

| Model | Connectivity | Update Mechanism | Learning / Weight Update Rule |
|----|----|----|----|
| **Hopfield Net** | Complete graph (mesh), symmetric, no self-loops | **Deterministic** local field sign check ($s_i \cdot h_i < 0 \implies$ flip) | **Hebbian Rule:** $w_{ij} = s_i s_j$ |
| **Boltzmann Machine** | Fully connected (Visible + Hidden) | **Stochastic:** Sigmoid $P(x_i=1)$ + random number sampling | Contrastive correlation: $\Delta w_{ij} = \eta(\langle x_i x_j \rangle_{\text{data}} - \langle x_i x_j \rangle_{\text{model}})$ |
| **RBM** | Bipartite (Visible–Hidden only; no intra-layer links) | **Stochastic:** Positive (encode) & Negative (reconstruct) phases | Same contrastive correlation update |
| **Autoencoder** | Encoder ($\theta$) $\to$ Bottleneck $\to$ Decoder ($\phi$) | **Deterministic** compression + reconstruction | **Backpropagation** minimising **MSE** via gradient descent |
| **Sigmoid Net** | Any layer using $\sigma(z) = \frac{1}{1+e^{-z}}$ | Soft continuous outputs in $(0, 1)$ | Backpropagation |

#### Instructor Suggestions

- **Critical Exam Warning:** Do **not** mix up weight update rules—Boltzmann Machines and RBMs update weights via **data vs. model correlation differences**, whereas Autoencoders use **MSE backpropagation** ($w_{\text{new}} = w_{\text{old}} - \eta \frac{dL}{dw}$),.
