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
├── DT-Vision-Final.ipynb              # Main Colab notebook for Vision Transformer analysis (ViT vs CNN Baseline)
├── datasets/
│   └── MsPacman_Expert/
│       └── episodes.txt               # Google Drive link to data pickle files
│           ├── episodes_1000.pkl      # Offline dataset: 1,000 MsPacman expert episodes (1k data)
│           └── episodes_10000.pkl     # Offline dataset: 10,000 MsPacman expert episodes (10k data)
└── checkpoints/
    └── checkpoints.txt                # Google Drive link to model checkpoints
        ├── MsPacman_Expert_with_ViT/  # Saved model checkpoints for ViT state encoder
        └── MsPacman_Expert_with_CNN/  # Saved model checkpoints for CNN (baseline) state encoder

DT-GNN-Complete/
└── DT-GNN-Final.ipynb                 # Self-contained notebook for GNN state encoder analysis

Presentation/
├── Final Presentation Slides.pptx     # Slide deck for final project presentation
└── video.txt                          # YouTube link to presentation recording
```

**Notes:** 
* We recommend running this notebook in Co-Lab. We cannot guarantee the same performance if run locally or in another environment.
* If working in Google Drive, please adjust any path variables if necessary to work in your environment.
* The model datasets and checkpoints for the Vision notebook are hosted in publicly accessible google drive links. We recommend adding them to your project folder under their respective sub-folders (e.g. `datasets/MsPacman_Expert/episodes_1000.pkl`) for the most native integration with the existing code. Alternatively, if offline data is not found, the code will automatically generate new data, it will just increase runtime of the notebook.
