# wheat-disease-classification-pytorch
Comparing ResNet18 and EfficientNet-B0 for 5-class wheat disease classification using transfer learning with frozen backbones in PyTorch
# 🌾 Comparing ResNet18 and EfficientNet-B0 for Wheat Disease Classification
*An Independent Computer Vision Study Using Transfer Learning with Frozen Backbones in PyTorch*

## 📌 Project Overview
This project evaluates the effectiveness of pre-trained deep convolutional neural networks (**ResNet18** and **EfficientNet-B0**) for 5-class wheat disease classification using PyTorch. By keeping feature extraction backbones completely frozen, this benchmark explores resource-efficient transfer learning for precision agriculture.

## 📊 Dataset Details
- **Total Images:** 1,603 original images (1,475 unique images after duplicate filtering)
- **Classes (5):** `BlackPoint`, `FusariumFootRot`, `HealthyLeaf`, `LeafBlight`, `WheatBlast`
- **Data Split:** 80% Train | 10% Validation | 10% Test (Stratified)
- **Input Dimensions:** 224 × 224 pixels (RGB)

## ⚙️ Experimental Setup
- **Framework:** PyTorch & torchvision
- **Preprocessing:** ImageNet normalization, Random Horizontal Flips ($p = 0.5$)
- **Backbones:** Frozen ImageNet weights (`ResNet18` & `EfficientNet-B0`)
- **Optimizer:** AdamW ($\text{lr} = 0.001$)
- **Loss Function:** CrossEntropyLoss
- **Batch Size:** 16
- **Training Strategy:** Max 20 epochs on CPU with Early Stopping (Patience = 5 based on validation loss)

## 📈 Results & Findings
Both models achieved **97.30% test accuracy** (144/148 correctly classified images). 

- **ResNet18:** Exhibited smoother validation convergence and higher stability epoch-over-epoch.
- **EfficientNet-B0:** Learned slightly faster in early epochs but showed minor validation oscillations.
- **Error Analysis:** Both models achieved 100% accuracy on `FusariumFootRot` and `WheatBlast`. ResNet18 performed slightly better on `BlackPoint` and `HealthyLeaf`, whereas EfficientNet-B0 performed better on `LeafBlight`.

## 🛠️ How to Run
1. Clone this repository:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/wheat-disease-classification-pytorch.git](https://github.com/YOUR_USERNAME/wheat-disease-classification-pytorch.git)
