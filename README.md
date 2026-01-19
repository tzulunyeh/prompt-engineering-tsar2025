# TSAR 2025 Prompt Engineering

Prompt engineering experiments for text simplification using Google Gemini API.

## Overview

This project explores **4 prompt engineering strategies** for the TSAR 2025 (Text Simplification and Accessibility Research) shared task. The goal is to simplify text to target CEFR levels (A1-C2) using LLMs.

## Strategies

| Strategy | Description |
|----------|-------------|
| **Baseline** | Simple instruction with CEFR level |
| **One-shot** | Single example demonstration |
| **Few-shot** | Multiple examples for better context |
| **Chain-of-Thought** | Step-by-step reasoning approach |

## Files

- `team3_prompt_engineering.py` - Marimo notebook with experiments
- `team3_prompt_engineering.json` - Evaluation results
- `team3_prompt_engineering.csv` - Results in tabular format
- `team3_prompt_engineering.html` - Visual report

## Tech Stack

- **LLM**: Google Gemini 2.0 Flash
- **Framework**: Marimo (reactive notebook)
- **Evaluation**: BERTScore, BLEU, SARI

## Author

Tzu-Lun Yeh
