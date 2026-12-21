# LLM Tools & Patterns Reference

## RAG pattern (FAISS + embeddings)

```python
import faiss
import numpy as np

class VectorStore:
    def __init__(self, dim: int):
        self.index = faiss.IndexFlatIP(dim)  # inner product = cosine if normalized
        self.documents: list[str] = []

    def add(self, texts: list[str], embeddings: np.ndarray):
        faiss.normalize_L2(embeddings)
        self.index.add(embeddings)
        self.documents.extend(texts)

    def search(self, query_embedding: np.ndarray, top_k: int = 5) -> list[str]:
        faiss.normalize_L2(query_embedding)
        _, indices = self.index.search(query_embedding, top_k)
        return [self.documents[i] for i in indices[0] if i != -1]
```

## When to use RAG vs fine-tuning

| Need | Approach |
|------|----------|
| Fresh/changing data | RAG |
| Domain style/format | Fine-tuning |
| Cost-sensitive inference | Fine-tuning |
| Factual grounding | RAG |
| Latency-critical | Fine-tuned small model |
