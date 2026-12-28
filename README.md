# Graph-Conditioned Type-Aware Generative Model for High-Fidelity Tabular Data Synthesis

## About the Project

This project focuses on generating synthetic medical data using Generative AI and machine learning techniques. Real medical data was collected from **Coimbatore Government Hospital** and used to develop a model that generates artificial medical records while preserving important statistical patterns and relationships between features.
The main goal is to support medical research and machine learning applications while reducing the need to share sensitive real patient data.

## Objectives

- Generate synthetic medical data similar to real medical data.
- Preserve important relationships between different data features.
- Handle both numerical and categorical data.
- Evaluate the quality and usefulness of generated data.
  
## Technologies Used

- **Programming Language:** Python
- **Machine Learning:** Generative AI, Wasserstein GAN (WGAN)
- **Techniques:** Mutual Information, Graph-Based Message Passing, Linear Transformations, Gumbel-Softmax
- **Evaluation Metrics:** KS Average, Correlation Difference, NNDR, TSTR Accuracy
  
## How the Project Works

1. **Data Collection:** Real medical data was collected from Coimbatore Government Hospital.
2. **Data Preprocessing:** The dataset was prepared for model training.
3. **Feature Relationship Identification:** Mutual Information was used to identify relationships between features.
4. **Graph-Based Learning:** Message passing was used to learn relationships between connected features.
5. **Data Generation:** Linear transformations and Gumbel-Softmax were used to generate numerical and categorical features.
6. **Model Training:** WGAN was used to improve synthetic data generation.
7. **Evaluation:** Generated data was evaluated using different statistical and machine learning metrics.
   
## Evaluation Results

| Metric | Result |
|---|---:|
| KS Average | 0.0718 |
| Correlation Difference | 0.0979 |
| NNDR | 4.88 |
| TSTR Accuracy | 91.6% |

## Applications

- Medical research
- Machine learning model development
- Synthetic data generation
- Privacy-aware data sharing research
  
## Conclusion

This project demonstrates how Generative AI and graph-based learning techniques can be used to generate synthetic medical data while preserving important patterns and relationships found in real data.
**Note:** Synthetic data generation does not automatically guarantee patient privacy. Appropriate privacy evaluation is also important.
