# LeNet-5 on MNIST using Keras

Implementation of the **LeNet-5 Convolutional Neural Network** architecture from the landmark 1998 paper:

> *Gradient-Based Learning Applied to Document Recognition* — LeCun, Bottou, Bengio & Haffner (1998)

Built using TensorFlow/Keras on the MNIST handwritten digit dataset.

---

## 📌 About the Paper

LeNet-5 was one of the first CNNs to demonstrate the power of end-to-end gradient-based learning for document recognition. Originally designed to automate handwritten cheque reading for banks, it introduced the core ideas that modern deep learning is still built on:

- **Local receptive fields** — each neuron looks at a small patch of the input
- **Weight sharing** — the same filter scans the entire image (translational invariance)
- **Subsampling (Pooling)** — progressively reduce spatial dimensions to extract abstract features

---

## 🏗️ Architecture

| Layer         | Output Shape   | Description                                      |
|---------------|----------------|--------------------------------------------------|
| Input         | 28 × 28 × 1    | Grayscale MNIST image                            |
| Conv2D(6)     | 24 × 24 × 6    | Extracts low-level features (edges, curves)      |
| MaxPooling2D  | 12 × 12 × 6    | Spatial downsampling                             |
| Conv2D(16)    | 8 × 8 × 16     | Deeper feature extraction                        |
| MaxPooling2D  | 4 × 4 × 16     | Further downsampling                             |
| Conv2D(120)   | 4 × 4 × 120    | Acts as a transition to fully connected layers   |
| Flatten       | 1920           | —                                                |
| Dense(84)     | 84             | Feature combination (from original paper)        |
| Dense(10)     | 10             | Softmax output — digit classes 0–9               |

> **Note:** This implementation uses **ReLU activations** and **MaxPooling** instead of the original paper's tanh/sigmoid and AveragePooling — a standard modern adaptation that trains faster and generalizes better.

---

## 📂 Dataset

**MNIST** — 70,000 grayscale images of handwritten digits (0–9)
- Training set: 60,000 images
- Test set: 10,000 images
- Image size: 28 × 28 pixels

Loaded directly via `keras.datasets.mnist` — no manual download needed.

---

## ⚙️ Requirements

```bash
Python >= 3.8
TensorFlow >= 2.x
NumPy
Matplotlib
```

Install dependencies:

```bash
pip install tensorflow numpy matplotlib
```

---

## 🚀 Usage

**Clone the repo:**
```bash
git clone https://github.com/<your-username>/LeNet5-MNIST-Keras.git
cd LeNet5-MNIST-Keras
```

**Run the notebook:**
```bash
jupyter notebook LeNet_implementation.ipynb
```

Or run all cells sequentially — the notebook handles data loading, preprocessing, training, evaluation, and visualization end to end.

---

## 📊 Results

| Metric         | Value     |
|----------------|-----------|
| Optimizer      | Adam      |
| Loss Function  | Categorical Cross-Entropy |
| Batch Size     | 128       |
| Epochs         | 20        |
| Test Accuracy  | ~99%      |

Sample predictions on the first 10 test images:

![Prediction visualization](assets/LeNet%20predictions.png)

---

## 🧠 Key Learnings

- How **convolutional layers** exploit spatial structure instead of treating pixels as flat features
- Why **weight sharing** dramatically reduces parameters while preserving translational invariance
- How **pooling** builds positional robustness into the network
- The connection between LeNet's conv feature maps and modern **Vision Transformer attention maps** — both answer the same question: *where in the image is the relevant information?*

---

## 📄 Reference

```bibtex
@article{lecun1998gradient,
  title     = {Gradient-based learning applied to document recognition},
  author    = {LeCun, Yann and Bottou, L{\'e}on and Bengio, Yoshua and Haffner, Patrick},
  journal   = {Proceedings of the IEEE},
  volume    = {86},
  number    = {11},
  pages     = {2278--2324},
  year      = {1998},
  publisher = {IEEE}
}
```

📎 [Read the original paper (free PDF)](http://yann.lecun.com/exdb/publis/pdf/lecun-01a.pdf)

---

## 👤 Author

**Kislay** — B.Tech IT Student | ML & AI Enthusiast

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://www.linkedin.com/in/kislay-tinker)
[![GitHub](https://img.shields.io/badge/GitHub-KislayTinker-black)](https://github.com/KislayTinker)
[![LeetCode](https://img.shields.io/badge/LeetCode-450%2B%20Problems-orange)](https://leetcode.com/KislayTinker)

---

## 📜 License

This project is open source under the [MIT License](LICENSE).
