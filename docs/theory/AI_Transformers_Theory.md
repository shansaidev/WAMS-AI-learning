# AI — Transformers: Theory Primer
## Study reference for Mon 26 May 2026 · From RNNs to LLMs to WAMS

> **Reading time:** ~3 hours (theory + diagrams + code)
> **Goal:** understand what a Transformer *is*, how self-attention *works*,
> where every LLM you use (Claude, GPT-4, Gemini) comes from, and
> exactly where Transformers appear in your WAMS AI stack.

---

## Contents

1. [The problem Transformers solved](#1-the-problem-transformers-solved)
2. [Transformer architecture — full picture](#2-transformer-architecture--full-picture)
3. [Self-attention — the core idea](#3-self-attention--the-core-idea)
4. [Multi-head attention](#4-multi-head-attention)
5. [Positional encoding](#5-positional-encoding)
6. [Three families of Transformers](#6-three-families-of-transformers)
7. [How scaling → LLMs (GPT, Claude, Gemini)](#7-how-scaling--llms)
8. [Where Transformers live in WAMS](#8-where-transformers-live-in-wams)
9. [Practical: using Transformers (code)](#9-practical-using-transformers)
10. [Java mental-model map](#10-java-mental-model-map)
11. [Study resources — YouTube + courses](#11-study-resources)

---

## 1. The problem Transformers solved

### Before Transformers: RNNs and LSTMs

Before 2017, sequence modelling (text, speech, time series) used
**Recurrent Neural Networks (RNNs)** and their improved variant **LSTMs**.
They processed text one word at a time, left-to-right:

```
"The warranty period for compressor is five years"

RNN reads:
  The → [hidden state 1]
  warranty → [hidden state 2]
  period → [hidden state 3]
  for → [hidden state 4]
  compressor → [hidden state 5]
  is → [hidden state 6]
  five → [hidden state 7]
  years → [hidden state 8]  ← final answer computed here

Problem: by word 8, the model has "forgotten" context from word 1–2.
         "The warranty" is lost in a sea of compressed state vectors.
```

**Critical flaws of RNNs:**
1. **Vanishing gradient:** early words' gradients shrink to near-zero
   during backpropagation — model forgets long-range context
2. **Sequential processing:** word N can only start after word N-1 is done
   → cannot parallelise → slow training on modern GPUs
3. **Fixed bottleneck:** entire sentence compressed into one hidden state
   → information loss for long sentences

### The 2017 breakthrough: "Attention is All You Need"

Google Brain's paper (Vaswani et al., 2017) introduced the **Transformer**:
a model that processes *all words in parallel* and uses **attention** to
decide which words matter for each other — regardless of distance.

```
"The warranty period for compressor is five years"

Transformer: ALL words processed simultaneously.
When computing the meaning of "five", the model looks at ALL other words
and scores how relevant each one is:

  five → five:    1.0 (itself)
  five → years:   0.85 ← very relevant (five years is a duration)
  five → warranty: 0.72 ← relevant (warranty period is five years)
  five → period:   0.68 ← relevant
  five → The:      0.02 ← not relevant
  five → for:      0.01 ← not relevant

This is attention. The word "five" attends most to "years" and "warranty".
```

**Why this matters for WAMS:** when Claude processes your warranty query
"is the compressor covered after 18 months?", the model simultaneously
attends to "compressor", "covered", "18", "months" — understanding that
18 months relates to the compressor coverage period, not to the gas
refill clause.

---

## 2. Transformer architecture — full picture

### The original Transformer (encoder + decoder)

```
┌──────────────────────────────────────────────────────────────────────────┐
│               Original Transformer Architecture (2017)                    │
│                   "Attention Is All You Need"                             │
└──────────────────────────────────────────────────────────────────────────┘

INPUT TEXT                              OUTPUT TEXT
"Samsung compressor                     "Compressor is covered
 warranty query"                         under 5-year warranty"
     │                                        ▲
     ▼                                        │
┌──────────────────┐                ┌─────────────────────┐
│    ENCODER        │                │      DECODER         │
│  (understands     │                │  (generates          │
│   the input)      │                │   the output)        │
│                   │                │                      │
│  ┌─────────────┐  │                │  ┌────────────────┐  │
│  │ Input       │  │                │  │ Output         │  │
│  │ Embedding   │  │                │  │ Embedding      │  │
│  └──────┬──────┘  │                │  └───────┬────────┘  │
│         │         │                │          │           │
│  ┌──────▼──────┐  │                │  ┌───────▼────────┐  │
│  │ Positional  │  │                │  │ Positional     │  │
│  │ Encoding    │  │                │  │ Encoding       │  │
│  └──────┬──────┘  │                │  └───────┬────────┘  │
│         │         │                │          │           │
│  ┌──────▼──────┐  │                │  ┌───────▼────────┐  │
│  │ Multi-Head  │  │    Context     │  │ Masked         │  │
│  │ Self-       │  │◄───vectors ────│  │ Multi-Head     │  │
│  │ Attention   │  │                │  │ Self-Attention │  │
│  └──────┬──────┘  │                │  └───────┬────────┘  │
│         │         │                │          │           │
│  ┌──────▼──────┐  │                │  ┌───────▼────────┐  │
│  │ Add &       │  │                │  │ Cross-Attention│  │
│  │ Norm        │  │                │  │ (attends to    │  │
│  └──────┬──────┘  │                │  │  encoder out)  │  │
│         │         │                │  └───────┬────────┘  │
│  ┌──────▼──────┐  │                │          │           │
│  │ Feed-       │  │                │  ┌───────▼────────┐  │
│  │ Forward     │  │                │  │ Feed-Forward   │  │
│  │ Network     │  │                │  │ Network        │  │
│  └──────┬──────┘  │                │  └───────┬────────┘  │
│         │         │                │          │           │
│  ┌──────▼──────┐  │                │  ┌───────▼────────┐  │
│  │ Add &       │  │                │  │ Add & Norm     │  │
│  │ Norm        │  │                │  └───────┬────────┘  │
│  └──────┬──────┘  │                │          │           │
│    × N layers     │                │     × N layers      │
│         │         │                │          │           │
│  (N=6 in          │                │  ┌───────▼────────┐  │
│   original paper) │                │  │ Linear +       │  │
└──────────┬────────┘                │  │ Softmax        │  │
           │                         │  └───────┬────────┘  │
           └────────────────────────►│          │           │
              encoder output                    │           │
              (contextual vectors)   └──────────┼───────────┘
                                                ▼
                                         Next token
                                         (word by word)
```

**Modern LLMs use only the Decoder half** (GPT, Claude, Gemini, LLaMA).
**BERT uses only the Encoder half** (used for understanding, not generation).

---

## 3. Self-attention — the core idea

Self-attention lets each word look at every other word and decide how
much to "pay attention" to it when computing its own meaning.

### The Q, K, V mechanism

Every word is represented as three vectors:
- **Q (Query):** "what am I looking for?"
- **K (Key):** "what do I advertise about myself?"
- **V (Value):** "what information do I actually carry?"

```
┌──────────────────────────────────────────────────────────────────────────┐
│  Self-Attention: Q · K → attention scores → weighted sum of V            │
└──────────────────────────────────────────────────────────────────────────┘

Input tokens:  [compressor]  [warranty]  [five]  [years]

Step 1: Each token → 3 vectors (learned weight matrices W_Q, W_K, W_V)

  "compressor" → Q_comp,  K_comp,  V_comp
  "warranty"   → Q_warr,  K_warr,  V_warr
  "five"       → Q_five,  K_five,  V_five
  "years"      → Q_year,  K_year,  V_year

Step 2: Compute attention scores for "five"
        Score = Q_five · K_j  (dot product with every Key)

  Score(five, compressor) = Q_five · K_comp = 0.68
  Score(five, warranty)   = Q_five · K_warr = 0.72
  Score(five, five)       = Q_five · K_five = 1.00
  Score(five, years)      = Q_five · K_year = 0.85

Step 3: Scale by √(key dimension) → prevents exploding gradients
        Scaled = Score / √64 = Score / 8

Step 4: Softmax → probabilities (sum = 1.0)

  Attention weights for "five":
    compressor: 0.18
    warranty:   0.22
    five:       0.32
    years:      0.28

Step 5: Weighted sum of Values

  Output_five = 0.18 × V_comp
              + 0.22 × V_warr
              + 0.32 × V_five
              + 0.28 × V_year

  = a new vector for "five" that is now enriched with context from
    "warranty" and "years" — it "knows" it is part of a warranty duration.
```

### As a formula

```
Attention(Q, K, V) = softmax( Q·Kᵀ / √d_k ) · V

Where:
  Q  = Query matrix  (n_tokens × d_model)
  K  = Key matrix    (n_tokens × d_model)
  V  = Value matrix  (n_tokens × d_model)
  d_k = key dimension (e.g. 64)
  √d_k = scaling factor

Output: (n_tokens × d_model) — same shape as input, but enriched with context
```

---

## 4. Multi-head attention

Running self-attention once gives one "perspective" on the relationships
between tokens. **Multi-head attention** runs it H times in parallel, each
head learning to capture a different type of relationship:

```
┌──────────────────────────────────────────────────────────────────────────┐
│             Multi-Head Attention (H = 8 heads)                           │
└──────────────────────────────────────────────────────────────────────────┘

Input tokens: "Samsung compressor warranty five years"

                        ┌───────────┐
                        │   Input   │
                        └─────┬─────┘
              ┌───────────────┼───────────────┐
              │               │               │
         ┌────▼────┐     ┌────▼────┐    ┌────▼────┐
         │ Head 1  │     │ Head 2  │    │ Head 8  │
         │         │     │         │    │  ...    │
         │Syntactic│     │ Semantic│    │ Domain  │
         │relations│     │ meaning │    │ terms   │
         │(grammar)│     │(context)│    │(warranty│
         │         │     │         │    │ period) │
         └────┬────┘     └────┬────┘    └────┬────┘
              │               │               │
              └───────────────┼───────────────┘
                         ┌────▼────┐
                         │Concat + │
                         │ Linear  │  (project back to d_model size)
                         └────┬────┘
                              │
                         Rich contextual
                         representation

Head 1 might learn:  "five" → subject-verb-object relationships
Head 2 might learn:  "five" → numerical quantities
Head 4 might learn:  "five" → temporal expressions (duration)
Head 7 might learn:  "five" → brand-specific clause references

No one programs what each head learns — they discover structure during training.
```

---

## 5. Positional encoding

Transformers process all tokens *simultaneously* — they have no inherent
sense of word order. Positional encoding injects order information:

```
┌──────────────────────────────────────────────────────────────────────────┐
│  Positional Encoding: adding position to token embeddings                │
└──────────────────────────────────────────────────────────────────────────┘

"Compressor warranty is five years"
   pos=0    pos=1   pos=2 pos=3 pos=4

Token embedding ("five"):      [0.2, -0.8, 0.4, 0.1, ...]  ← word meaning
Positional encoding (pos=3):   [0.1, 0.9, -0.1, 0.7, ...]  ← position signal
                               ─────────────────────────────
Final input to Transformer:    [0.3, 0.1, 0.3, 0.8, ...]   ← sum of both

The original paper uses sine/cosine functions:
  PE(pos, 2i)   = sin(pos / 10000^(2i/d_model))
  PE(pos, 2i+1) = cos(pos / 10000^(2i/d_model))

Modern LLMs (Claude, GPT-4) use Rotary Positional Encoding (RoPE) which
handles longer contexts more effectively (128k+ tokens).
```

---

## 6. Three families of Transformers

```
┌──────────────────────────────────────────────────────────────────────────┐
│              Three Transformer Families                                   │
└──────────────────────────────────────────────────────────────────────────┘

┌─────────────────────┬──────────────────────┬──────────────────────────────┐
│  ENCODER-ONLY        │  DECODER-ONLY         │  ENCODER-DECODER             │
│                      │                       │                              │
│  Architecture:       │  Architecture:        │  Architecture:               │
│  Encoder stack only  │  Decoder stack only   │  Both stacks                 │
│                      │                       │                              │
│  Training:           │  Training:            │  Training:                   │
│  Masked LM           │  Causal LM            │  Seq2Seq tasks               │
│  (predict masked     │  (predict next        │  (input → output pairs)      │
│   tokens)            │   token)              │                              │
│                      │                       │                              │
│  Models:             │  Models:              │  Models:                     │
│  • BERT              │  • GPT-2/3/4          │  • T5 / T5-XXL               │
│  • RoBERTa           │  • Claude 3/4         │  • BART                      │
│  • sentence-         │  • Gemini             │  • mT5 (multilingual)        │
│    transformers      │  • LLaMA 3            │  • MarianMT                  │
│  • all-MiniLM        │  • Mistral            │    (translation)             │
│                      │  • DeepSeek           │                              │
│  Best for:           │                       │  Best for:                   │
│  • Text embeddings   │  Best for:            │  • Translation               │
│  • Classification    │  • Text generation    │  • Summarisation             │
│  • Semantic search   │  • Chat / QA          │  • Document QA               │
│  • NLI               │  • Coding             │                              │
│                      │  • Reasoning          │                              │
│  WAMS uses:          │                       │  WAMS uses:                  │
│  all-MiniLM-L6-v2    │  WAMS uses:           │  (not yet, but T5 could      │
│  for ChromaDB        │  claude-sonnet-4-6    │   be used for warranty       │
│  embeddings          │  for decisions        │   clause summarisation)      │
└─────────────────────┴──────────────────────┴──────────────────────────────┘
```

### Encoder-only in depth: BERT and sentence-transformers

BERT (Bidirectional Encoder Representations from Transformers) reads the
*full sentence* bidirectionally — every word attends to all other words.
It cannot generate text. It produces a **dense vector** (embedding) for
each token.

**sentence-transformers** (`all-MiniLM-L6-v2`, which WAMS uses) is a
fine-tuned BERT family model trained to make *sentence-level* embeddings
semantically meaningful — similar sentences produce similar vectors.

```
BERT / all-MiniLM processing:

Input:  "Samsung compressor not cooling"
         ↓
[CLS] Samsung compressor not cooling [SEP]
         ↓
Encoder layers (bidirectional attention)
         ↓
Vector for [CLS] token: [0.12, -0.45, 0.87, 0.23, ... ] (384 dimensions)
         ↑
This vector IS the sentence embedding stored in ChromaDB.
```

### Decoder-only in depth: GPT and Claude

Decoder-only models use **causal (masked) self-attention** — each token
can only attend to previous tokens, not future ones. This makes them
autoregressive: they generate one token at a time.

```
Claude generating "The compressor is covered":

Step 1: Input = "Is the compressor covered?"
        Generate: "The"

Step 2: Input = "Is the compressor covered? The"
        Generate: "compressor"

Step 3: Input = "Is the compressor covered? The compressor"
        Generate: "is"

... and so on until [END] token

Each step runs the FULL Transformer forward pass.
This is why generation is slower than embedding lookup.
```

---

## 7. How scaling → LLMs

The key insight of the LLM era: **scaling laws**. More parameters +
more data + more compute = emergent capabilities.

```
┌──────────────────────────────────────────────────────────────────────────┐
│  LLM Evolution: Parameter Count Growth                                    │
└──────────────────────────────────────────────────────────────────────────┘

2017  Original Transformer      65M params    (translation only)
2018  BERT-Large               340M params    (language understanding)
2019  GPT-2                    1.5B params    (coherent paragraphs)
2020  GPT-3                    175B params    (few-shot learning emerges!)
2021  Codex                    12B params     (coding from comments)
2022  ChatGPT / InstructGPT   175B + RLHF    (follows instructions)
2023  GPT-4                   ~1T params est  (multimodal, expert-level)
2023  Claude 2                ~130B params    (100k context window)
2024  Claude 3 Opus            ???            (surpasses GPT-4 on evals)
2025  Claude 4 Sonnet          ???            (you are using this)
2026  Claude claude-sonnet-4-6     ???            ← WAMS uses this today

Key milestones:
  ~7B params:   can follow basic instructions
  ~13B params:  reasonable coding ability
  ~70B params:  near-expert in most domains
  ~100B+ params: emergent reasoning, multi-step planning

RLHF (Reinforcement Learning from Human Feedback):
  Raw LLM → predict next token
  + RLHF → align to human preferences (helpful, harmless, honest)
  = ChatGPT / Claude behaviour you experience
```

### Context window: how much text a Transformer can "see"

```
Context window = maximum tokens the model processes at once

Model                 Context window    WAMS implication
──────────────────────────────────────────────────────────────────────
GPT-2 (2019)          1,024 tokens     too small for full warranty docs
BERT (2018)           512 tokens       only for sentence embeddings
GPT-3 (2020)          4,096 tokens     ~3 pages
Claude 2 (2023)       100,000 tokens   full warranty PDF fits!
Claude 3.5 Sonnet     200,000 tokens   full WAMS knowledge base
Claude claude-sonnet-4-6   200,000 tokens  ← what you call today

1 token ≈ 0.75 English words ≈ 4 characters
200,000 tokens ≈ 150,000 words ≈ 600 pages

Why RAG still matters even with 200k context:
  • Cost: 200k tokens per call is expensive (Anthropic charges per token)
  • Speed: more tokens = slower response
  • Accuracy: LLMs attend to relevant context better when it is focused
  RAG retrieves the 4 most relevant warranty clauses (500 chars each)
  instead of dumping 600 pages into every call.
```

---

## 8. Where Transformers live in WAMS

### C4 Level 2 — WAMS with Transformer touchpoints annotated

```
┌──────────────────────────────────────────────────────────────────────────┐
│  WAMS Stack — Where Transformers Actually Run                             │
└──────────────────────────────────────────────────────────────────────────┘

  Customer claim
       │
       ▼
  API Gateway [:8080]
       │
       ▼
  ClaimsService [:8081]  ─────── no Transformer here (pure Java/Spring)
       │
       │ REST POST /query
       ▼
  wams-rag-service [:8001]
  ┌────────────────────────────────────────────────────────────────────┐
  │                                                                    │
  │  STEP 1: EMBEDDING (Transformer #1 — Encoder-only)                 │
  │  ─────────────────────────────────────────────────────────────────│
  │  "Samsung compressor not cooling warranty"                         │
  │                   ↓                                               │
  │  HuggingFace all-MiniLM-L6-v2                                     │
  │  (22M param BERT-family encoder)                                   │
  │  Runs LOCALLY in Docker container — no API call                    │
  │                   ↓                                               │
  │  [0.12, -0.45, 0.87, ...] (384-dim vector)                       │
  │                   ↓                                               │
  │  ChromaDB similarity search → top 4 warranty clause chunks        │
  │                                                                    │
  │  STEP 2: GENERATION (Transformer #2 — Decoder-only)               │
  │  ─────────────────────────────────────────────────────────────────│
  │  system: "You are a warranty expert..."                           │
  │  context: [4 retrieved warranty clauses]                          │
  │  user: claim details                                              │
  │                   ↓                                               │
  │  Anthropic API call → claude-sonnet-4-6                           │
  │  (~100B+ param decoder-only Transformer)                          │
  │  Runs in Anthropic's cloud                                        │
  │                   ↓                                               │
  │  {"eligible": true, "reason": "...", "clause_ref": "3.1",        │
  │   "confidence": 0.92, "suggested_action": "APPROVE"}             │
  │                                                                    │
  └────────────────────────────────────────────────────────────────────┘
       │
       ▼
  PostgreSQL claim_audit_log ← stores LLM reasoning (no Transformer)
```

### C4 Level 3 — Two Transformers in the RAG pipeline

```
┌──────────────────────────────────────────────────────────────────────────┐
│  The Two-Transformer RAG Pattern                                          │
└──────────────────────────────────────────────────────────────────────────┘

INGESTION TIME (run once, offline):
───────────────────────────────────────────────────────────────
Warranty PDF
    │
    ▼ PyPDFLoader
Text pages
    │
    ▼ RecursiveCharacterTextSplitter (chunk_size=500)
Chunks: ["3.1 Compressor — 5 years...", "3.2 Motor — 2 years...", ...]
    │
    ▼ HuggingFace all-MiniLM-L6-v2  ← TRANSFORMER #1 (encoder)
                                        Converts each chunk to a vector
Vectors stored in ChromaDB (persisted to disk)


QUERY TIME (every /query call):
───────────────────────────────────────────────────────────────
User claim: "Samsung compressor not cooling"
    │
    ▼ HuggingFace all-MiniLM-L6-v2  ← TRANSFORMER #1 again
                                        Same model embeds the query
Query vector: [0.12, -0.45, ...]
    │
    ▼ ChromaDB cosine similarity search → top 4 chunks
Retrieved: ["3.1 Compressor — 5 years from purchase...",
            "2.1 Exclusions — physical damage voids...", ...]
    │
    ▼ Build prompt (context + claim details)
    │
    ▼ Anthropic API → claude-sonnet-4-6  ← TRANSFORMER #2 (decoder)
                                            Reads context + generates decision
    │
    ▼ JSON decision returned to ClaimsService


KEY INSIGHT: Transformer #1 (MiniLM) is small + fast + local.
             Transformer #2 (Claude) is large + slow + cloud API.
             RAG minimises Transformer #2 calls by pre-filtering with #1.
```

### C4 Level 4 — Inside the Transformer call (claude-sonnet-4-6)

```
┌──────────────────────────────────────────────────────────────────────────┐
│  What happens inside one Anthropic API call                               │
└──────────────────────────────────────────────────────────────────────────┘

Your Python code:
  response = client.messages.create(
      model="claude-sonnet-4-6",
      system="...",
      messages=[{"role": "user", "content": "..."}]
  )

Inside Anthropic's infrastructure (simplified):

  1. Tokenise input
     "Samsung compressor..." → [14523, 892, 7431, ...]  (token IDs)

  2. Token embedding lookup
     Each token ID → 8192-dim vector  (embedding table)

  3. Add positional encoding (RoPE)
     Each vector gets position information

  4. Forward pass through ~100 decoder layers
     Each layer: Multi-Head Attention → Add+Norm → FFN → Add+Norm

  5. Final linear projection → vocabulary logits
     8192-dim → 100,000-dim  (one score per vocabulary token)

  6. Sampling / greedy decode
     Pick the next token (highest score, or sample with temperature)

  7. Repeat steps 1–6 for each output token
     Until [END] token is generated

  8. Detokenise → return text to your Python code

The whole process for your warranty query: ~1–3 seconds for 200 tokens.
This is ONE forward pass per output token × ~200 tokens = 200 passes.
```

---

## 9. Practical: using Transformers

### Pattern A — Encoder for embeddings (what WAMS uses in ingest)

```python
# The all-MiniLM-L6-v2 model encodes sentences into vectors
# Used in WAMS: wams-rag-service/scripts/ingest_warranty_docs.py

from sentence_transformers import SentenceTransformer

model = SentenceTransformer("sentence-transformers/all-MiniLM-L6-v2")

# Encode warranty clauses (done once at ingestion)
clauses = [
    "3.1 Compressor warranty — 5 years from invoice date for Samsung AC units",
    "3.2 Motor warranty — 2 years from invoice date for all models",
    "2.1 Warranty void if physical damage detected",
]
clause_embeddings = model.encode(clauses)        # shape: (3, 384)

# Encode a query at runtime
query = "Samsung compressor cooling issue warranty"
query_embedding = model.encode([query])           # shape: (1, 384)

# Cosine similarity — manual (ChromaDB does this automatically)
import numpy as np

def cosine_sim(a, b):
    return np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))

for i, clause in enumerate(clauses):
    sim = cosine_sim(query_embedding[0], clause_embeddings[i])
    print(f"  [{sim:.3f}] {clause[:60]}")

# Output (approximately):
#   [0.821] 3.1 Compressor warranty — 5 years from invoice date...  ← HIGH
#   [0.412] 3.2 Motor warranty — 2 years from invoice date...
#   [0.287] 2.1 Warranty void if physical damage detected...
```

### Pattern B — Decoder for generation (what WAMS uses for decisions)

```python
# Claude API = Transformer decoder — generates the warranty decision
# Used in WAMS: wams-rag-service/app/rag_chain.py

import anthropic
import json

client = anthropic.Anthropic()

# System = persona + constraints
system = """You are a warranty eligibility expert.
Answer ONLY based on the WARRANTY CLAUSES provided.
Respond in JSON: {eligible, reason, clause_ref, confidence, suggested_action}"""

# Context = retrieved warranty clauses (from ChromaDB / MiniLM)
retrieved_context = """
[Samsung Warranty p.3]
3.1 COMPRESSOR WARRANTY: The compressor is covered for 5 years from
original invoice date. Coverage applies to manufacturing defects only.

[Samsung Warranty p.4]
2.1 VOID CONDITIONS: Warranty is void if damage caused by improper
installation, power surge, or physical impact.
"""

# User message = claim details
claim = {
    "product": "Samsung 1.5T Split AC",
    "purchase_date": "2024-10-15",
    "claim_date": "2026-05-26",
    "issue": "Compressor not cooling (manufacturing defect suspected)"
}

response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=512,
    system=system,
    messages=[{
        "role": "user",
        "content": f"WARRANTY CLAUSES:\n{retrieved_context}\n\nCLAIM:\n{json.dumps(claim)}"
    }]
)

decision = json.loads(response.content[0].text)
print(json.dumps(decision, indent=2))
# {
#   "eligible": true,
#   "reason": "Compressor under 5-year warranty. 19 months elapsed. Defect suspected.",
#   "clause_ref": "3.1 Compressor Warranty",
#   "confidence": 0.91,
#   "suggested_action": "APPROVE"
# }
```

### Pattern C — HuggingFace direct (understand what's under the hood)

```python
# Direct PyTorch usage — understand what the Transformer is doing
# Run this to SEE the attention weights and embeddings

from transformers import AutoTokenizer, AutoModel
import torch
import torch.nn.functional as F

model_name = "sentence-transformers/all-MiniLM-L6-v2"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModel.from_pretrained(model_name)

text = "Samsung compressor warranty five years"

# Step 1: Tokenise
tokens = tokenizer(text, return_tensors="pt", padding=True, truncation=True)
print("Token IDs:", tokens["input_ids"])
print("Tokens:", tokenizer.convert_ids_to_tokens(tokens["input_ids"][0]))
# ['[CLS]', 'samsung', 'comp', '##ressor', 'warranty', 'five', 'years', '[SEP]']

# Step 2: Forward pass through BERT encoder
with torch.no_grad():
    outputs = model(**tokens, output_attentions=True)

# Step 3: Mean pooling → sentence embedding
token_embeddings = outputs.last_hidden_state   # shape: (1, 8, 384)
attention_mask = tokens["attention_mask"]
embedding = (token_embeddings * attention_mask.unsqueeze(-1)).sum(1)
embedding = embedding / attention_mask.sum(-1).unsqueeze(-1)
embedding = F.normalize(embedding, p=2, dim=1)

print(f"Sentence embedding shape: {embedding.shape}")   # (1, 384)
print(f"First 5 dims: {embedding[0][:5]}")

# Step 4: Inspect attention (12 heads × 6 layers)
attentions = outputs.attentions   # list of 6 tensors, each (1, 12, 8, 8)
last_layer_attention = attentions[-1][0]  # (12, 8, 8)
# attentions[layer][head][from_token][to_token]
print("Attention from 'warranty' → all tokens (head 0, last layer):")
for i, tok in enumerate(tokenizer.convert_ids_to_tokens(tokens["input_ids"][0])):
    print(f"  {tok:15s}: {last_layer_attention[0][4][i]:.3f}")
```

---

## 10. Java mental-model map

| Transformer Concept | Java / Spring Equivalent |
|---------------------|--------------------------|
| Token = input unit | `String[]` words / `char[]` subwords |
| Embedding table | `Map<Integer, double[]>` — token ID → vector |
| Positional encoding | Adding a sequence index to each element |
| Q, K, V matrices | Three `double[][]` weight matrices (linear layers) |
| Dot product attention | `Arrays.stream().mapToDouble(dot product).sum()` |
| Softmax | Normalise scores so they sum to 1.0 |
| Multi-head attention | `ExecutorService` running H parallel attention heads |
| Feed-forward layer | Two `Dense` (fully connected) layers with ReLU activation |
| `Add & Norm` | Residual connection (`x = x + sublayer(x)`) + LayerNorm |
| Decoder (autoregressive) | `while (!done) { nextToken = predict(context); context.add(nextToken); }` |
| Temperature | Randomness in sampling — `temperature=0` = greedy (always picks highest score) |
| Context window | Fixed-size `Deque<Token>` — oldest tokens drop out when full |
| `model.encode(text)` | `EmbeddingService.embed(String text) → double[]` |
| Anthropic API call | `RestClient.post("/v1/messages").body(request).retrieve()` |

---

## 11. Study resources

### 🎬 YouTube — Watch in this order

```
ORDER   VIDEO                                           TIME    WHY FIRST?
─────────────────────────────────────────────────────────────────────────────
1st     3Blue1Brown — "But what is a GPT?"             27min   ★★★★★
        Visual, intuitive, no maths required.
        Best starting point — watch this before anything else.
        https://www.youtube.com/watch?v=wjZofJX0v4M

2nd     3Blue1Brown — "Attention in transformers,      25min   ★★★★★
        visually explained"
        The Q·K·V mechanism made visual. Watch after #1.
        https://www.youtube.com/watch?v=eMlx5fFNoYc

3rd     StatQuest — "Transformer Neural Networks,      40min   ★★★★☆
        ChatGPT's foundation, Clearly Explained!"
        Slower pace, step-by-step maths. Good after 3B1B.
        https://www.youtube.com/watch?v=zxQyTK8quyY

4th     Andrej Karpathy —                              2h 14m  ★★★★★
        "Let's build GPT from scratch, in code"
        Build a miniature GPT in 200 lines of Python.
        Essential for deep understanding. Do on a weekend.
        https://www.youtube.com/watch?v=kCc8FmEb1nY

5th     Yannic Kilcher —                               1h 20m  ★★★★☆
        "Attention Is All You Need (paper explained)"
        Go through the original 2017 paper section by section.
        Watch after you understand basics from #1–3.
        https://www.youtube.com/watch?v=iDulhoQ2pro

Bonus   Andrej Karpathy — "Intro to Large Language     1h      ★★★★★
        Models" (general audience talk, 2023)
        Big picture: tokens, context windows, scaling laws.
        https://www.youtube.com/watch?v=zjkBMFhNj_g
```

### 📚 Courses — Structured learning

```
COURSE                                        PLATFORM  LEVEL    BEST FOR
─────────────────────────────────────────────────────────────────────────────
"NLP with Transformers" (free course)         HuggingFace  Beg→Int
  huggingface.co/learn/nlp-course/
  ★★★★★ — official HuggingFace curriculum
  Covers: tokenisation → BERT → fine-tuning → deployment
  Hands-on notebooks, free, updated regularly.
  → DO THIS FIRST for structured hands-on learning.

"Practical Deep Learning for Coders"          fast.ai     Int→Adv
  course.fast.ai (free)
  ★★★★☆ — top-down approach (code first, theory after)
  Chapters 10–12 cover NLP and Transformers deeply.
  Uses PyTorch.

"LangChain & Vector Databases in Production"  Activeloop  Int
  learn.activeloop.ai (free)
  ★★★☆☆ — directly relevant to WAMS RAG pipeline
  Covers LangChain, ChromaDB, embeddings end-to-end.

"ChatGPT & Large Language Models"             Udemy      Beg
  (Search: "LLM Udemy Krish Naik" or "Andrew Ng Coursera")
  ★★★☆☆ — good for beginners, but 3B1B YouTube is better
  and free.

"Deep Learning Specialisation" — Course 5     Coursera   Int
  Andrew Ng — Sequence Models (includes Transformers)
  ★★★★☆ — rigorous maths treatment
  7-week commitment — do after basics are solid.
```

### 📖 Must-read blogs (bookmark these)

```
RESOURCE                                      URL
────────────────────────────────────────────────────────────────────────────
"The Illustrated Transformer" — Jay Alammar
  Best visual explanation of the architecture.
  jalammar.github.io/illustrated-transformer/

"The Illustrated BERT, ELMo..."  — Jay Alammar
  Encoder-only models explained visually.
  jalammar.github.io/illustrated-bert/

"Attention Is All You Need" — original paper
  arxiv.org/abs/1706.03762
  (Read after watching 3B1B + StatQuest videos)

Anthropic Model Card — Claude
  anthropic.com/model-card
  What Claude can and cannot do.

HuggingFace model page — all-MiniLM-L6-v2
  huggingface.co/sentence-transformers/all-MiniLM-L6-v2
  The exact embedding model WAMS uses.
```

---

## Quick-reference: Transformer vocabulary cheat-sheet

```
TERM              PLAIN ENGLISH                  WAMS EXAMPLE
────────────────────────────────────────────────────────────────────────────
Token             Basic unit of text             "warranty" = 1 token
                  (~0.75 words on average)       "##tion" = 1 sub-word token

Embedding         Fixed-size float vector        384-dim vector for a sentence
                  representing meaning

Attention         How much one token focuses     "five" attends to "years"
                  on another                     (they form "five years")

Self-attention    Every token attends to         All warranty clause words
                  every other token              attend to each other

Cross-attention   Decoder attends to encoder     (encoder-decoder models only)

Context window    Max tokens model sees at once  claude-sonnet-4-6: 200k tokens

Temperature       Randomness of generation       0 = deterministic (best for WAMS)
                                                 1 = creative/random

Top-p / top-k     Sampling strategies            Control diversity of output

Fine-tuning       Continue training on           Train on WAMS-specific claims
                  domain-specific data           to improve accuracy

RAG               Retrieval-Augmented Generation WAMS: ChromaDB → Claude
                  Inject retrieved context       avoids fine-tuning cost

Prompt            Input text to the LLM          Your system + user messages

System prompt     Persona + constraints           "You are a warranty expert..."

RLHF              Reinforcement Learning from    Makes Claude helpful + safe
                  Human Feedback

Hallucination     LLM confidently states facts   Why WAMS uses RAG — ground
                  that are not true              truth from actual PDF clauses

Inference         Running model to get output    Every /query API call
Training          Adjusting model weights        Done by Anthropic, not you
```

---

## Monday study plan (2–3 hours)

```
Hour 1:   Watch 3B1B "But what is a GPT?" (27min)
          Watch 3B1B "Attention in transformers" (25min)
          → By end: understand tokens, embeddings, self-attention visually

Hour 2:   Watch StatQuest Transformer video (40min) for maths intuition
          Read "The Illustrated Transformer" blog (20min)
          → By end: understand Q·K·V calculation, multi-head attention

Hour 3:   Run Pattern C code (HuggingFace direct) in Jupyter / Python
          See the tokenisation, embedding shape, attention weights yourself
          → By end: physical intuition — you ran a Transformer in code

Evening:  Start Karpathy "Let's build GPT" (2h video — do across 2 days)
```

---

*Version: 1.0 · 23 May 2026 · Shanmugham*
*Next: Karpathy GPT from scratch → then HuggingFace NLP course → then RAG deep-dive*
