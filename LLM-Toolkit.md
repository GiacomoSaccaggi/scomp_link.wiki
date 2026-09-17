# LLM Toolkit

The LLM Toolkit (`scomp_link/llm/`) provides end-to-end large language model workflows — fine-tuning, building transformers from scratch, GGUF quantization, RAG pipelines, model merging, evaluation, data processing, and serving. All heavy dependencies are optional: `pip install scomp-link[llm]`.

Added in **v2.3.0**.

---

## Architecture

```
scomp_link/llm/
├── core/               # FineTuner, TransformerBuilder, configs
├── training/           # LoRA/QLoRA/full training, GPT from scratch
├── data/               # DatasetFormatter, TextDeduplicator, TextFilter
├── evaluation/         # BLEUScore, ROUGEScore, NGramAnalyzer, TextQualityMetrics
├── rag/                # RAGPipeline, code-aware chunking, ChromaDB, guardrails
├── serving/            # ModelConverter, InferenceServer, ModelMerger, LocalEmbedder
└── dsl.py              # Pipeline DSL steps (>> operator)
```

Everything integrates with scomp-link's existing CLI, MCP server, DSL, and `.scomp` artifact format.

---

## Fine-Tuning

Three methods, all through the same `FineTuner` interface:

### LoRA (Low-Rank Adaptation)

Freezes the base model and trains small rank-decomposed matrices. Fast, memory-efficient, and the default choice for most fine-tuning tasks.

```python
from scomp_link.llm import FineTuner

ft = FineTuner("meta-llama/Llama-3-8B", method="lora", lora_r=16, lora_alpha=32)
result = ft.train("alpaca.json", epochs=3, batch_size=4, gradient_accumulation_steps=8)
ft.merge_and_save("./merged")
```

**Key parameters:** `lora_r` (rank, typically 8-64), `lora_alpha` (scaling, usually 2x rank), `lora_dropout` (regularization, 0.05 default).

### QLoRA (Quantized LoRA)

Same as LoRA but loads the base model in 4-bit precision. Cuts VRAM requirements roughly in half — makes 7B models trainable on consumer GPUs (24GB).

```python
ft = FineTuner("meta-llama/Llama-3-8B", method="qlora")
result = ft.train("alpaca.json", epochs=3)
```

Requires `bitsandbytes`.

### Full Fine-Tuning

Updates all model parameters. Best quality but needs the most VRAM and time. Use for small models or when you have the hardware.

```python
ft = FineTuner("gpt2", method="full")
result = ft.train("data.json", epochs=5, learning_rate=5e-5)
```

### Training Tips

- **Gradient accumulation**: Set `gradient_accumulation_steps=8` with `batch_size=4` to simulate batch size 32 on limited VRAM.
- **Mixed precision**: `fp16=True` (NVIDIA) or `bf16=True` (Ampere+) for 2x throughput.
- **Sequence length**: `max_seq_length=2048` by default. Longer sequences need more memory — scale down batch size accordingly.
- **Data format**: JSON array of `{"instruction": "...", "input": "...", "output": "..."}` (Alpaca format), or use `DatasetFormatter` to convert.

---

## Building Transformers from Scratch

Train a GPT-style model on your own corpus — useful for domain-specific language models, educational purposes, or research.

```python
from scomp_link.llm import TransformerBuilder, TransformerConfig

config = TransformerConfig(
    vocab_size=32000,
    n_layers=12,
    n_heads=12,
    d_model=768,
    d_ff=3072,
    max_seq_length=1024,
    dropout=0.1,
    rope=True,          # Rotary Position Embeddings
    kv_cache=True,       # Key-Value cache for fast inference
)

builder = TransformerBuilder(config)
builder.train("corpus.txt", epochs=10, batch_size=32, learning_rate=3e-4)
builder.save("my_gpt.scomp")
```

Architecture: decoder-only transformer with pre-norm (RMSNorm), RoPE positional encoding, and SwiGLU activation. KV-cache enables efficient autoregressive generation.

---

## GGUF Quantization

Convert HuggingFace models to GGUF format for efficient local inference with llama.cpp.

```python
from scomp_link.llm import ModelConverter

mc = ModelConverter("./merged")
mc.to_gguf(quantization="Q4_K_M")
```

### Quantization Levels

15 levels from smallest to largest:

