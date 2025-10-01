# Acoustic Event Classification using BCResNet40

## 📌 Project Overview
This project focuses on **acoustic event detection and classification**, inspired by the **DCASE 2022 Challenge**.  
We explored multiple deep learning architectures for environmental sound recognition and experimented with different approaches based on insights from selected research papers.

## 📊 Dataset
- We used the **DCASE 2022 dataset** as our primary reference.  
- Dataset link: [Zenodo DCASE 2022](https://zenodo.org/records/6337421)  
- Challenge site: [DCASE 2024 Task](https://dcase.community/challenge2024/task-data-efficient-low-complexity-acoustic-scene-classification)  
- The dataset contains recordings spanning **10 different sound event classes**.  

## 🎨 Data Preprocessing
- All `.wav` audio files were converted to **Mel-spectrogram images (.png)** for use as model input.  
- **Parameters used for preprocessing**:
  - Sampling rate: 32,000 Hz  
  - Short-time Fourier transform (STFT):
    - FFT size: 4096  
    - Window length: 3072  
    - Hop length: 500  
  - Mel-spectrogram:
    - Number of Mel bands: 256  
    - Converted to log-scale (dB)  
  - Image size: 224 x 224 pixels  
  - Colormap: viridis  
  - Axis removed for clean image input  

These images were then used as input to our deep learning models for training and evaluation.

## 🔬 Research Insights
- After reviewing research papers ([Auzanneau et al., DCASE 2024 Technical Report](https://dcase.community/documents/challenge2024/technical_reports/DCASE2024_Auzanneau_6_t1.pdf), [Arxiv Paper](https://arxiv.org/pdf/2309.08200)), we found that **BC-ResNet** and **SepNet** architectures generally achieve strong results for acoustic event detection.  
- In our experiments, **BCResNet40 outperformed other models** on this dataset.  
- We further trained and fine-tuned BCResNet40 to improve performance.

## 🏆 Results
- Maximum test accuracy achieved: **60.71%**  
- Loss: **0.793**  
- **BCResNet40** gave the best accuracy compared to BC-ResNet and SepNet.  

## ⚙️ Future Work
- Explore additional lightweight models suitable for on-device deployment.  
- Apply data augmentation techniques to improve generalization.  
- Extend the system for real-time sound classification applications.

## 📖 References
- DCASE 2022 Dataset: [Zenodo](https://zenodo.org/records/6337421)  
- DCASE Challenge Site: [DCASE 2024](https://dcase.community/challenge2024/task-data-efficient-low-complexity-acoustic-scene-classification)  
- Auzanneau et al., DCASE 2024 Technical Report: [PDF Link](https://dcase.community/documents/challenge2024/technical_reports/DCASE2024_Auzanneau_6_t1.pdf)  
- Arxiv Paper: [PDF Link](https://arxiv.org/pdf/2309.08200)
