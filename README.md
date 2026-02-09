# Gemma 3 Phishing LLM Training Showcase

[![Hugging Face Adapter](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Adapter-blue)](https://huggingface.co/briankkogi/gemma3-phishing-main-v1)
[![Hugging Face Merged](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Merged%20BF16-blue)](https://huggingface.co/briankkogi/gemma3-phishing-v1-bf16)
[![Comparison Report](https://img.shields.io/badge/Report-Sanitized-green)](./comparison_report_sanitized.json)

## Overview

This repository is a showcase of an end to end LLM fine-tuning workflow for phishing email classification with Gemma 3.

It intentionally includes only model links, benchmark outputs and sanitized evaluation artifacts (no training or inference source code).

## Published Artifacts

| Artifact | Link | Notes |
|---|---|---|
| LoRA Adapter (v1) | [briankkogi/gemma3-phishing-main-v1](https://huggingface.co/briankkogi/gemma3-phishing-main-v1) | Main fine-tuned adapter model card and details |
| Merged BF16 Model | [briankkogi/gemma3-phishing-v1-bf16](https://huggingface.co/briankkogi/gemma3-phishing-v1-bf16) | Deployment ready merged checkpoint |
| Sanitized Comparison Report | [comparison_report_sanitized.json](./comparison_report_sanitized.json) | Aggregate metrics only (no raw email snippets) |

## V1 Results (Training Run)

### Validation

- Accuracy: `0.993718`
- Phishing Precision: `0.996904`
- Phishing Recall: `0.986217`
- Phishing F1: `0.991532`
- Confusion: `TP=644, TN=1096, FP=2, FN=9`

### Test

- Accuracy: `0.991443`
- Phishing Precision: `0.989297`
- Phishing Recall: `0.987786`
- Phishing F1: `0.988541`
- Confusion: `TP=647, TN=1091, FP=7, FN=8`

## Base vs Adapter (200-Sample Comparison)

| Metric | Base Gemma-3-4b-it | Fine-Tuned Adapter |
|---|---:|---:|
| Accuracy | `0.7350` | `0.9950` |
| Phishing Precision | `0.5556` | `1.0000` |
| Phishing Recall | `0.9848` | `0.9848` |
| Phishing F1 | `0.7104` | `0.9924` |
| False Positives | `52` | `0` |
| False Negatives | `1` | `1` |

## Visual Performance Snapshot

### Core Metrics (Base vs Adapter)

![Core Metrics](./assets/base_vs_adapter_metrics.png)

### Error Profile (False Positives / False Negatives)

![Error Profile](./assets/base_vs_adapter_errors.png)

### Improvement Deltas (Adapter - Base)

![Improvement Deltas](./assets/base_vs_adapter_deltas.png)

All visuals are generated from sanitized aggregate metrics in `comparison_report_sanitized.json` using MATLAB.

## Capabilities Demonstrated

- Dataset preparation and task framing for binary phishing classification
- LoRA fine-tuning of Gemma 3
- Adapter-to-merged model workflow (BF16)
- Structured evaluation and model comparison
- Reproducible cloud GPU workflow (Modal + Hugging Face)

## Privacy and Scope

- This repository contains sanitized evaluation artifacts only.
- No raw email content snippets are included.
- The model is intended as an assistive classifier, not a standalone security control.
