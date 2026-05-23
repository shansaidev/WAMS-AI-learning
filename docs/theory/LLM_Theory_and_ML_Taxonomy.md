# LLM theory, ML taxonomy, and model internals

> Reference guide for the WAMS-AI learning programme  
> Last updated: 2026-05-23

---

## Table of contents
1. [ML paradigm overview](#1-ml-paradigm-overview)
2. [Supervised learning](#2-supervised-learning)
3. [Semi-supervised learning](#3-semi-supervised-learning)
4. [Unsupervised learning](#4-unsupervised-learning)
5. [Self-supervised learning](#5-self-supervised-learning-the-llm-foundation)
6. [LLM theory](#6-llm-theory)
7. [LLM internals — transformer architecture](#7-llm-internals--transformer-architecture)
8. [Training pipeline — pre-train → fine-tune → align](#8-training-pipeline--pre-train--fine-tune--align)
9. [Inference internals](#9-inference-internals)
10. [Model landscape map](#10-model-landscape-map)

---

## 1. ML paradigm overview

```mermaid
mindmap
  root((Machine Learning))
    Supervised
      Classification
        Binary
        Multi-class
        Multi-label
      Regression
        Linear / Poly
        Time-series
      Seq-to-Seq
        NMT
        Summarisation
    Semi-supervised
      Self-training
      Pseudo-labelling
      Co-training
      Consistency regularisation
      Graph-based
    Unsupervised
      Clustering
        K-Means
        DBSCAN
        Hierarchical
      Dimensionality Reduction
        PCA / SVD
        t-SNE / UMAP
        Autoencoders
      Generative
        VAE
        GAN
        Diffusion
      Anomaly Detection
    Self-supervised
      Contrastive
        SimCLR
        MoCo
      Masked prediction
        MLM · BERT-family
      Next-token prediction
        GPT-family
      Multimodal
        CLIP · DALL-E
    Reinforcement Learning
      RLHF
      PPO / GRPO
      DPO
```

### Paradigm comparison at a glance

| Paradigm | Label requirement | Signal source | Primary strength |
|---|---|---|---|
| Supervised | 100 % labelled | Ground-truth labels | High accuracy on well-defined tasks |
| Semi-supervised | 1–10 % labelled | Labels + data structure | Scales with cheap unlabelled data |
| Unsupervised | 0 % labelled | Data structure alone | Discovery, compression, generation |
| Self-supervised | 0 % human labels | Data predicts itself | Foundation model pre-training |
| Reinforcement (RLHF) | Human preference pairs | Reward model signal | Alignment, instruction following |

---

## 2. Supervised learning

### What it is
A model learns a mapping **f(X) → Y** where every training sample has a known target label.

```mermaid
flowchart LR
    D[(Labelled dataset\nX, Y pairs)] --> T[Training loop]
    T --> M[Trained model f]
    X_new[New input X'] --> M --> Y_pred[Predicted Y']
    Y_pred -. loss .-> T
```

### Sub-branches, data types, and current models

#### 2.1 Classification

| Sub-type | What data | Classic models | Modern LLM-era models |
|---|---|---|---|
| Binary | Text, tabular, image | Logistic regression, SVM | BERT + linear head, DistilBERT |
| Multi-class | Any with N categories | Random Forest, XGBoost | RoBERTa, DeBERTa, Llama-3 fine-tuned |
| Multi-label | Text with overlapping tags | One-vs-rest SVM | BERT-based, SetFit |
| Token classification (NER) | Token sequences | CRF, BiLSTM-CRF | BERT-NER, GLiNER, Llama-3-8B fine-tuned |

**Data it handles**  
- Structured tabular (CSV, DB rows)  
- Raw text (sentences, documents)  
- Images (CNNs, ViTs)  
- Audio features (MFCCs → classifier)

#### 2.2 Regression

| Sub-type | What data | Classic models | Modern models |
|---|---|---|---|
| Scalar regression | Tabular, sensor | Linear reg, Gradient Boosting | XGBoost, LightGBM, TabPFN |
| Time-series forecasting | Sequential numeric | ARIMA, Prophet | PatchTST, TimesFM (Google), Chronos (Amazon) |
| Text → number | Text (e.g., review → score) | TF-IDF + SVR | BERT regression head |

#### 2.3 Sequence-to-sequence (supervised)

| Sub-type | What data | Models |
|---|---|---|
| Neural machine translation | Parallel sentence pairs | mBART, NLLB-200 (Meta), Google Translate (PaLM-based) |
| Summarisation | Document + reference summary | BART, Pegasus, GPT-4 fine-tuned |
| Code generation | Natural language + code | Codex, StarCoder-2, Llama-3-70B-Instruct |

### Internals — supervised training loop

```mermaid
flowchart TD
    A[Input batch X] --> B[Forward pass through model]
    B --> C[Output logits / probabilities]
    C --> D[Loss function\nCrossEntropy / MSE / CTC]
    D --> E[Backpropagation\n∂L/∂W via chain rule]
    E --> F[Optimiser step\nAdam / AdamW / SGD]
    F -->|Update weights W| B
    D --> G[Metrics: accuracy, F1, BLEU]
```

---

## 3. Semi-supervised learning

### What it is
Uses a **small labelled set** (L) and a **large unlabelled set** (U). The model bootstraps structure from U to improve predictions on L.

```mermaid
flowchart LR
    L[(Small labelled\nset — 1-10%)] --> Base[Base model]
    U[(Large unlabelled\nset — 90-99%)] --> Base
    Base --> PseudoLabels[Generate pseudo-labels\non U]
    PseudoLabels --> Retrain[Retrain on L + pseudo-U]
    Retrain -->|iterate| PseudoLabels
```

### Sub-branches

#### 3.1 Self-training / pseudo-labelling
- Train on L → predict on U → keep high-confidence predictions → retrain on L ∪ pseudo-U  
- **Data**: Any; most effective when unlabelled distribution matches labelled  
- **Models**: Any classifier; GPT-3/4 used for zero-shot pseudo-labelling pipelines

#### 3.2 Co-training
- Two independent views of data (e.g., text + image) each train a model; each labels U for the other  
- **Data**: Multimodal or naturally multi-view  
- **Models**: Dual-encoder pairs (CLIP-style)

#### 3.3 Consistency regularisation
- Model predictions should be consistent under data augmentation / noise  
- **Data**: Text (back-translation, synonym swap), images (crop, flip)  
- **Models**: UDA (Google), MixText, FixMatch

#### 3.4 Graph-based
- Construct a similarity graph over L ∪ U; propagate labels along edges  
- **Data**: Any with a computable similarity metric  
- **Models**: Label Propagation, Graph Neural Networks (GraphSAGE)

### Data it handles
| Data type | Technique that works best |
|---|---|
| Text (mostly unlabelled) | Pseudo-labelling + consistency |
| Images | FixMatch, MixMatch |
| Tabular | Self-training + SMOTE |
| Graphs | Label Propagation, GNN |

### Current models

| Model | Paradigm used | Notes |
|---|---|---|
| GPT-4 as labeller | Pseudo-labelling | Use GPT-4 to annotate U cheaply |
| SetFit (HuggingFace) | Few-shot contrastive | 8–64 labelled examples → SOTA classification |
| FixMatch | Consistency | Vision; SOTA on low-label image benchmarks |
| Label Propagation (sklearn) | Graph-based | Fast baseline for tabular/text embeddings |

---

## 4. Unsupervised learning

### What it is
No labels at all. The model discovers **structure, patterns, and representations** purely from data distribution.

```mermaid
flowchart LR
    U[(Unlabelled data\nX only)] --> Model
    Model --> Clusters[Cluster IDs]
    Model --> Embeddings[Low-dim representations]
    Model --> Generated[Generated samples]
    Model --> Anomalies[Anomaly scores]
```

### Sub-branches

#### 4.1 Clustering

```mermaid
flowchart TD
    Clustering --> KMeans[K-Means\nFlat, centroid-based]
    Clustering --> Hierarchical[Hierarchical\nDendrogram — agglomerative / divisive]
    Clustering --> Density[Density-based\nDBSCAN · HDBSCAN]
    Clustering --> Probabilistic[Probabilistic\nGaussian Mixture Models]
    Clustering --> Neural[Neural\nDeep Embedded Clustering]
```

| Algorithm | Data it handles | Sweet spot | Not good at |
|---|---|---|---|
| K-Means | Numeric, embeddings | Large scale, convex clusters | Non-convex shapes, outliers |
| HDBSCAN | Any with distance metric | Arbitrary shapes, noise | Very high dimensions |
| GMM | Numeric | Soft assignments, elliptical | Non-Gaussian distributions |
| Deep Embedded Clustering | Images, text (via AE) | End-to-end learnable | Needs GPU, hard to tune |

**LLM-era clustering**: Embed text with `text-embedding-3-large` (OpenAI) or `nomic-embed-text` → cluster with HDBSCAN. Used in RAG corpus organisation, topic modelling.

#### 4.2 Dimensionality reduction

| Method | Data | Output | Models / tools |
|---|---|---|---|
| PCA / SVD | Numeric | Linear projection | scikit-learn, TruncatedSVD for sparse |
| t-SNE | Embeddings | 2-D / 3-D viz | sklearn, openTSNE |
| UMAP | Embeddings, text | 2-D viz + general reduction | umap-learn |
| Autoencoder | Images, text | Compressed latent z | VAE, Sentence transformers |

**Current use in LLM pipelines**: UMAP + HDBSCAN → BERTopic (topic modelling at scale).

#### 4.3 Generative models (unsupervised)

```mermaid
flowchart LR
    subgraph VAE[Variational Autoencoder]
        x --> Enc[Encoder q_φ] --> z[Latent z ~ N μ,σ]
        z --> Dec[Decoder p_θ] --> x_hat[Reconstructed x̂]
    end
    subgraph GAN[Generative Adversarial Network]
        noise --> G[Generator] --> fake[Fake sample]
        real[Real sample] --> D[Discriminator]
        fake --> D --> verdict[Real / Fake]
        verdict -. adversarial loss .-> G
    end
    subgraph Diff[Diffusion Model]
        x0[Clean image] -->|add noise| xT[Pure noise]
        xT -->|denoise T steps| x0_hat[Recovered image]
    end
```

| Model class | Data | Current leaders |
|---|---|---|
| VAE | Images, structured data | Stable Diffusion VAE, VQ-VAE-2 |
| GAN | Images, audio, video | StyleGAN3, BigGAN |
| Diffusion | Images, video, audio, 3D | FLUX.1, Stable Diffusion 3.5, Sora |
| Flow matching | Same as diffusion | Llama 3.2 image gen, Genie 2 |

#### 4.4 Anomaly detection

| Method | Data | Models |
|---|---|---|
| Isolation Forest | Tabular | scikit-learn |
| Autoencoder-based | Time series, text | Reconstruct; flag high loss |
| One-class SVM | Embeddings | scikit-learn |
| LLM-based scoring | Any text | GPT-4 zero-shot anomaly narrative |

---

## 5. Self-supervised learning — the LLM foundation

### What it is
A special unsupervised regime where **the data generates its own supervision signal** — no human labelling needed.

```mermaid
flowchart LR
    Raw[Raw text corpus\nCommonCrawl · Books · Code] --> Tokeniser
    Tokeniser --> Tokens[Token sequence\nt1 t2 t3 ... tN]
    Tokens -->|Mask 15%| MLM[Masked LM task\npredict masked tokens]
    Tokens -->|Shift by 1| CLM[Causal LM task\npredict next token]
    MLM --> Encoder[Encoder model\nBERT · RoBERTa]
    CLM --> Decoder[Decoder model\nGPT · Llama · Claude]
```

### Sub-branches

#### 5.1 Masked language modelling (MLM) — BERT family
- Randomly mask 15 % of tokens → train to predict them  
- Learns **bidirectional** context  
- **Data**: Any text corpus  
- **Models**: BERT, RoBERTa, DeBERTa, ELECTRA, CamemBERT (French), mBERT (multilingual)

#### 5.2 Causal / next-token prediction (CLM) — GPT family
- Predict token t+1 given t1…t  
- Learns **left-to-right** autoregressive generation  
- **Data**: Any text; the internet at scale  
- **Models**: GPT-4o, Claude 3.5/3.7, Llama 3.1/3.3, Mistral, Gemini 2.0/2.5

#### 5.3 Contrastive self-supervised
- Pull together augmented views of the same sample; push apart different samples  
- **Data**: Images, text, audio  
- **Models**: SimCLR, MoCo v3, DINO v2 (vision), SimCSE (text embeddings)

#### 5.4 Multimodal self-supervised
- Align image and text representations without labels  
- **Models**: CLIP (OpenAI), SigLIP (Google), ALIGN (Google), ImageBind (Meta)

---

## 6. LLM theory

### What is an LLM?

```mermaid
flowchart TD
    Text[Raw text — internet scale\n~10T tokens] --> Pretrain[Self-supervised pre-training\nNext-token prediction]
    Pretrain --> FM[Foundation model\nGeneral world knowledge]
    FM --> SFT[Supervised fine-tuning\nInstruction following]
    SFT --> RLHF[RLHF / DPO\nHuman preference alignment]
    RLHF --> LLM[Aligned LLM\nGPT-4 · Claude · Llama]
```

An LLM is a **very large neural network** (1B–2T parameters) that has learned to model the probability distribution of language:

```
P(t_n | t_1, t_2, ..., t_{n-1}) — probability of next token given context
```

By maximising this probability over trillions of tokens, the model learns:
- Syntax and grammar (emergent)
- Facts and world knowledge (memorised)
- Reasoning patterns (in-context generalisation)
- Code, maths, multilingual (from diverse corpus)

### Scaling laws (Chinchilla)

```
L(N, D) ≈ A/N^α + B/D^β + L_∞

N = model parameters
D = training tokens
L = cross-entropy loss
```

- Optimal: train `20× N` tokens (Llama 3: 405B params → ~8T tokens)  
- More data matters as much as more parameters

---

## 7. LLM internals — transformer architecture

### C4 Level 1 — system context

```mermaid
C4Context
    Person(user, "User", "Types a prompt")
    System(llm, "LLM", "Large language model\ne.g. Claude Sonnet 4.6")
    System_Ext(tokenizer, "Tokeniser vocabulary", "BPE / SentencePiece — 32k-200k tokens")
    System_Ext(gpu, "GPU cluster", "A100/H100 — matrix multiply fabric")

    Rel(user, llm, "Sends prompt")
    Rel(llm, user, "Returns completion")
    Rel(llm, tokenizer, "Encode / decode text")
    Rel(llm, gpu, "Runs tensor operations")
```

### C4 Level 2 — transformer container

```mermaid
C4Container
    Container(embed, "Token + positional\nembedding layer", "nn.Embedding", "text → dense vectors")
    Container(stack, "Transformer block stack\n×N layers", "N=32–128", "core representation learning")
    Container(lmhead, "LM head", "Linear + Softmax", "hidden → vocab logits → probabilities")
    Container(kvcache, "KV cache", "GPU HBM", "cached key/value tensors for fast inference")

    Rel(embed, stack, "embedding tensor [B, T, D]")
    Rel(stack, lmhead, "final hidden state [B, T, D]")
    Rel(stack, kvcache, "read/write K, V per layer")
    Rel(lmhead, stack, "next-token probability")
```

### C4 Level 3 — single transformer block

```mermaid
C4Component
    Component(ln1, "LayerNorm 1", "RMSNorm", "stabilise activations before attention")
    Component(mha, "Multi-head self-attention", "Q K V projections + scaled dot-product", "attend to all positions")
    Component(res1, "Residual add 1", "+", "x = x + attn_out")
    Component(ln2, "LayerNorm 2", "RMSNorm", "stabilise before FFN")
    Component(ffn, "Feed-forward network", "SwiGLU / GELU gate", "non-linear transformation — 4× expansion")
    Component(res2, "Residual add 2", "+", "x = x + ffn_out")

    Rel(ln1, mha, "normalised x")
    Rel(mha, res1, "attention output")
    Rel(res1, ln2, "residual x")
    Rel(ln2, ffn, "normalised x")
    Rel(ffn, res2, "ffn output")
```

### C4 Level 4 — attention mechanism detail

```mermaid
flowchart TD
    X[Input X\nshape: B × T × D] --> QW[W_Q linear] & KW[W_K linear] & VW[W_V linear]
    QW --> Q[Q: B × h × T × d_k]
    KW --> K[K: B × h × T × d_k]
    VW --> V[V: B × h × T × d_v]

    Q & K --> Dot[Scaled dot-product\nQ·Kᵀ / √d_k]
    Dot --> Mask[Causal mask\n-∞ for future tokens]
    Mask --> SM[Softmax → attention weights\nshape: B × h × T × T]
    SM & V --> WV[Weighted sum\nAttn × V]
    WV --> Proj[Output projection W_O]
    Proj --> Out[Multi-head output\nshape: B × T × D]
```

**Key parameters for common models:**

| Model | Layers (N) | Heads (h) | Hidden dim (D) | FFN dim | Params |
|---|---|---|---|---|---|
| GPT-2 small | 12 | 12 | 768 | 3072 | 117M |
| Llama 3.1 8B | 32 | 32 | 4096 | 14336 | 8B |
| Llama 3.1 70B | 80 | 64 | 8192 | 28672 | 70B |
| GPT-4 (est.) | ~120 | ~96 | ~12288 | — | ~1.8T MoE |
| Claude Sonnet 4.6 | undisclosed | — | — | — | — |

### Tokenisation internals

```mermaid
flowchart LR
    Raw["Hello, WAMS AI!"] --> BPE[Byte-pair encoding\nBPE / SentencePiece / tiktoken]
    BPE --> Tokens["['Hello', ',', ' W', 'AMS', ' AI', '!']"]
    Tokens --> IDs["[9906, 11, 468, 5194, 15592, 0]"]
    IDs --> Embed[Embedding lookup table\nvocab_size × D]
    Embed --> Vecs[Dense vectors\nshape: T × D]
```

- **BPE** (byte-pair encoding): merge frequent byte pairs iteratively; vocab 32k–200k  
- **SentencePiece**: language-agnostic; used by Llama, Gemini  
- **tiktoken**: OpenAI's fast BPE; cl100k_base = 100k vocab  

### Positional encoding

| Type | Formula | Used by |
|---|---|---|
| Sinusoidal (absolute) | sin/cos at each position | Original transformer, GPT-2 |
| Learned absolute | Trainable embedding per position | BERT |
| RoPE (rotary) | Rotate Q, K vectors by position angle | Llama, Mistral, Claude |
| ALiBi | Bias attention scores by distance | MPT, BLOOM |

**RoPE** is the current standard — enables longer context extrapolation.

### Feed-forward network internals

```
# Standard FFN (GPT-2 style)
x → Linear(D → 4D) → GELU → Linear(4D → D)

# SwiGLU FFN (Llama style)  
x → [Linear(D → 4D/3) as gate] ⊙ SiLU(Linear(D → 4D/3)) → Linear → D
```

SwiGLU outperforms GELU empirically (PaLM, Llama, Mistral all use it).

---

## 8. Training pipeline — pre-train → fine-tune → align

```mermaid
flowchart TD
    subgraph P1[Phase 1: Pre-training]
        Corpus[Raw text corpus\n10T+ tokens] --> CLM_loss[Next-token cross-entropy loss]
        CLM_loss --> Weights[Initialised weights W]
    end

    subgraph P2[Phase 2: Supervised fine-tuning SFT]
        Instruct[Instruction dataset\nprompt → ideal response\n10k–1M examples] --> SFT_loss[Cross-entropy on response tokens]
        SFT_loss --> SFT_model[SFT model]
    end

    subgraph P3[Phase 3: Reward modelling]
        Prefs[Human preference pairs\nchosen vs rejected] --> RM[Reward model\nBradley-Terry objective]
        RM --> R_score[Scalar reward signal]
    end

    subgraph P4[Phase 4: RL alignment — RLHF / DPO]
        SFT_model --> Policy[Policy model π_θ]
        Policy --> Samples[Generated responses]
        R_score --> PPO_loss[PPO / GRPO / DPO loss]
        Samples --> PPO_loss
        PPO_loss -->|update| Policy
    end

    Weights --> SFT_model
    P2 --> P3
    P3 --> P4
    P4 --> Final[Aligned LLM\nClaude · GPT-4 · Llama-3-Instruct]
```

### RLHF / DPO comparison

| Method | How it works | Pros | Cons |
|---|---|---|---|
| PPO (RLHF) | On-policy RL with reward model | Flexible, powerful | Complex, expensive, unstable |
| DPO | Direct contrastive loss on pref pairs | Simple, stable, no RL | Less flexible than PPO |
| GRPO | Group relative policy optimisation | Efficient; used in DeepSeek-R1 | Newer, less studied |
| Constitutional AI | Rule-based self-critique (Anthropic) | No human labels for RL | Needs good rule set |

---

## 9. Inference internals

### Auto-regressive decoding loop

```mermaid
flowchart LR
    Prompt[Prompt tokens\nt_1 ... t_P] --> Prefill[Prefill pass\ncompute all KV cache]
    Prefill --> KV[(KV cache\ngpu memory)]
    KV --> Decode[Decode step]
    Decode --> Logits[Logit vector\nvocab_size]
    Logits --> Sample[Sampling strategy]
    Sample --> t_next[Next token t_{P+n}]
    t_next -->|append| Decode
    t_next -->|EOS?| Stop[Stop]
```

### Sampling strategies

| Strategy | Formula / rule | Effect |
|---|---|---|
| Greedy | argmax(logits) | Deterministic; often repetitive |
| Temperature | logits / T; T<1 → sharper | T=0 → greedy; T=1 → original dist |
| Top-k | Sample from top k tokens | Cuts off long tail |
| Top-p (nucleus) | Sample from smallest set summing to p | Dynamic vocabulary; widely used |
| Min-p | Relative threshold vs max prob | Better than top-p for long generation |
| Beam search | Keep B best partial sequences | High quality; slow; used in translation |

### KV cache

- During **prefill**: process all prompt tokens in parallel (GPU utilisation high)  
- During **decode**: one token at a time; K, V from previous steps reused from cache  
- Memory: `2 × N_layers × N_heads × d_head × seq_len × 2 bytes` per request  
- Llama 3.1 70B at 8k context ≈ 8 GB KV cache per request → batching is hard

### Quantisation (making LLMs fit on smaller GPUs)

| Format | Bits/weight | Quality loss | Tools |
|---|---|---|---|
| FP16 | 16 | None (training precision) | PyTorch |
| BF16 | 16 | None | PyTorch, CUDA |
| INT8 | 8 | Minimal | bitsandbytes, TensorRT |
| GPTQ / AWQ | 4 | Small | AutoGPTQ, llama.cpp |
| GGUF Q4_K_M | ~4.5 | Moderate | llama.cpp, Ollama |

---

## 10. Model landscape map

```mermaid
flowchart TD
    subgraph Encoders[Encoder-only — understanding tasks]
        BERT[BERT 2018] --> RoBERTa[RoBERTa 2019]
        RoBERTa --> DeBERTa[DeBERTa-v3 2022]
        BERT --> mBERT[mBERT multilingual]
        mBERT --> XLM_R[XLM-RoBERTa]
    end

    subgraph Decoders[Decoder-only — generation tasks]
        GPT2[GPT-2 2019] --> GPT3[GPT-3 2020]
        GPT3 --> GPT4[GPT-4 / 4o 2023-24]
        GPT3 --> Llama1[Llama 1 2023]
        Llama1 --> Llama2[Llama 2]
        Llama2 --> Llama3[Llama 3.1/3.3 2024-25]
        GPT3 --> Mistral[Mistral 7B 2023]
        Mistral --> Mixtral[Mixtral 8×7B MoE]
        GPT3 --> Claude1[Claude 1 2023]
        Claude1 --> Claude3[Claude 3 family]
        Claude3 --> Claude4[Claude 4 Sonnet/Opus 2025-26]
        GPT3 --> Gemini1[Gemini 1.0 2023]
        Gemini1 --> Gemini2[Gemini 2.0/2.5 2025]
        GPT3 --> DeepSeek[DeepSeek-V2/V3/R1 2024-25]
    end

    subgraph EncDec[Encoder-decoder — seq2seq tasks]
        T5[T5 2019] --> FlanT5[Flan-T5 2022]
        BART[BART 2019] --> mBART[mBART multilingual]
        T5 --> UL2[UL2 2022]
    end

    subgraph Multimodal[Multimodal]
        CLIP[CLIP 2021] --> GPT4V[GPT-4V / 4o 2023]
        CLIP --> LLaVA[LLaVA 2023]
        LLaVA --> Llama3V[Llama 3.2 Vision]
        CLIP --> Gemini_MM[Gemini 2.5 Pro]
    end
```

### Quick selection guide

| Task | Best paradigm | Go-to model (2026) |
|---|---|---|
| Text classification | Supervised / few-shot | SetFit, DeBERTa-v3 |
| NER / token labelling | Supervised | GLiNER, BERT-NER |
| RAG retrieval | Self-supervised embeddings | nomic-embed-text, text-embedding-3-large |
| Generative QA | Self-supervised → RLHF | Claude Sonnet 4.6, GPT-4o |
| Code generation | Self-supervised + SFT | Claude Sonnet 4.6, Llama 3.1-70B-Instruct |
| Image generation | Unsupervised generative | FLUX.1-dev, Stable Diffusion 3.5 |
| Topic modelling | Unsupervised clustering | BERTopic (UMAP + HDBSCAN) |
| Time-series forecast | Supervised regression | Chronos, PatchTST, TimesFM |
| Low-label text tasks | Semi-supervised | SetFit (8–64 labels), pseudo-labelling |
| Multimodal understanding | Self-supervised + SFT | Gemini 2.5 Pro, Llama 3.2-Vision |

---

## Key takeaways

1. **Self-supervised learning is what makes LLMs possible** — it replaces human annotation with the structure already present in raw text.
2. **The transformer block** (norm → attention → residual → norm → FFN → residual) is repeated 32–128 times; depth > width for most gains.
3. **Attention is the engine** — O(T²) complexity; KV cache trades memory for speed at inference.
4. **Training is 3-phase**: pre-train (knowledge), SFT (instruction following), RLHF/DPO (alignment).
5. **Supervised, semi-supervised, unsupervised** still dominate narrow tasks (classification, clustering, anomaly detection) where LLMs are overkill.
6. **Quantisation** brings 70B-class models to single-GPU workstations (Q4 GGUF ≈ 40 GB).
