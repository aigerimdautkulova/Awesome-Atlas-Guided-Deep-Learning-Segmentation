# Awesome-Atlas-Guided-Deep-Learning-Segmentation
Curated papers and resources on atlas-guided deep learning for medical image segmentation.

# Awesome Atlas-Guided Deep Learning Segmentation

Curated papers, code repositories, and resources on the use of anatomical atlases, probabilistic priors, spatial priors, and atlas-based constraints in deep learning for medical image segmentation.

## Motivation

Anatomical atlases provide useful spatial and structural prior information for medical image segmentation. In deep learning, atlases can be used as additional input channels, spatial probability maps, attention guidance, registration targets, loss constraints, or jointly learned representations.

This repository gathers papers and resources on atlas-guided deep learning methods for segmentation, with a focus on medical imaging.

---

## Taxonomy

* Atlas priors as network inputs
* Atlas priors in loss functions
* Atlas-guided attention mechanisms
* Atlas-aware graphical or constraint models
* Joint segmentation, registration, and atlas construction
* Conditional or subject-specific atlas generation
* Multi-atlas and boundary-aware segmentation

---

## Reviews

### High-resolution Atlasing and Segmentation of the Subcortex: Review and Perspective on Challenges and Opportunities Created by Machine Learning

**Paper:** https://www.sciencedirect.com/science/article/pii/S1053811922007315

Reviews high-resolution subcortical atlasing and segmentation, highlighting challenges and opportunities introduced by machine learning.

---

## Atlas Priors as Network Inputs

### Supervised Domain Adaptation for Automatic Sub-cortical Brain Structure Segmentation with Minimal User Interaction

**Paper:** https://www.sciencedirect.com/science/article/pii/S1361841518303839  
**Code:** https://github.com/NIC-VICOROB/sub-cortical_segmentation

Uses registered probabilistic atlas priors as spatial input features for CNN-based segmentation of subcortical brain structures.

---

### AssemblyNet: A Large Ensemble of CNNs for 3D Whole Brain MRI Segmentation

**Paper:** https://www.sciencedirect.com/science/article/pii/S1053811920305127  
**Code:** https://github.com/volBrain-net/AssemblyNet

Uses a registered atlas prior as an additional input channel for 3D whole-brain MRI segmentation.

---

## Atlas Priors in Loss Functions

### Medical Image Segmentation with Deep Atlas Prior

**Paper:** https://ieeexplore.ieee.org/document/9455423

Introduces a deep atlas prior loss that guides segmentation training using probabilistic atlas information.

---

## Atlas-Aware Constraint Models

### Atlas-Aware ConvNet for Accurate yet Robust Anatomical Segmentation

**Paper:** https://arxiv.org/abs/2102.01256

Incorporates probabilistic atlas priors as explicit constraints through an atlas-aware module built on a locally connected conditional random field.

---

## Atlas-Guided Attention

### BAGAU-Net: Brain Atlas Guided Attention U-Net for White Matter Hyperintensity Segmentation

**Paper:** https://arxiv.org/abs/2010.09586  
**Code:** https://github.com/Ericzhang1/BAGAU-Net

Uses a registered brain atlas to guide attention mechanisms for white matter hyperintensity segmentation from FLAIR and T1 MRI.

---

## Joint Segmentation, Registration, and Atlas Construction

### Atlas-ISTN: Joint Segmentation, Registration and Atlas Construction with Image-and-Spatial Transformer Networks

**Paper:** https://arxiv.org/abs/2012.10533  
**Code:** https://github.com/biomedia-mira/atlas-istn

Jointly learns segmentation and registration while constructing a population-derived atlas from 2D or 3D image data.

---

## Conditional Atlas Generation

### CAS-Net: Conditional Atlas Generation and Brain Segmentation for Fetal MRI

**Paper:** https://arxiv.org/abs/2205.08239

Generates a conditional atlas and registers it to the target fetal MRI for atlas-guided brain segmentation.

---

## Multi-Atlas and Boundary-Aware Segmentation

### C2BA-UNet: A Context-Coordination Multi-Atlas Boundary-Aware UNet-like Method for PET/CT Images Based Tumor Segmentation

**Paper:** https://pubmed.ncbi.nlm.nih.gov/36549193/

Uses multi-atlas contextual information and boundary-aware learning for tumor segmentation in PET/CT images.

---

## Contributing

Suggestions are welcome. If you know relevant papers or code repositories related to atlas-guided deep learning segmentation, feel free to open an issue or pull request.
