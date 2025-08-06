#  Optimizer Benchmark on CIFAR-10 with ResNet-18 (Google Colab Project)

This project benchmarks five optimizers — **SGD**, **Adam**, **RMSprop**, **Adagrad**, and **NAdam** — on the **CIFAR-10** dataset using the **ResNet-18** architecture.  
The goal is to analyze their performance based on:

-  Validation Accuracy
-  Convergence Behavior
-  Computation Time
-  Memory Usage

All experiments are conducted within a **Google Colab notebook environment**, and the results are saved in the `/results/` folder as **`.pkl` files** for reproducibility.

---

##  How to Run the Notebook

1. **Open the notebook on Google Colab**  

2. **Run the notebook cells step-by-step:**
-  Load the CIFAR-10 dataset
-  Build and train ResNet-18 with different optimizers
-  Generate results and visualizations
-  Save all outputs (learning curves, metrics, results) in `/results/` as `.pkl` files

---

##  Visualizations Included

-  **Training Loss Curves**
-  **Validation Accuracy over Epochs**
-  **Accuracy Distribution Boxplots**
-  **Pairwise Statistical Heatmap (p-values)**
-  **Accuracy vs. Training Time Scatter Plot**
-  **Multi-Metric Radar Chart (Accuracy, Loss, Time, Memory)**

---

##  Dataset

- **CIFAR-10**  
Loaded automatically from either `TensorFlow/Keras datasets` or `PyTorch datasets`.

##  Requirements

 **No installation needed — works fully on Google Colab.**

If running locally (optional):

- Python >= 3.8
- TensorFlow or PyTorch
- NumPy
- Pandas
- Seaborn
- Matplotlib
- Scikit-learn
- Pickle (standard in Python)

##  Author

- **GANDAFFA ASMAA** 
