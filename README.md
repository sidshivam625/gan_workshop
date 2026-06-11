# 🎨 GANs Workshop: From Scratch PyTorch GAN & StyleGAN3 Shoe Customizer

Welcome to the **Generative Adversarial Networks (GANs) Workshop** repository! This project is designed for learning, demonstration, and hands-on experimentation with generative models. It covers the full spectrum of GANs: from building and training a basic vanilla GAN from scratch using **PyTorch** on the MNIST dataset, to training and navigating a state-of-the-art **StyleGAN3** model on a custom shoes dataset for latent space exploration and semantic customization.

---

## 🌟 Project Highlights

- **Basic GAN from Scratch (PyTorch)**: Implement a Generator and Discriminator from first principles using PyTorch. Train it on the MNIST digits dataset, log losses, and visualize fakes with TensorBoard.
- **StyleGAN3 on Custom Shoes**: Preprocess, format, and train NVIDIA's state-of-the-art StyleGAN3 model on a custom shoes dataset.
- **Latent Space Navigation**: Dive into the mathematical concepts of PCA, Eigenvalues, and Eigenvectors using **Semantic Factorization (SeFa)** to isolate independent control directions (e.g., shoe height, texture, and style).
- **Interpolation Studio**: Visualize morphing between designs using Linear and Spherical (Slerp) interpolation techniques to generate smooth loop videos.
- **Interactive Web App Demonstration**: A beginner-friendly local web application (Flask backend + Vanilla HTML/CSS/JS frontend) to showcase real-time shoe generation.
- **Production-Ready Roadmap**: A complete full-stack architecture design plan (React, FastAPI, Celery, Redis) for a scalable deployment.

---

## 📁 Repository Structure

```directory
gan_workshop/
├── GAN_Tutorial_Complete.ipynb      # 📓 From-scratch Vanilla GAN on MNIST (PyTorch)
├── GAN_Clean.ipynb                  # 📓 Clean template version of the MNIST GAN
├── stylegan3 training.ipynb         # 📓 StyleGAN3 data preparation, configs, and training
├── stylegan3_shoe_customizer.ipynb  # 📓 Interactive StyleGAN3 latent space & PCA/SeFa explorer
├── WORKSHOP_GUIDE.md                # 📄 Guide: Zero-complexity HTML/CSS/JS + Flask Web App
├── STYLEGAN3_NOTEBOOK_GUIDE.md      # 📄 Reference sheet for StyleGAN3 parameters & presets
├── ARCHITECTURE_PLAN.md             # 📄 Production-grade full-stack architecture plan
├── network-snapshot-001000.pkl      # 🧠 Pre-trained StyleGAN3 shoe model checkpoint weights
└── README.md                        # 📄 This main documentation page
```

---

## 🚀 Getting Started

### 📋 Prerequisites
Make sure you have a CUDA-compatible GPU for training models (especially StyleGAN3).

```bash
# Clone the repository (if downloading locally)
git clone https://github.com/sidshivam625/gan_workshop.git
cd gan_workshop
```

