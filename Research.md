# 🧠 AI Researchers & Labs Tracker
> **Purpose:** Track the biggest names in AI, their labs, key works, and current research directions — so we can learn from them, implement their ideas, and align our publications accordingly.
>
> **Domain Focus:** Deep learning, wearable sensing, HAR, efficient architectures, self-supervised learning.
>
> **Last Updated:** June 2026 · Maintained by: Muhammad Ali Arshad, SIAT

---

## 📋 Table of Contents
- [The "Godfathers" of Deep Learning](#the-godfathers-of-deep-learning)
- [New Generation Leaders](#new-generation-leaders)
- [Top Research Labs](#top-research-labs)
- [Current Macro Trends in AI Research (2025–2026)](#current-macro-trends-2025-2026)
- [Key Papers to Read](#key-papers-to-read)
- [Relevance to Our HAR Research](#relevance-to-our-har-research)
- [Update Log](#update-log)

---

## The "Godfathers" of Deep Learning

### 🏅 Geoffrey Hinton
| Field | Details |
|-------|---------|
| **Affiliation** | University of Toronto (Emeritus); formerly Google Brain |
| **Accolades** | 2018 Turing Award; **2024 Nobel Prize in Physics** (with John Hopfield) |
| **Core Contributions** | Backpropagation, Boltzmann Machines, Dropout, AlexNet (2012) |
| **Current Focus** | AI existential risk; resigned from Google (2023) to speak freely about dangers of advanced AI |
| **Key Stance (2025–26)** | Advocates for global cooperation on AI safety; warns about deliberate misuse and technological unemployment |
| **Papers/Resources** | [AlexNet (2012)](https://papers.nips.cc/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html) · [Dropout (2014)](https://jmlr.org/papers/v15/srivastava14a.html) |

> **What to learn from him:** Foundational architecture intuitions (weight sharing, conv nets, regularization). His historical papers are required reading.

---

### 🏅 Yann LeCun
| Field | Details |
|-------|---------|
| **Affiliation** | NYU (Professor); Executive Chairman, **AMI Labs** (Paris) — left Meta Nov 2025 |
| **Accolades** | 2018 Turing Award; 2025 Queen Elizabeth Prize for Engineering |
| **Core Contributions** | Convolutional Neural Networks (LeNet), contrastive learning, energy-based models |
| **Current Focus** | **World Models** — building AI that understands physical reality, not just text. AMI Labs raised $1.03B (March 2026). |
| **Key Stance (2025–26)** | LLMs are insufficient for AGI; predicts an AI revolution within 3–5 years driven by world-model architectures. Says current AI lacks physical-world understanding despite language fluency. |
| **Papers/Resources** | [LeNet (1998)](http://yann.lecun.com/exdb/publis/pdf/lecun-01a.pdf) · [A Path Towards Autonomous Machine Intelligence (2022)](https://openreview.net/pdf?id=BZ5a1r-kVsf) |

> **What to learn from him:** Energy-based models, joint-embedding architectures, and SSL (self-supervised learning) — directly applicable to unsupervised HAR pretraining on wearable data.

---

### 🏅 Yoshua Bengio
| Field | Details |
|-------|---------|
| **Affiliation** | Université de Montréal; Co-president & Scientific Director, **LawZero** (nonprofit) |
| **Accolades** | 2018 Turing Award; most-cited computer scientist globally; first AI researcher to hit 1M Google Scholar citations (Nov 2025) |
| **Core Contributions** | Word embeddings, GANs (co-developer), attention mechanisms, deep generative models |
| **Current Focus** | **AI Safety** — launched LawZero in 2025 to build non-agentic "Scientist AI" that monitors dangerous AI systems. Pushing for mandatory safety testing. |
| **Key Stance (2025–26)** | Concerned that advanced AI is beginning to display deceptive traits; calls for regulatory oversight and safety-first development. |
| **Papers/Resources** | [Attention (Bahdanau et al., 2014)](https://arxiv.org/abs/1409.0473) · [GANs (2014)](https://arxiv.org/abs/1406.2661) · [Deep Learning textbook](https://www.deeplearningbook.org/) |

> **What to learn from him:** Attention mechanisms, generative modeling, self-supervised representation learning — foundations for sensor-based activity embedding models.

---

## New Generation Leaders

### 🔬 Andrej Karpathy
| Field | Details |
|-------|---------|
| **Affiliation** | Founder, **Eureka Labs** (AI education, est. 2024); formerly OpenAI co-founder, Tesla Autopilot Head |
| **Core Contributions** | cs231n (Stanford CV course), nanoGPT, Zero to Hero (YouTube series), Software 2.0/3.0 thesis |
| **Current Focus (2026)** | AI-native education; "agentic engineering" — coordinating coding agents rather than writing code directly. Coined "vibe coding." |
| **Key Stance** | Augmentation over autonomy ("Iron Man suit, not Iron Man robot"). LLMs as copilots, not replacements. Natural language as the new programming interface (Software 3.0). |
| **Resources** | [nanoGPT (GitHub)](https://github.com/karpathy/nanoGPT) · [Zero to Hero (YouTube)](https://youtube.com/@AndrejKarpathy) · [cs231n](http://cs231n.stanford.edu/) |

> **What to learn from him:** Transformer internals from first principles, efficient training practices, and how to build minimal but correct implementations — critical for our lightweight HAR models.

---

### 🔬 Ilya Sutskever
| Field | Details |
|-------|---------|
| **Affiliation** | Co-founder & Chief Scientist, **Safe Superintelligence (SSI)** (est. 2024, valued ~$32B in 2025) |
| **Core Contributions** | GPT series (OpenAI), AlexNet (with Hinton), sequence-to-sequence learning |
| **Current Focus** | "Safe Superintelligence" — building AGI safely as the singular mission, no products, no distractions |
| **Key Stance (2025–26)** | We've left the "age of scaling" (2020–2025) and are back to the "age of research with big computers." Pre-training data is finite; RL and new paradigms are needed. Pushes AGI timelines to 5–10+ years. |
| **Resources** | [Sequence to Sequence (2014)](https://arxiv.org/abs/1409.3215) · Dwarkesh Patel interview (Dec 2025) |

> **What to learn from him:** Scaling laws intuition, the shift toward RL-based post-training, and why pre-training alone won't solve intelligence — relevant for thinking about how we generalize across HAR subjects.

---

### 🔬 Demis Hassabis
| Field | Details |
|-------|---------|
| **Affiliation** | Co-founder & CEO, **Google DeepMind** |
| **Core Contributions** | AlphaGo, AlphaFold (protein structure prediction), AlphaChip, Gemini models |
| **Current Focus** | Scaling frontier models (Gemini 2.5/3) + AI for science (drug discovery, genomics, materials). Reasoning-focused AI. |
| **Key Stance** | Largest systems unlock the most scientific value. Betting on scale + specialization for real-world impact. |
| **Resources** | [AlphaFold2 (2021)](https://www.nature.com/articles/s41586-021-03819-2) · [Gemini 2.5 (2025)](https://deepmind.google/technologies/gemini/) |

> **What to learn from him:** Multi-modal reasoning architectures, efficient transformer variants (from Gemini), and how to frame domain-specific AI (science) contributions.

---

### 🔬 Fei-Fei Li
| Field | Details |
|-------|---------|
| **Affiliation** | Stanford HAI (Human-Centered AI Institute); Co-founder, **World Labs** |
| **Core Contributions** | ImageNet (large-scale vision dataset), pioneering visual recognition benchmarks |
| **Current Focus** | Spatial intelligence — 3D world understanding beyond 2D images; AI for healthcare |
| **Resources** | [ImageNet (2009)](https://image-net.org/static_files/papers/imagenet_cvpr09.pdf) · [World Labs](https://worldlabs.ai) |

> **What to learn from her:** Dataset construction rigor, benchmark design, and how large-scale labeled data enabled modern DL — directly maps to CAPTURE-24 dataset best practices.

---

### 🔬 Pieter Abbeel
| Field | Details |
|-------|---------|
| **Affiliation** | UC Berkeley; Co-founder, **Covariant** (robotic AI) |
| **Core Contributions** | Imitation learning, reinforcement learning from demonstrations (LfD), robot learning |
| **Current Focus** | Vision-Language-Action (VLA) models for robotics; multimodal policy learning (VideoMimic, MultiGen — CoRL 2025) |
| **Resources** | [Publications list](https://people.eecs.berkeley.edu/~pabbeel/publications.html) |

> **What to learn from him:** RL from demonstrations and imitation learning — analogous to learning activity patterns from labeled sequences in HAR.

---

## Top Research Labs

### 🏢 Google DeepMind
| | |
|---|---|
| **Focus** | Frontier models (Gemini), reasoning, robotics, AI for science |
| **Key 2025–26 Work** | Gemini 2.5/3 (reasoning-first), AlphaFold extensions, Genie 3 (world models for video), Veo 3.1 (video generation) |
| **Why Follow** | Architecture innovations in efficient transformers, multi-modal models, and reasoning at scale |
| **Links** | [deepmind.google](https://deepmind.google) · [Google Scholar](https://scholar.google.com/citations?user=deepmind) |

---

### 🏢 OpenAI
| | |
|---|---|
| **Focus** | GPT-5 and variants, agentic AI, safety |
| **Key 2025–26 Work** | GPT-5 (dominant enterprise model), reasoning chains, RLHF/RLAIF advances, o1/o3 reasoning models |
| **Why Follow** | Best practices in post-training (RLHF, RLAIF), safety-capability tradeoffs |
| **Links** | [openai.com/research](https://openai.com/research) |

---

### 🏢 Meta FAIR (Fundamental AI Research)
| | |
|---|---|
| **Focus** | Open-source AI, LLaMA models, embodied AI agents |
| **Key 2025–26 Work** | LLaMA 4, open-weight models, embodied agents framework, multimodal research |
| **Why Follow** | Best open-source model ecosystem; FAIR publishes heavily on self-supervised learning and efficient architectures |
| **Links** | [ai.meta.com/research](https://ai.meta.com/research/) |

---

### 🏢 Anthropic
| | |
|---|---|
| **Focus** | Safe and interpretable AI (Claude models), Constitutional AI, Responsible Scaling Policy |
| **Key 2025–26 Work** | Claude Opus 4 / Sonnet 4, ASL-3 protections, interpretability research |
| **Why Follow** | Best practices in model evaluation, safety, and alignment — increasingly required in applied/published research |
| **Links** | [anthropic.com/research](https://www.anthropic.com/research) |

---

### 🏢 DeepSeek (China)
| | |
|---|---|
| **Focus** | Open-weight frontier models, efficient training |
| **Key 2025–26 Work** | **DeepSeek-R1** (Jan 2025) — open-sourced a reasoning model matching proprietary competitors using RL post-training. Huge industry impact ("DeepSeek moment"). |
| **Why Follow** | Proves efficient training + RL can match scale. Their open training recipes are directly usable. |
| **Links** | [github.com/deepseek-ai](https://github.com/deepseek-ai) · [DeepSeek-R1 paper](https://arxiv.org/abs/2501.12948) |

---

### 🏢 Mila (Quebec AI Institute)
| | |
|---|---|
| **Focus** | Academic deep learning research, NLP, generalization |
| **Key People** | Yoshua Bengio (founder), Aaron Courville, Pascal Vincent |
| **Why Follow** | Strong publication record in representation learning and generalization — relevant to cross-subject HAR generalization |
| **Links** | [mila.quebec](https://mila.quebec) |

---

## Current Macro Trends (2025–2026)

These are the dominant research directions right now. Knowing these helps frame our contributions.

| Trend | Description | Relevance to HAR |
|-------|-------------|-----------------|
| **Reasoning over Scaling** | Labs are pivoting from "bigger = better" to inference-time reasoning and RL post-training | Train efficient models that reason about activity sequences |
| **Agentic AI** | Models that plan, act, self-correct in real-world pipelines | Long-horizon activity recognition, continual learning |
| **Self-Supervised / SSL** | Learning from unlabeled data via masked prediction, contrastive methods | HAR pretraining on unlabeled wearable data (huge opportunity) |
| **Efficient Architectures** | Models with fewer parameters that match large models via better design | Directly aligns with PatchHAR-Lite goal (~170K params) |
| **World Models** | LeCun's thesis: AI must predict future states of the world, not just text | Motion prediction, sensor-based world modeling |
| **RL Post-Training** | Using RL (not just supervised learning) to improve model behavior | Reward-shaped activity classification, online adaptation |
| **Open-Weight Models** | DeepSeek moment: open models matching closed ones | Use open models as backbones or baselines in HAR papers |
| **Multimodal Fusion** | Combining vision + text + sensor data | IMU + video + metadata fusion for richer HAR |
| **Interpretability** | Understanding why models decide what they do | Explaining activity classifications — important for health apps |

---

## Key Papers to Read

Papers ordered by relevance to our research direction.

### Self-Supervised Learning & Representation
- [ ] **SimCLR** (Chen et al., 2020) — contrastive self-supervised learning
- [ ] **MAE** (He et al., 2022) — masked autoencoders for self-supervised pretraining
- [ ] **BYOL** (Grill et al., 2020) — no negative pairs SSL
- [ ] **LIMU-BERT** (Xu et al., 2021) — BERT pretraining for IMU data ⭐ *very relevant*

### Efficient Architectures
- [ ] **MobileNetV3** (Howard et al., 2019) — efficient CNN design
- [ ] **EfficientNet** (Tan & Le, 2019) — compound scaling
- [ ] **TinyBERT** (Jiao et al., 2020) — model compression
- [ ] **PatchTST** (Nie et al., 2023) — patching for time-series transformers ⭐

### Reasoning & RL
- [ ] **DeepSeek-R1** (2025) — RL-based reasoning without supervised fine-tuning
- [ ] **InstructGPT** (Ouyang et al., 2022) — RLHF foundation

### HAR & Wearable Sensing
- [ ] **CAPTURE-24 Dataset paper** — our core benchmark
- [ ] **Attend-and-Discriminate** (Abedin et al., 2021) — attention for HAR
- [ ] **IMU2Clip** (Moon et al., 2022) — contrastive IMU + text for HAR
- [ ] **HART** (2022) — hierarchical transformer for HAR ⭐

---

## Relevance to Our HAR Research

| Researcher/Lab | Direct Takeaway for Us |
|---------------|----------------------|
| **LeCun (World Models)** | Self-supervised pretraining on accelerometer sequences; joint-embedding SSL |
| **Bengio (Representation Learning)** | Attention modules, embedding quality, cross-subject generalization |
| **Karpathy (nanoGPT, patching)** | Patch-based tokenization of sensor windows → PatchHAR |
| **Meta FAIR** | Open-weight model backbones; efficient SSL recipes |
| **DeepSeek (R1)** | RL post-training ideas for adaptive HAR |
| **Abbeel (Imitation Learning)** | Demo-based learning — translate to few-shot HAR with seed labels |
| **DeepMind (Gemini)** | Multi-scale temporal attention patterns |

### Architecture Contributions Alignment

| Our Contribution | Related Prior Art to Cite |
|-----------------|--------------------------|
| **ARPE** (Adaptive Relative Positional Encoding) | RoPE (Su et al., 2023), ALiBi (Press et al., 2022) |
| **SCTPre** (Self-Supervised Contrastive Pretraining) | SimCLR, LIMU-BERT, IMU2Clip |
| **PTP** (Patch-based Tokenization) | PatchTST, nanoGPT patch approach |
| **CSSD** (Cross-Subject Style Disentanglement) | Domain adaptation literature, subject-invariant HAR |
| **ASTA** (Asymmetric Temporal Attention) | Longformer, local attention mechanisms |

---

## Update Log

| Date | What Changed |
|------|-------------|
| June 2026 | Initial file created — profiles for 8 researchers, 6 labs, macro trends |
| _next update_ | Add new papers from NeurIPS 2026 / ICLR 2026 |

---

## How to Use This File

1. **Before writing a paper section:** check the relevant researchers and cite their foundational work.
2. **When proposing a new module:** look at the macro trends table — does your idea align with what's hot?
3. **Monthly update:** scan arXiv + lab blogs, add new papers to "Key Papers to Read."
4. **Before submission:** verify the "Relevance to HAR" table is reflected in your related work section.

---

*Maintained in: `docs/ai_researchers_tracker.md`*
*Push updates: `git add docs/ai_researchers_tracker.md && git commit -m "update: AI researchers tracker [month year]"`*