| Level | Bits/Weight | Quality | Use Case |
|-------|------------|---------|----------|
| `IQ2_XXS` | ~2.0 | Low | Extreme compression |
| `IQ2_XS` | ~2.1 | Low | Extreme compression |
| `IQ2_S` | ~2.3 | Low-Med | Edge devices |
| `IQ2_M` | ~2.5 | Medium | Edge devices |
| `Q2_K` | ~2.6 | Medium | Mobile |
| `Q3_K_S` | ~3.0 | Medium | Constrained hardware |
| `Q3_K_M` | ~3.4 | Medium-Good | Budget servers |
| `Q3_K_L` | ~3.6 | Good | Budget servers |
| `Q4_0` | ~4.0 | Good | General use |
| `Q4_K_S` | ~4.3 | Good | General use |
| `Q4_K_M` | ~4.5 | Very Good | **Recommended default** |
| `Q5_K_S` | ~5.3 | Very Good | Quality-first |
| `Q5_K_M` | ~5.5 | Excellent | Quality-first |
| `Q8_0` | ~8.0 | Near-lossless | Research |
| `f16` | 16.0 | Lossless | Full precision |

### Resource Estimation

```python
mc.estimate_resources("Q4_K_M")
# → {"vram_gb": 5.2, "disk_gb": 4.1, "recommended_ram_gb": 8}
```

---

## RAG Pipeline

Build retrieval-augmented generation with code-aware chunking, hybrid retrieval, and prompt injection guardrails.

```python
from scomp_link.llm import RAGPipeline

rag = RAGPipeline(
    embedding_model="nomic-embed-text-v1.5",
    chunk_strategy="code_aware",
    vector_store="chromadb",
)

rag.add_documents(["docs/api.md", "src/main.py", "config.yaml"])
results = rag.query("How do I configure the database?", top_k=5, guardrails=True)
```

### Code-Aware Chunking

Standard text splitters break code mid-function or mid-class. The code-aware chunker understands:

- **Python**: AST-based splitting — keeps functions, classes, and docstrings intact
- **YAML**: splits at top-level keys, preserves nested structure
- **Markdown**: splits at headings, keeps sections together
- **SQL**: splits at statement boundaries (CREATE, SELECT, INSERT)

### Prompt Injection Guardrails

When `guardrails=True`, the pipeline scans retrieved chunks and user queries for:
- Instruction override attempts ("ignore previous instructions...")
- Role manipulation ("you are now a...")
- Data exfiltration patterns

Detected injections are logged and optionally blocked.

### LocalEmbedder

12 built-in model profiles with Matryoshka dimension support:

```python
from scomp_link.llm import LocalEmbedder

embedder = LocalEmbedder("nomic-embed-text-v1.5", dimensions=256)
vectors = embedder.embed(["Hello world", "Ciao mondo"])
```

Profiles include Qwen3-Embedding, E5-large-v2, BGE-base-en, Nomic-embed-text, Jina-embeddings-v5, and more.

---

## Model Merging

Combine multiple fine-tuned models without additional training.

```python
from scomp_link.llm import ModelMerger

merger = ModelMerger("base_model")
merged = merger.merge(
    models=["chat_model", "code_model"],
    method="ties",
    weights=[0.6, 0.4],
)
merged.save("./merged_model")
```

### Methods

| Method | How It Works | Best For |
|--------|-------------|----------|
| **Linear** | Weighted average of all parameters | Simple, fast |
| **SLERP** | Spherical interpolation on unit hypersphere | Two models, smooth blending |
| **TIES** | Trim → Elect Sign → Merge (resolves parameter conflicts) | Multiple models, conflict resolution |
| **DARE** | Drop and Rescale (sparsifies task vectors) | Multiple models, preserving base knowledge |

TIES (Yadav et al. 2023) and DARE (Yu et al. 2023) are state-of-the-art merging strategies that handle conflicting parameter updates from different fine-tuning runs.

---

## Evaluation Metrics

### TextQualityMetrics (all-in-one)

```python
from scomp_link.llm import TextQualityMetrics

report = TextQualityMetrics.evaluate(
    generated=["The cat sat on the mat."],
    references=["A cat was sitting on the mat."],
)
```

Returns: `bleu`, `rouge_1`, `rouge_2`, `rouge_l`, `self_bleu`, `distinct_1`, `distinct_2`, `zipf_coefficient`.

