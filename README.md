# MiniShakespeare-LLM

A small decoder-only LLM built from scratch in PyTorch and trained on Tiny Shakespeare.

- **Tokenizer:** byte-level BPE, implemented from scratch (1024-token vocab)
- **Model:** RMSNorm, RoPE, grouped-query attention, SwiGLU, tied embeddings

## Run

```bash
pip install -r requirements.txt
jupyter notebook mini_shakespeare_llm.ipynb
```

Run all cells top to bottom. Training writes `minillm.pt`. The last section stages `hf_export/` for Hugging Face (set `PUSH = True` and your `REPO_ID` to upload).
