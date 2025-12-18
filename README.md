# 🖼️ Image Captioning System  (CPU + GPU Optimized)
# VISION2TEXT

An end-to-end **Image Captioning system** that generates natural language descriptions for images using **Computer Vision + Natural Language Processing**.

This project implements **two separate models**:
- ⚡ **CPU-friendly lightweight model** (edge / low-resource inference)
- 🚀 **GPU-based state-of-the-art model** (high-accuracy, research-grade)

Both models are designed to produce **comparable qualitative captions** while optimizing for **different deployment constraints**.

---

## 📌 Motivation

Although modern multimodal LLMs can caption images, they act as **black-box generalists**.  
This project focuses on:
- Understanding **encoder–decoder architectures**
- Designing **domain-controllable and deployable models**
- Exploring **engineering trade-offs** between performance, cost, and latency

---

## 🧠 Architecture Overview
Image
↓
Vision Encoder (CNN / ViT)
↓
Feature Embedding
↓
Text Decoder (LSTM / Transformer)
↓
Generated Caption

---

## 🔧 Models Implemented

### 1️⃣ CPU-Friendly Model (Lightweight)

**Purpose:**  
Optimized for **CPU inference**, edge devices, and low-latency environments.

**Architecture**
- Encoder: MobileNetV2 / EfficientNet-B0 (pretrained)
- Decoder: Single-layer LSTM
- Embedding Size: 256
- Hidden Size: 512

**Characteristics**
- Fast inference (< 1 sec per image on CPU)
- Small memory footprint
- Suitable for deployment without GPUs

---

### 2️⃣ GPU-Based State-of-the-Art Model

**Purpose:**  
High-quality captions using modern architectures and larger datasets.

**Architecture**
- Encoder: Vision Transformer (ViT) / EfficientNet-B4
- Decoder: Transformer-based decoder with attention
- Beam Search decoding
- Mixed-precision training (FP16)

**Characteristics**
- Higher BLEU and CIDEr scores
- Handles complex scenes and multiple objects
- Designed for cloud or GPU inference

---

## 📊 Dataset

| Dataset | Usage |
|------|------|
| Flickr8k | CPU model training |
| Flickr30k | Optional fine-tuning |
| MS COCO | GPU/SOTA model training |

All datasets are preprocessed with:
- Tokenization
- Vocabulary building
- Padding & masking
- Image normalization

---

## 📈 Evaluation Metrics

- BLEU-1, BLEU-2, BLEU-3, BLEU-4
- CIDEr (GPU model)
- Qualitative caption comparison
- Failure case analysis

---

## ⚙️ Deployment

- Backend: **FastAPI**
- Two endpoints:
  - `/caption/cpu` → CPU-optimized model
  - `/caption/gpu` → GPU-based model
- ONNX export for CPU model
- Docker-ready for cloud deployment

---


