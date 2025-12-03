# Decision Transformers: State Encoder Ablations

By Niki Vasan, Yee Ching Lau, Ethan Haarer, Karthik Kothuri, Aman Garg

-----

## Project Overview

This project implements and analyzes the **Decision Transformer (DT)** framework, casting Reinforcement Learning as a sequence modeling problem.  Our work investigates the impact of replacing the standard state encoder on DT performance across different environments.

We explored two primary modifications to the original architecture:

1.  **Vision Encoder Ablation (Ms. Pacman):** The visual state encoder (standard CNN) was replaced with a **Vision Transformer (ViT)** to compare its generalization and extrapolation capabilities on image-based environments.
2.  **Graph Encoder Ablation (Non-Visual Games):** For environments using graph or relational state representations, the MLP state encoder was replaced with a **Graph Neural Network (GNN)** to evaluate its efficiency and effectiveness.


### Citation

This project is based on the seminal work:

> Chen, L., Lu, K., Rajeswaran, A., Lee, K., Grover, A., Laskin, M., Abbeel, P., Srinivas, A., & Mordatch, I. (2021). **Decision Transformer: Reinforcement Learning via Sequence Modeling.** *arXiv preprint arXiv:2106.01345.*

-----

## Repository Structure

The repository is organized into modules corresponding to the two main experimental ablations, along with dedicated folders for the final report and presentation materials.

```
DT-Vision-Complete/
├── DT-Vision-Final.ipynb           # Main Colab notebook for the Vision Transformer analysis (ViT vs CNN Baseline)
├── datasets/MsPacman_Expert
│   ├── episodes_1000.pkl           # Offline dataset containing 1,000 MsPacman expert episodes (k data)
│   └── episodes_10000.pkl          # Offline dataset containing 10,000 MsPacman expert episodes (10k data)
└── checkpoints/
    ├── MsPacman_Expert_with_ViT/   # Saved model checkpoints for the ViT state encoder
    └── MsPacman_Expert_with_CNN/   # Saved model checkpoints for the CNN (Baseline) state encoder

DT-GNN-Complete/
└── DT-GNN-Final.ipynb              # Self-contained notebook for the GNN state encoder analysis

Presentation/
├── Final Presentation Slides       # Slidedeck used for the final project presentation
└── video.txt                       # Text file containing the YouTube link of the presentation recording

Report/
└── final_report.pdf                # Final written project report
```

**Note:** We recommend running this notebook in Co-Lab. We cannot guarantee the same performance if run locally or in another environment. Please adjust any path variables if necessary to work in your environment. If the datasets for the Vision ablation are inaccessible due to size, the code will generate the data for the 1k size. During development, the data was stored on Google Drive.