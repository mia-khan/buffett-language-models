# 📈 Buffett Language Models — Financial Text Generation

Comparative study of language models trained on Warren Buffett's shareholder letters, exploring dictionary-based, embedding-based, and Transformer approaches for financial text generation.

## Highlights

- **3 Model Architectures**: Dictionary (n-gram), PyTorch embedding model, and Transformer
- **Perplexity Evaluation**: Quantitative comparison across all architectures
- **Memorization vs. Generalization**: Analysis of how each model handles seen vs. unseen text
- **Financial Writing Style**: Predictive modeling of Buffett's distinctive prose

## Results Summary

| Model | Approach | Strengths |
|-------|----------|-----------|
| Dictionary (n-gram) | Frequency-based | Fast, accurate on training-like text, best perplexity |
| Embedding Model | PyTorch learned embeddings | Learns semantic relationships, more creative outputs |
| Transformer | Attention-based | Best generalization, captures long-range dependencies |

## Key Findings

- **Dictionary models** excel at reproducing training text but fail on novel inputs
- **Embedding models** balance creativity with coherence
- **Transformer models** generalize best but require more compute and tuning

## Quick Start

```bash
# Install dependencies
pip install torch numpy matplotlib jupyter

# Run the notebook
jupyter notebook assignment_3.ipynb
```

## Project Structure

```
buffett-language-models/
├── assignment_3.ipynb      # Main notebook with all experiments
├── WarrenBuffet.txt        # Training corpus (Buffett letters)
└── README.md
```

## Technologies

Python • PyTorch • NumPy • Matplotlib • Jupyter

## Author

**Mia Khan** — CS 6120 NLP, 2025

