# Self-Pruning Neural Network (Dynamic Sparsity Learning)

## Overview
This project implements a neural network that dynamically learns to prune its own weights during training. Instead of performing pruning as a post-processing step, the model incorporates a learnable gating mechanism that enables it to identify and suppress less important connections during training itself.

The objective is to study the trade-off between model performance and model efficiency through sparsity regularization.

---

## Methodology

### Prunable Linear Layer
A custom linear layer is implemented where each weight is associated with a learnable gate parameter.

- Each gate is passed through a sigmoid function to constrain values between 0 and 1  
- Effective weights are computed as: weight × gate  
- When a gate approaches zero, the corresponding weight is effectively pruned  

This design ensures that pruning is differentiable and can be learned during training.

---

### Loss Function
The model is trained using a composite loss:

Total Loss = CrossEntropy Loss + λ × Sparsity Loss

- CrossEntropy Loss ensures classification performance  
- Sparsity Loss is defined as the L1 norm of gate values  
- The sparsity term encourages gates to move toward zero, promoting pruning  

The hyperparameter λ controls the trade-off between accuracy and sparsity.

---

### Training and Evaluation

The model is trained on the CIFAR-10 dataset using a standard training loop. During each epoch:

- Model weights and gate parameters are updated jointly  
- Classification accuracy is evaluated on the test set  
- Sparsity is measured as the percentage of gates below a threshold (1e-2)  

Sparsity is used as a metric to quantify the extent of pruning in the network.

---

## Experimental Setup

Three experiments were conducted with different values of λ to analyze the impact of sparsity regularization:

- Low regularization (λ = 0.001)  
- High regularization (λ = 0.005)  
- Moderate regularization (λ = 0.003)  

This setup enables a clear comparison of sparsity–accuracy trade-offs.

---

## Results

| Lambda | Test Accuracy | Sparsity (%) |
|--------|--------------|--------------|
| 0.001  | ~40%         | ~14%         |
| 0.005  | ~39%         | ~64%         |
| 0.003  | ~40%         | ~98%         |

---

## Analysis and Insights

1. Effect of Regularization Strength  
Increasing λ results in stronger sparsity pressure, leading to a higher proportion of pruned weights.

2. Stability of Accuracy  
Accuracy remains relatively stable across different levels of sparsity in the initial range, indicating that many weights are redundant.

3. Over-Pruning Behavior  
At very high sparsity levels (~98%), the model exhibits over-pruning. Although accuracy remains comparable, such extreme compression may not be practically reliable.

4. Trade-off Between Performance and Efficiency  
The experiments demonstrate that sparsity and accuracy are competing objectives. Moderate values of λ achieve a better balance between model compression and predictive performance.

---

## Visualization

A histogram of gate values shows a strong concentration near zero, confirming that a large number of weights are effectively pruned. At the same time, a smaller set of gates remains active, representing important connections retained by the model.

![Gate Distribution](gate_distribution.png)
---

## Key Takeaway

This project demonstrates that dynamic sparsity can be learned during training through L1 regularization on gate parameters. The results highlight the importance of selecting an appropriate regularization strength to balance model efficiency and performance.

---

## Conclusion

The implemented model successfully learns to prune its own connections during training. By incorporating learnable gates and sparsity regularization, the network achieves significant compression while maintaining stable accuracy.

This approach illustrates a practical method for building efficient neural networks under resource constraints.