### 1️⃣ Part 1: Build a GAN from Scratch (MNIST)
Open [GAN_Tutorial_Complete.ipynb](file:///c:/Users/skmis/Desktop/Anvil%20PS/gan_workshop/GAN_Tutorial_Complete.ipynb) in Jupyter, VS Code, or import it to Kaggle/Colab.
* **Objective**: Understand the adversarial game between the Generator ($G$) and the Discriminator ($D$).
* **Features**:
  * Customizable layer sizes, activation slopes, and dropouts.
  * Real-time loss logging and image generation visualizer.
  * Advanced training metrics tracked through TensorBoard.

### 2️⃣ Part 2: Train StyleGAN3 on Custom Shoes
Open [stylegan3 training.ipynb](file:///c:/Users/skmis/Desktop/Anvil%20PS/gan_workshop/stylegan3%20training.ipynb) to begin training.
* **Objective**: Prepare a custom image dataset (automatically crop, resize to power-of-2 square, and zip) and run StyleGAN3 training.
* **Key Presets (explained in [STYLEGAN3_NOTEBOOK_GUIDE.md](file:///c:/Users/skmis/Desktop/Anvil%20PS/gan_workshop/STYLEGAN3_NOTEBOOK_GUIDE.md))**:
  * **Fast Test**: `--cfg stylegan3-t --batch 16 --kimg 100` (Quick verification)
  * **Balanced Quality**: `--cfg stylegan3-r --batch 32 --kimg 5000` (Decent results)
  * **Best Quality**: `--cfg stylegan3-r --batch 64 --kimg 25000 --aug ada --mirror 1` (High fidelity)

### 3️⃣ Part 3: Latent Space Customizer & Interpolation
Open [stylegan3_shoe_customizer.ipynb](file:///c:/Users/skmis/Desktop/Anvil%20PS/gan_workshop/stylegan3_shoe_customizer.ipynb) to inspect and edit your models.
* **Objective**: Learn how coordinates in the Latent Space map to visual features.
* **Features**:
  * **SeFa (Semantic Factorization)**: Math-heavy eigendecomposition of weights to extract semantic editing directions. 
  * **Customizer Sliders**: Independently adjust the shape, texture, and style of generated shoes.
  * **Interpolation Studio**: Render transitions ($z_a \to z_b$) using Spherical Linear Interpolation (`slerp`) and export as MP4 videos.

---

## 🎨 Interactive Workshop Demo App

Following [WORKSHOP_GUIDE.md](file:///c:/Users/skmis/Desktop/Anvil%20PS/gan_workshop/WORKSHOP_GUIDE.md), you can spin up a simple web dashboard to showcase your shoe generator to non-technical audiences:

```
                  ┌──────────────────────┐
                  │  HTML5/CSS3/JS Web   │
                  │       Frontend       │
                  └──────────┬───────────┘
                             │ POST /generate (seed, truncation)
                             ▼
                  ┌──────────────────────┐
                  │ Flask Python Backend │
                  └──────────┬───────────┘
                             │ Runs model inference
                             ▼
                  ┌──────────────────────┐
                  │   StyleGAN3 Model    │
                  │   (.pkl checkpoint)  │
                  └──────────────────────┘
```

### 🏃 Running the Web App locally:
1. Navigate to the backend directory, install requirements and run the Flask server:
   ```bash
   pip install Flask flask-cors torch pillow numpy
   python app.py
   ```
2. Open the frontend `index.html` file in any browser, input a random seed (0-10000), adjust the truncation slider, and click **Generate**!

---

## 🧠 Key Generative Concepts Covered

| Concept | Description |
| :--- | :--- |
| **Latent Vector ($Z$)** | A 512-dimensional random noise vector acting as the "DNA code" of a generated shoe. |
| **Disentangled Space ($W$)** | The intermediate latent space in StyleGAN where factors of variation are separated, permitting style edits. |
| **Truncation ($\psi$)** | The quality-creativity tradeoff scale. Lower values (e.g. 0.5) produce safe, realistic designs; higher values (e.g. 1.0) allow wild variations. |
| **Slerp (Spherical Interpolation)** | Traversal along the surface of a multi-dimensional sphere, ensuring smooth morphs between designs without artifact distortion. |
| **PCA / Eigenvectors** | Discovered principal axes of variation, enabling independent controls for height, sporty structure, or color palette. |

---

## 📚 Educational Credits & Resources
- **StyleGAN3 Official Implementation**: [NVlabs/stylegan3](https://github.com/NVlabs/stylegan3)
- **SeFa Paper**: *Closed-Form Factorization of Latent Semantics in GANs* (Shen & Zhou)
- **PyTorch Documentation**: [pytorch.org](https://pytorch.org/)

Happy generating! 👟✨
