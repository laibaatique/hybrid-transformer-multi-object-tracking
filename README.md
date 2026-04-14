# Hybrid Multi-Object Tracking with Transformer-based Association

## Overview

This project explores a modular multi-object tracking (MOT) pipeline that incorporates a lightweight transformer-based association module into a traditional tracking-by-detection framework.

The system combines a pretrained RF-DETR detector, OSNet appearance embeddings, and a transformer-based association head that learns to match detections with existing tracks across frames. Instead of relying solely on hand-crafted matching costs, the transformer module predicts pairwise affinities between tracks and detections.

The goal of this work is to investigate whether a learned association mechanism can achieve competitive tracking performance while maintaining the simplicity and modularity of classical MOT pipelines.

## Pipeline

The tracking system consists of three main components:

### RF-DETR Detector

- Detects pedestrians in each frame
- Pretrained on COCO and further trained on CrowdHuman + MOT17

### OSNet Appearance Embeddings

- Extracts identity-aware feature embeddings
- Used for appearance-based tracking consistency

### Transformer Association Module

- Receives track tokens and detection tokens
- Uses self-attention to model relationships between them
- Predicts association scores for track-detection pairs

Final track assignment is performed using:

- Kalman Filter for motion prediction
- Hungarian algorithm for optimal assignment

## Baselines

To evaluate the learned association mechanism, the system is compared against two baselines that use the same detector and embeddings.

### IoU Baseline

A simple tracker that matches tracks and detections using bounding box overlap.

### DeepSORT-Style Baseline

A stronger baseline that combines appearance similarity with geometric matching.

## Dataset

Experiments are conducted on the MOT17 dataset, which contains crowded pedestrian scenes with annotated identities.

**Training sequences:**

- MOT17-02
- MOT17-04
- MOT17-05
- MOT17-09
- MOT17-10

**Validation sequences:**

- MOT17-11
- MOT17-13

## Evaluation Metrics

Tracking performance is evaluated using standard MOT metrics:

- **MOTA** – Multiple Object Tracking Accuracy
- **IDF1** – Identity F1 Score
- **HOTA** – Higher Order Tracking Accuracy
- ID Switches

The transformer-based association module improves substantially over an IoU-only tracker and achieves results comparable to the DeepSORT-style baseline.

## Technologies

- Python
- PyTorch
- Transformers
- Computer Vision
- Deep Learning
- Multi-Object Tracking

## Libraries

- PyTorch
- NumPy
- OpenCV
- TrackEval