### Individual Metrics

| Class | What it measures |
|-------|-----------------|
| `BLEUScore` | N-gram precision (translation quality) |
| `ROUGEScore` | N-gram recall (summarization quality) |
| `NGramAnalyzer` | Diversity metrics: distinct-n, self-BLEU, Zipf coefficient |

```python
from scomp_link.llm.evaluation import BLEUScore, ROUGEScore, NGramAnalyzer

bleu = BLEUScore.compute(hypothesis="the cat sat", reference="a cat sat")
rouge = ROUGEScore.compute(hypothesis="the cat sat", reference="a cat sat")
diversity = NGramAnalyzer.distinct_n(texts, n=2)
self_bleu = NGramAnalyzer.self_bleu(texts)
zipf = NGramAnalyzer.zipf_coefficient(texts)
```

### Formulas

You can render evaluation formulas in HTML reports with the new `add_math` method:

```python
report.add_math(r'\text{BLEU} = \text{BP} \cdot \exp\left(\sum_n w_n \log p_n\right)', title='BLEU Score')
```

---

## Data Processing

### DatasetFormatter

Convert between LLM dataset formats:

| Source | Target |
|--------|--------|
| Alpaca | ChatML |
| ShareGPT | Llama |
| OpenAI | Plain |

```python
from scomp_link.llm import DatasetFormatter

formatter = DatasetFormatter()
formatter.convert("alpaca.json", "train.jsonl", source="alpaca", target="chatml")
```

### TextDeduplicator

- **SHA-256**: exact match deduplication (fast, O(n))
- **MinHash LSH**: fuzzy deduplication with configurable threshold (catches near-duplicates)

```python
from scomp_link.llm import TextDeduplicator

dedup = TextDeduplicator(method="minhash", threshold=0.8)
clean = dedup.deduplicate(texts)
```

### TextFilter

Filter low-quality text by length, language detection, perplexity, repetition, and custom rules.

---

## Inference Server

Serve models locally with a Flask REST API:

```python
from scomp_link.llm import InferenceServer

server = InferenceServer("./merged", load_in_4bit=True)
server.run(host="0.0.0.0", port=8080)
```

**Endpoints:**
- `POST /generate` — generate text from a prompt
- `GET /health` — server status

```bash
# Or via CLI
scomp-link llm serve --model ./merged --port 8080
```

---

## CLI Commands

```bash
scomp-link llm finetune --model <hf_id> --method lora --data train.json --epochs 3
scomp-link llm convert --model ./merged --quantization Q4_K_M
scomp-link llm scratch --config model.yaml --data corpus.txt --epochs 10
scomp-link llm estimate --model ./merged --quantization Q4_K_M
scomp-link llm evaluate --generated output.txt --references ref.txt
scomp-link llm dedup --data corpus.txt --method ngram --threshold 0.8
scomp-link llm merge --base base_model --models m1,m2 --method ties
scomp-link llm serve --model ./merged --port 8080
scomp-link llm format --input data.json --output out.jsonl --source alpaca --target chatml
```

---

## Pipeline DSL

```python
from scomp_link.llm.dsl import LLMFineTuneStep, LLMConvertStep, LLMSaveStep

chain = (
    LLMFineTuneStep("meta-llama/Llama-3-8B", method="lora", dataset="data.json")
    >> LLMConvertStep(quantization="Q4_K_M")
    >> LLMSaveStep("model.scomp")
)
chain.run()
```

Available steps: `LLMFineTuneStep`, `LLMConvertStep`, `LLMSaveStep`, `LLMEvalStep`, `LLMFormatStep`, `LLMDedupStep`, `LLMMergeStep`, `LLMRAGBuildStep`.

LLM steps cannot be mixed with ML or Report steps — `TypeError` at chain construction.

---

## MCP Tools

9 tools under `llm_*`: `llm_finetune`, `llm_convert`, `llm_scratch`, `llm_evaluate`, `llm_dedup`, `llm_merge`, `llm_serve`, `llm_format`, `llm_rag_build`.

---

## Artifact Persistence

LLM artifacts use the `.scomp` format with SHA-256 weight integrity verification:

```python
ft.save_artifact("model.scomp")    # includes SHA-256 hash of weights
loaded = FineTuner.load_artifact("model.scomp")  # verifies hash on load
```
