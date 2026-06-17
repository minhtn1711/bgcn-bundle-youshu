# BGCN Bundle Recommendation on Youshu

This repository contains an experimental pipeline for **Bundle Recommendation** using **BGCN** on the **Youshu** dataset.  
The experiment was implemented and executed on **Kaggle GPU T4**.

---

## 1. Overview

**BGCN** stands for **Bundle Graph Convolutional Network**.  
It is a graph-based recommendation model designed for the **bundle recommendation** task.

Instead of recommending single items, the model recommends a **bundle**, where each bundle contains multiple items.

The main goal of this project is to run a complete bundle recommendation pipeline:

```text
Youshu Dataset → BGCN Model → Training → Evaluation → Top-K Bundle Recommendation
