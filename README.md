<div align="center">

# 🧠 Awesome LLM

[![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)
[![GitHub Stars](https://img.shields.io/github/stars/simonpierreboucher02/awesome-llm?style=flat-square&logo=github&color=yellow)](https://github.com/simonpierreboucher02/awesome-llm/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/simonpierreboucher02/awesome-llm?style=flat-square&logo=github&color=blue)](https://github.com/simonpierreboucher02/awesome-llm/network)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](http://makeapullrequest.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-purple.svg?style=flat-square)](https://opensource.org/licenses/MIT)
[![Last Updated](https://img.shields.io/badge/Last%20Updated-February%202026-orange?style=flat-square)](https://github.com/simonpierreboucher02/awesome-llm)
[![Maintained](https://img.shields.io/badge/Maintained-yes-green.svg?style=flat-square)](https://github.com/simonpierreboucher02/awesome-llm)
[![Built with Claude](https://img.shields.io/badge/Built%20with-Claude%20Sonnet%204.6-blueviolet?style=flat-square&logo=anthropic)](https://www.anthropic.com)

**A legendary, curated list of everything about Large Language Models (LLMs)**

*From foundational papers to production deployment — the most complete LLM reference on GitHub.*

---

**Author:** [Simon-Pierre Boucher](https://www.spboucher.ai) · [spbou4@protonmail.com](mailto:spbou4@protonmail.com) · [www.spboucher.ai](https://www.spboucher.ai)

**Curated with:** [Claude Sonnet 4.6](https://www.anthropic.com) by Anthropic

---

[Models](#-models) • [Frameworks](#-frameworks--orchestration) • [Fine-Tuning](#-fine-tuning--training) • [RAG](#-rag--retrieval) • [Agents](#-agents--multi-agent) • [Inference](#-inference--deployment) • [Evaluation](#-evaluation--benchmarks) • [Observability](#-observability--monitoring) • [Prompt Engineering](#-prompt-engineering) • [Safety](#-safety--alignment) • [Datasets](#-datasets) • [Courses](#-courses--learning) • [Papers](#-foundational-papers) • [APIs](#-apis--providers) • [Tools](#-tools--utilities) • [Communities](#-communities--blogs)

</div>

---

## 📖 Contents

- [🤖 Models](#-models)
- [⚙️ Frameworks & Orchestration](#️-frameworks--orchestration)
- [🎯 Fine-Tuning & Training](#-fine-tuning--training)
- [🔍 RAG & Retrieval](#-rag--retrieval)
- [🕵️ Agents & Multi-Agent](#️-agents--multi-agent)
- [🚀 Inference & Deployment](#-inference--deployment)
- [📊 Evaluation & Benchmarks](#-evaluation--benchmarks)
- [🔭 Observability & Monitoring](#-observability--monitoring)
- [✍️ Prompt Engineering](#️-prompt-engineering)
- [🛡️ Safety & Alignment](#️-safety--alignment)
- [📦 Datasets](#-datasets)
- [🎓 Courses & Learning](#-courses--learning)
- [📄 Foundational Papers](#-foundational-papers)
- [🌐 APIs & Providers](#-apis--providers)
- [🧰 Tools & Utilities](#-tools--utilities)
- [🏛️ Communities & Blogs](#️-communities--blogs)

---

## 🤖 Models

### Proprietary / API Models

| Model | Organization | Context Window | Strengths | Status |
|-------|-------------|----------------|-----------|--------|
| **GPT-5** | OpenAI | 128K | Coding, reasoning, consistency | ![Active](https://img.shields.io/badge/Active-green?style=flat-square) |
| **Claude Opus 4.6** | Anthropic | 200K | Deep analysis, long docs, SWE | ![Active](https://img.shields.io/badge/Active-green?style=flat-square) |
| **Claude Sonnet 4.6** | Anthropic | 200K | Balance of speed & intelligence | ![Active](https://img.shields.io/badge/Active-green?style=flat-square) |
| **Claude Haiku 4.5** | Anthropic | 200K | Speed, cost-efficiency | ![Active](https://img.shields.io/badge/Active-green?style=flat-square) |
| **Gemini 3 Pro** | Google DeepMind | 1M | Multimodal, #1 LM Arena | ![Active](https://img.shields.io/badge/Active-green?style=flat-square) |
| **Gemini 2.5 Flash** | Google DeepMind | 1M | Speed + reasoning | ![Active](https://img.shields.io/badge/Active-green?style=flat-square) |
| **Grok 4.1** | xAI | 1M | Real-time web, reasoning | ![Active](https://img.shields.io/badge/Active-green?style=flat-square) |
| **o3 / o4-mini** | OpenAI | 128K | Math, science, step-by-step | ![Active](https://img.shields.io/badge/Active-green?style=flat-square) |
| **Mistral Large 3** | Mistral AI | 128K | European, enterprise | ![Active](https://img.shields.io/badge/Active-green?style=flat-square) |
| **Command R+** | Cohere | 128K | Enterprise RAG, retrieval | ![Active](https://img.shields.io/badge/Active-green?style=flat-square) |

### Open-Source / Open-Weight Models

| Model | Organization | Parameters | License | Context |
|-------|-------------|------------|---------|---------|
| **Llama 4 Maverick** | Meta | MoE | Llama 4 | 1M |
| **Llama 4 Scout** | Meta | MoE | Llama 4 | 10M ⚡ |
| **Llama 3.3 70B** | Meta | 70B | Llama 3 | 128K |
| **Mistral 7B v0.3** | Mistral AI | 7B | Apache 2.0 | 32K |
| **Mistral Medium 3.1** | Mistral AI | — | Apache 2.0 | 128K |
| **Mixtral 8x22B** | Mistral AI | 141B MoE | Apache 2.0 | 64K |
| **DeepSeek-V3** | DeepSeek | 671B MoE | MIT | 128K |
| **DeepSeek-R1** | DeepSeek | 671B | MIT | 128K |
| **Qwen2.5-72B** | Alibaba | 72B | Apache 2.0 | 128K |
| **Phi-4** | Microsoft | 14B | MIT | 16K |
| **Gemma 3** | Google | 27B | Gemma | 128K |
| **GLM-4** | Zhipu AI | — | — | 128K |
| **Falcon 3** | TII UAE | 10B | TII Falcon | 32K |

### Benchmark Leaderboards

[![LM Arena](https://img.shields.io/badge/LM%20Arena-Leaderboard-blue?style=flat-square)](https://lmarena.ai)
[![Artificial Analysis](https://img.shields.io/badge/Artificial%20Analysis-LLM%20Rankings-orange?style=flat-square)](https://artificialanalysis.ai/leaderboards/models)
[![Open LLM Leaderboard](https://img.shields.io/badge/HuggingFace-Open%20LLM%20Leaderboard-yellow?style=flat-square)](https://huggingface.co/spaces/HuggingFaceH4/open_llm_leaderboard)
[![Vellum Leaderboard](https://img.shields.io/badge/Vellum-LLM%20Leaderboard-purple?style=flat-square)](https://www.vellum.ai/llm-leaderboard)
[![LLM Stats](https://img.shields.io/badge/LLM%20Stats-Benchmarks-red?style=flat-square)](https://llm-stats.com)

---

## ⚙️ Frameworks & Orchestration

### LLM Application Frameworks

| Tool | Stars | Description | Language |
|------|-------|-------------|----------|
| **[LangChain](https://github.com/langchain-ai/langchain)** | ![Stars](https://img.shields.io/github/stars/langchain-ai/langchain?style=flat-square) | The most popular LLM framework for building applications | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **[LlamaIndex](https://github.com/run-llama/llama_index)** | ![Stars](https://img.shields.io/github/stars/run-llama/llama_index?style=flat-square) | Data framework for LLM-based applications; RAG-focused | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **[Haystack](https://github.com/deepset-ai/haystack)** | ![Stars](https://img.shields.io/github/stars/deepset-ai/haystack?style=flat-square) | End-to-end NLP framework for RAG & search pipelines | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **[Semantic Kernel](https://github.com/microsoft/semantic-kernel)** | ![Stars](https://img.shields.io/github/stars/microsoft/semantic-kernel?style=flat-square) | Microsoft SDK for AI orchestration; enterprise-grade | ![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **[DSPy](https://github.com/stanfordnlp/dspy)** | ![Stars](https://img.shields.io/github/stars/stanfordnlp/dspy?style=flat-square) | Programming framework for optimizing LM prompts & weights | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **[Instructor](https://github.com/jxnl/instructor)** | ![Stars](https://img.shields.io/github/stars/jxnl/instructor?style=flat-square) | Structured outputs from LLMs using Pydantic | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **[Langflow](https://github.com/langflow-ai/langflow)** | ![Stars](https://img.shields.io/github/stars/langflow-ai/langflow?style=flat-square) | Low-code visual builder for LLM apps and RAG pipelines | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **[Flowise](https://github.com/FlowiseAI/Flowise)** | ![Stars](https://img.shields.io/github/stars/FlowiseAI/Flowise?style=flat-square) | Drag & drop UI for building LLM flows | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) |
| **[Vercel AI SDK](https://github.com/vercel/ai)** | ![Stars](https://img.shields.io/github/stars/vercel/ai?style=flat-square) | TypeScript toolkit for building AI-powered applications | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) |
| **[Outlines](https://github.com/dottxt-ai/outlines)** | ![Stars](https://img.shields.io/github/stars/dottxt-ai/outlines?style=flat-square) | Structured text generation with guaranteed output formats | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **[Guidance](https://github.com/guidance-ai/guidance)** | ![Stars](https://img.shields.io/github/stars/guidance-ai/guidance?style=flat-square) | Microsoft's language for controlling LLMs | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **[Marvin](https://github.com/prefecthq/marvin)** | ![Stars](https://img.shields.io/github/stars/prefecthq/marvin?style=flat-square) | AI toolkit for building reliable natural language interfaces | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |

---

## 🎯 Fine-Tuning & Training

### Training Infrastructure

| Tool | Stars | Description |
|------|-------|-------------|
| **[Hugging Face Transformers](https://github.com/huggingface/transformers)** | ![Stars](https://img.shields.io/github/stars/huggingface/transformers?style=flat-square) | The gold standard library for working with transformer models |
| **[DeepSpeed](https://github.com/microsoft/DeepSpeed)** | ![Stars](https://img.shields.io/github/stars/microsoft/DeepSpeed?style=flat-square) | Deep learning optimization library for distributed training |
| **[Megatron-LM](https://github.com/NVIDIA/Megatron-LM)** | ![Stars](https://img.shields.io/github/stars/NVIDIA/Megatron-LM?style=flat-square) | NVIDIA framework for large-scale transformer training |
| **[FSDP (PyTorch)](https://pytorch.org/docs/stable/fsdp.html)** | — | Fully Sharded Data Parallel for training giant models |
| **[Axolotl](https://github.com/axolotl-ai-cloud/axolotl)** | ![Stars](https://img.shields.io/github/stars/axolotl-ai-cloud/axolotl?style=flat-square) | Streamlined LLM fine-tuning with YAML configs |
| **[LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory)** | ![Stars](https://img.shields.io/github/stars/hiyouga/LLaMA-Factory?style=flat-square) | Unified fine-tuning framework for 100+ LLMs |
| **[Unsloth](https://github.com/unslothai/unsloth)** | ![Stars](https://img.shields.io/github/stars/unslothai/unsloth?style=flat-square) | 2x faster, 70% less memory LLM fine-tuning |
| **[TRL (Transformer RL)](https://github.com/huggingface/trl)** | ![Stars](https://img.shields.io/github/stars/huggingface/trl?style=flat-square) | RLHF, PPO, DPO training by Hugging Face |
| **[OpenRLHF](https://github.com/OpenRLHF/OpenRLHF)** | ![Stars](https://img.shields.io/github/stars/OpenRLHF/OpenRLHF?style=flat-square) | Scalable RLHF framework with Ray + vLLM |
| **[torchtune](https://github.com/pytorch/torchtune)** | ![Stars](https://img.shields.io/github/stars/pytorch/torchtune?style=flat-square) | PyTorch-native LLM fine-tuning library |

### Parameter-Efficient Fine-Tuning (PEFT)

| Technique | Library | Description | Paper |
|-----------|---------|-------------|-------|
| **LoRA** | [PEFT](https://github.com/huggingface/peft) | Low-Rank Adaptation — add trainable rank decomposition matrices | [![arXiv](https://img.shields.io/badge/arXiv-2106.09685-B31B1B?style=flat-square)](https://arxiv.org/abs/2106.09685) |
| **QLoRA** | [bitsandbytes](https://github.com/bitsandbytes-foundation/bitsandbytes) | Quantized LoRA — 4-bit quantization + LoRA | [![arXiv](https://img.shields.io/badge/arXiv-2305.14314-B31B1B?style=flat-square)](https://arxiv.org/abs/2305.14314) |
| **DoRA** | [PEFT](https://github.com/huggingface/peft) | Weight-Decomposed Low-Rank Adaptation | [![arXiv](https://img.shields.io/badge/arXiv-2402.09353-B31B1B?style=flat-square)](https://arxiv.org/abs/2402.09353) |
| **Prefix Tuning** | [PEFT](https://github.com/huggingface/peft) | Prepend trainable tokens to input | [![arXiv](https://img.shields.io/badge/arXiv-2101.00190-B31B1B?style=flat-square)](https://arxiv.org/abs/2101.00190) |
| **Prompt Tuning** | [PEFT](https://github.com/huggingface/peft) | Soft prompt optimization | [![arXiv](https://img.shields.io/badge/arXiv-2104.08691-B31B1B?style=flat-square)](https://arxiv.org/abs/2104.08691) |
| **IA³** | [PEFT](https://github.com/huggingface/peft) | Infused Adapter by Inhibiting and Amplifying | [![arXiv](https://img.shields.io/badge/arXiv-2205.05638-B31B1B?style=flat-square)](https://arxiv.org/abs/2205.05638) |

### Alignment & Preference Optimization

| Method | Description | Paper |
|--------|-------------|-------|
| **RLHF + PPO** | Reinforcement Learning from Human Feedback | [![arXiv](https://img.shields.io/badge/arXiv-2203.02155-B31B1B?style=flat-square)](https://arxiv.org/abs/2203.02155) |
| **DPO** | Direct Preference Optimization — stable RLHF alternative | [![arXiv](https://img.shields.io/badge/arXiv-2305.18290-B31B1B?style=flat-square)](https://arxiv.org/abs/2305.18290) |
| **ORPO** | Odds Ratio Preference Optimization | [![arXiv](https://img.shields.io/badge/arXiv-2403.07691-B31B1B?style=flat-square)](https://arxiv.org/abs/2403.07691) |
| **SimPO** | Simple Preference Optimization | [![arXiv](https://img.shields.io/badge/arXiv-2405.14734-B31B1B?style=flat-square)](https://arxiv.org/abs/2405.14734) |
| **KTO** | Kahneman-Tversky Optimization | [![arXiv](https://img.shields.io/badge/arXiv-2402.01306-B31B1B?style=flat-square)](https://arxiv.org/abs/2402.01306) |
| **GRPO / DAPO** | Group Relative Policy Optimization variants | [![arXiv](https://img.shields.io/badge/arXiv-2402.03300-B31B1B?style=flat-square)](https://arxiv.org/abs/2402.03300) |

---

## 🔍 RAG & Retrieval

### RAG Frameworks

| Tool | Stars | Description |
|------|-------|-------------|
| **[LlamaIndex](https://github.com/run-llama/llama_index)** | ![Stars](https://img.shields.io/github/stars/run-llama/llama_index?style=flat-square) | Data ingestion, indexing & querying framework for RAG |
| **[Haystack](https://github.com/deepset-ai/haystack)** | ![Stars](https://img.shields.io/github/stars/deepset-ai/haystack?style=flat-square) | Composable pipelines for RAG & document QA |
| **[RAGFlow](https://github.com/infiniflow/ragflow)** | ![Stars](https://img.shields.io/github/stars/infiniflow/ragflow?style=flat-square) | Deep document understanding RAG engine |
| **[FastRAG](https://github.com/IntelLabs/fastRAG)** | ![Stars](https://img.shields.io/github/stars/IntelLabs/fastRAG?style=flat-square) | Intel's efficient RAG research framework |
| **[Verba](https://github.com/weaviate/Verba)** | ![Stars](https://img.shields.io/github/stars/weaviate/Verba?style=flat-square) | Weaviate's open-source RAG chatbot |
| **[Cognita](https://github.com/truefoundry/cognita)** | ![Stars](https://img.shields.io/github/stars/truefoundry/cognita?style=flat-square) | Modular, production-ready RAG framework |
| **[R2R](https://github.com/SciPhi-AI/R2R)** | ![Stars](https://img.shields.io/github/stars/SciPhi-AI/R2R?style=flat-square) | RAG-to-Riches: complete RAG backend solution |

### Vector Databases

| Database | Type | Stars | Best For |
|----------|------|-------|---------|
| **[Chroma](https://github.com/chroma-core/chroma)** | Open-source | ![Stars](https://img.shields.io/github/stars/chroma-core/chroma?style=flat-square) | Dev & prototyping |
| **[Weaviate](https://github.com/weaviate/weaviate)** | Open-source | ![Stars](https://img.shields.io/github/stars/weaviate/weaviate?style=flat-square) | Production, multi-modal |
| **[Qdrant](https://github.com/qdrant/qdrant)** | Open-source | ![Stars](https://img.shields.io/github/stars/qdrant/qdrant?style=flat-square) | High performance, Rust |
| **[Milvus](https://github.com/milvus-io/milvus)** | Open-source | ![Stars](https://img.shields.io/github/stars/milvus-io/milvus?style=flat-square) | Billion-scale vectors |
| **[Pinecone](https://www.pinecone.io)** | Managed SaaS | — | Enterprise scale |
| **[pgvector](https://github.com/pgvector/pgvector)** | PostgreSQL ext | ![Stars](https://img.shields.io/github/stars/pgvector/pgvector?style=flat-square) | SQL-native vector search |
| **[LanceDB](https://github.com/lancedb/lancedb)** | Open-source | ![Stars](https://img.shields.io/github/stars/lancedb/lancedb?style=flat-square) | Multimodal, serverless |
| **[Vespa](https://github.com/vespa-engine/vespa)** | Open-source | ![Stars](https://img.shields.io/github/stars/vespa-engine/vespa?style=flat-square) | Search + ML at scale |

### Embedding Models

| Model | Organization | Dimensions | License |
|-------|-------------|------------|---------|
| **text-embedding-3-large** | OpenAI | 3072 | Proprietary |
| **text-embedding-3-small** | OpenAI | 1536 | Proprietary |
| **embed-v4** | Cohere | 1024 | Proprietary |
| **Mistral Embed** | Mistral AI | 1024 | Proprietary |
| **[BGE-M3](https://huggingface.co/BAAI/bge-m3)** | BAAI | 1024 | MIT |
| **[E5-Mistral](https://huggingface.co/intfloat/e5-mistral-7b-instruct)** | Microsoft | 4096 | MIT |
| **[GTE-Qwen2](https://huggingface.co/Alibaba-NLP/gte-Qwen2-7B-instruct)** | Alibaba | 3584 | Apache 2.0 |
| **[nomic-embed-text](https://huggingface.co/nomic-ai/nomic-embed-text-v1.5)** | Nomic AI | 768 | Apache 2.0 |

### Advanced RAG Techniques

| Technique | Description |
|-----------|-------------|
| **Hybrid Search** | Combines dense (vector) + sparse (BM25) retrieval |
| **HyDE** | Hypothetical Document Embeddings for better retrieval |
| **RAPTOR** | Recursive Abstractive Processing for Tree-Organized Retrieval |
| **Self-RAG** | Model decides when and what to retrieve |
| **CRAG** | Corrective RAG with adaptive retrieval |
| **GraphRAG** | Graph-based knowledge retrieval (Microsoft) |
| **ColPali** | Multimodal RAG over document images |

---

## 🕵️ Agents & Multi-Agent

### Agent Frameworks

| Framework | Stars | Best For | Production Ready |
|-----------|-------|---------|-----------------|
| **[LangGraph](https://github.com/langchain-ai/langgraph)** | ![Stars](https://img.shields.io/github/stars/langchain-ai/langgraph?style=flat-square) | Stateful, graph-based multi-agent workflows | ![Yes](https://img.shields.io/badge/Yes-green?style=flat-square) |
| **[CrewAI](https://github.com/crewAIInc/crewAI)** | ![Stars](https://img.shields.io/github/stars/crewAIInc/crewAI?style=flat-square) | Role-based multi-agent teams | ![Yes](https://img.shields.io/badge/Yes-green?style=flat-square) |
| **[AutoGen](https://github.com/microsoft/autogen)** | ![Stars](https://img.shields.io/github/stars/microsoft/autogen?style=flat-square) | Microsoft's flexible conversational agents | ![Yes](https://img.shields.io/badge/Yes-green?style=flat-square) |
| **[Microsoft Agent Framework](https://github.com/microsoft/semantic-kernel)** | ![Stars](https://img.shields.io/github/stars/microsoft/semantic-kernel?style=flat-square) | AutoGen + Semantic Kernel unified (2026) | ![Yes](https://img.shields.io/badge/Yes-green?style=flat-square) |
| **[Agency Swarm](https://github.com/VRSEN/agency-swarm)** | ![Stars](https://img.shields.io/github/stars/VRSEN/agency-swarm?style=flat-square) | Agent swarm orchestration | ![Beta](https://img.shields.io/badge/Beta-orange?style=flat-square) |
| **[OpenAI Swarm](https://github.com/openai/swarm)** | ![Stars](https://img.shields.io/github/stars/openai/swarm?style=flat-square) | Lightweight multi-agent orchestration by OpenAI | ![Experimental](https://img.shields.io/badge/Experimental-yellow?style=flat-square) |
| **[Agno](https://github.com/agno-agi/agno)** | ![Stars](https://img.shields.io/github/stars/agno-agi/agno?style=flat-square) | Fast, memory-efficient agent framework | ![Active](https://img.shields.io/badge/Active-green?style=flat-square) |
| **[PydanticAI](https://github.com/pydantic/pydantic-ai)** | ![Stars](https://img.shields.io/github/stars/pydantic/pydantic-ai?style=flat-square) | Agent framework by the Pydantic team | ![Active](https://img.shields.io/badge/Active-green?style=flat-square) |
| **[Smolagents](https://github.com/huggingface/smolagents)** | ![Stars](https://img.shields.io/github/stars/huggingface/smolagents?style=flat-square) | Minimal agents library by Hugging Face | ![Active](https://img.shields.io/badge/Active-green?style=flat-square) |
| **[Bee Agent Framework](https://github.com/i-am-bee/bee-agent-framework)** | ![Stars](https://img.shields.io/github/stars/i-am-bee/bee-agent-framework?style=flat-square) | IBM's production-ready agent framework | ![Active](https://img.shields.io/badge/Active-green?style=flat-square) |

### Computer Use / Browser Agents

| Tool | Stars | Description |
|------|-------|-------------|
| **[Browser Use](https://github.com/browser-use/browser-use)** | ![Stars](https://img.shields.io/github/stars/browser-use/browser-use?style=flat-square) | Make websites accessible for AI agents |
| **[Open Interpreter](https://github.com/OpenInterpreter/open-interpreter)** | ![Stars](https://img.shields.io/github/stars/OpenInterpreter/open-interpreter?style=flat-square) | Natural language interface for your computer |
| **[SWE-agent](https://github.com/princeton-nlp/SWE-agent)** | ![Stars](https://img.shields.io/github/stars/princeton-nlp/SWE-agent?style=flat-square) | Autonomous software engineering agent |
| **[Aider](https://github.com/Aider-AI/aider)** | ![Stars](https://img.shields.io/github/stars/Aider-AI/aider?style=flat-square) | AI pair programmer in your terminal |
| **[Claude Code](https://claude.ai/claude-code)** | — | Anthropic's official CLI for agentic coding |
| **[Devin](https://devin.ai)** | — | Autonomous software engineer by Cognition |

### Agent Protocols & Standards

| Standard | Organization | Description |
|----------|-------------|-------------|
| **[MCP (Model Context Protocol)](https://github.com/anthropics/model-context-protocol)** | Anthropic | Open standard for LLM-tool connectivity |
| **[A2A (Agent-to-Agent)](https://github.com/google/A2A)** | Google | Protocol for inter-agent communication |
| **[OpenAI Assistants API](https://platform.openai.com/docs/assistants)** | OpenAI | Stateful agents with tools and files |

---

## 🚀 Inference & Deployment

### Inference Engines

| Engine | Stars | Throughput | Best For |
|--------|-------|-----------|---------|
| **[vLLM](https://github.com/vllm-project/vllm)** | ![Stars](https://img.shields.io/github/stars/vllm-project/vllm?style=flat-square) | ~120-160 req/s | Production scale, continuous batching |
| **[TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM)** | ![Stars](https://img.shields.io/github/stars/NVIDIA/TensorRT-LLM?style=flat-square) | ~180-220 req/s | Max NVIDIA GPU performance |
| **[Ollama](https://github.com/ollama/ollama)** | ![Stars](https://img.shields.io/github/stars/ollama/ollama?style=flat-square) | ~1-3 req/s (local) | Local dev, prototyping |
| **[llama.cpp](https://github.com/ggerganov/llama.cpp)** | ![Stars](https://img.shields.io/github/stars/ggerganov/llama.cpp?style=flat-square) | CPU-optimized | CPU inference, edge devices |
| **[TGI (Text Generation Inference)](https://github.com/huggingface/text-generation-inference)** | ![Stars](https://img.shields.io/github/stars/huggingface/text-generation-inference?style=flat-square) | ~100-140 req/s | HuggingFace ecosystem |
| **[SGLang](https://github.com/sgl-project/sglang)** | ![Stars](https://img.shields.io/github/stars/sgl-project/sglang?style=flat-square) | Structured gen | Structured generation workloads |
| **[LMDeploy](https://github.com/InternLM/lmdeploy)** | ![Stars](https://img.shields.io/github/stars/InternLM/lmdeploy?style=flat-square) | Optimized | Quantization + deployment |
| **[ExLlamaV2](https://github.com/turboderp/exllamav2)** | ![Stars](https://img.shields.io/github/stars/turboderp/exllamav2?style=flat-square) | GPTQ-optimized | Consumer GPU inference |
| **[MLC LLM](https://github.com/mlc-ai/mlc-llm)** | ![Stars](https://img.shields.io/github/stars/mlc-ai/mlc-llm?style=flat-square) | Cross-platform | Browser, mobile, edge |

### Serving & API Layers

| Tool | Stars | Description |
|------|-------|-------------|
| **[LiteLLM](https://github.com/BerriAI/litellm)** | ![Stars](https://img.shields.io/github/stars/BerriAI/litellm?style=flat-square) | Universal LLM API proxy (100+ models) |
| **[LocalAI](https://github.com/mudler/LocalAI)** | ![Stars](https://img.shields.io/github/stars/mudler/LocalAI?style=flat-square) | OpenAI-compatible local API server |
| **[BentoML](https://github.com/bentoml/BentoML)** | ![Stars](https://img.shields.io/github/stars/bentoml/BentoML?style=flat-square) | Build and deploy AI services |
| **[Ray Serve](https://github.com/ray-project/ray)** | ![Stars](https://img.shields.io/github/stars/ray-project/ray?style=flat-square) | Scalable model serving with Ray |
| **[Triton Inference Server](https://github.com/triton-inference-server/server)** | ![Stars](https://img.shields.io/github/stars/triton-inference-server/server?style=flat-square) | NVIDIA's multi-framework model server |
| **[llm-d](https://github.com/llm-d/llm-d)** | ![Stars](https://img.shields.io/github/stars/llm-d/llm-d?style=flat-square) | K8s-native distributed LLM serving (2025) |

### Quantization Tools

| Tool | Method | Description |
|------|--------|-------------|
| **[bitsandbytes](https://github.com/bitsandbytes-foundation/bitsandbytes)** | 4-bit / 8-bit | Accessible 4-bit/8-bit quantization |
| **[GPTQ](https://github.com/AutoGPTQ/AutoGPTQ)** | GPTQ | Post-training quantization for GPT models |
| **[AWQ](https://github.com/mit-han-lab/llm-awq)** | AWQ | Activation-aware Weight Quantization |
| **[GGUF/llama.cpp](https://github.com/ggerganov/llama.cpp)** | GGUF | Universal quantized format for local use |
| **[AutoRound](https://github.com/intel/auto-round)** | Advanced rounding | Intel's sign-gradient quantization |

---

## 📊 Evaluation & Benchmarks

### Evaluation Frameworks

| Tool | Stars | Description |
|------|-------|-------------|
| **[LM Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness)** | ![Stars](https://img.shields.io/github/stars/EleutherAI/lm-evaluation-harness?style=flat-square) | EleutherAI's unified benchmark framework |
| **[HELM](https://github.com/stanford-crfm/helm)** | ![Stars](https://img.shields.io/github/stars/stanford-crfm/helm?style=flat-square) | Holistic Evaluation of Language Models (Stanford) |
| **[DeepEval](https://github.com/confident-ai/deepeval)** | ![Stars](https://img.shields.io/github/stars/confident-ai/deepeval?style=flat-square) | LLM evaluation framework with 14+ metrics |
| **[RAGAS](https://github.com/explodinggradients/ragas)** | ![Stars](https://img.shields.io/github/stars/explodinggradients/ragas?style=flat-square) | RAG-specific evaluation framework |
| **[TruLens](https://github.com/truera/trulens)** | ![Stars](https://img.shields.io/github/stars/truera/trulens?style=flat-square) | Evaluate and track LLM applications |
| **[Promptfoo](https://github.com/promptfoo/promptfoo)** | ![Stars](https://img.shields.io/github/stars/promptfoo/promptfoo?style=flat-square) | Test & evaluate prompts and LLM outputs |
| **[Evals (OpenAI)](https://github.com/openai/evals)** | ![Stars](https://img.shields.io/github/stars/openai/evals?style=flat-square) | OpenAI's evaluation framework |
| **[BrainTrust](https://www.braintrustdata.com)** | — | Evaluation platform with CI/CD integration |
| **[Evidently AI](https://github.com/evidentlyai/evidently)** | ![Stars](https://img.shields.io/github/stars/evidentlyai/evidently?style=flat-square) | ML & LLM monitoring and evaluation |

### Key Benchmarks

| Benchmark | Domain | Metric | Difficulty |
|-----------|--------|--------|-----------|
| **MMLU-Pro** | Multi-task reasoning | Accuracy | ![Hard](https://img.shields.io/badge/Hard-red?style=flat-square) |
| **MATH-500** | Mathematical reasoning | Accuracy | ![Very Hard](https://img.shields.io/badge/Very%20Hard-darkred?style=flat-square) |
| **AIME 2025** | Competition math | Pass@1 | ![Olympiad](https://img.shields.io/badge/Olympiad-black?style=flat-square) |
| **HumanEval+** | Code generation | Pass@k | ![Hard](https://img.shields.io/badge/Hard-red?style=flat-square) |
| **SWE-bench** | Software engineering | % resolved | ![Very Hard](https://img.shields.io/badge/Very%20Hard-darkred?style=flat-square) |
| **[ClawBench](https://claw-bench.com/)** | Browser agents | Task success | ![Hard](https://img.shields.io/badge/Hard-red?style=flat-square) |
| **GPQA Diamond** | Graduate-level QA | Accuracy | ![Expert](https://img.shields.io/badge/Expert-purple?style=flat-square) |
| **BIG-Bench Hard** | Diverse reasoning | Accuracy | ![Hard](https://img.shields.io/badge/Hard-red?style=flat-square) |
| **HellaSwag** | Common sense | Accuracy | ![Medium](https://img.shields.io/badge/Medium-yellow?style=flat-square) |
| **TruthfulQA** | Truthfulness | MC accuracy | ![Medium](https://img.shields.io/badge/Medium-yellow?style=flat-square) |
| **MBPP / MBPP+** | Python programming | Pass@k | ![Medium](https://img.shields.io/badge/Medium-yellow?style=flat-square) |
| **MT-Bench** | Multi-turn dialogue | GPT-4 score | ![Medium](https://img.shields.io/badge/Medium-yellow?style=flat-square) |
| **AlpacaEval 2.0** | Instruction following | Win rate | ![Medium](https://img.shields.io/badge/Medium-yellow?style=flat-square) |
| **Arena Hard** | Head-to-head quality | Win rate | ![Hard](https://img.shields.io/badge/Hard-red?style=flat-square) |

---

## 🔭 Observability & Monitoring

| Platform | Stars | Open Source | Best For |
|----------|-------|-------------|---------|
| **[Langfuse](https://github.com/langfuse/langfuse)** | ![Stars](https://img.shields.io/github/stars/langfuse/langfuse?style=flat-square) | ![OSS](https://img.shields.io/badge/MIT-green?style=flat-square) | Full tracing, self-hostable, 19K+ stars |
| **[LangSmith](https://smith.langchain.com)** | — | ![Proprietary](https://img.shields.io/badge/Proprietary-gray?style=flat-square) | Best for LangChain ecosystem |
| **[W&B Weave](https://github.com/wandb/weave)** | ![Stars](https://img.shields.io/github/stars/wandb/weave?style=flat-square) | ![OSS](https://img.shields.io/badge/Apache-green?style=flat-square) | ML experiment tracking + LLM eval |
| **[Helicone](https://github.com/Helicone/helicone)** | ![Stars](https://img.shields.io/github/stars/Helicone/helicone?style=flat-square) | ![OSS](https://img.shields.io/badge/Apache-green?style=flat-square) | Cost tracking, proxy-based |
| **[Phoenix (Arize)](https://github.com/Arize-ai/phoenix)** | ![Stars](https://img.shields.io/github/stars/Arize-ai/phoenix?style=flat-square) | ![OSS](https://img.shields.io/badge/OSS-green?style=flat-square) | Tracing, evals, structured outputs |
| **[Comet ML](https://www.comet.com)** | — | ![Freemium](https://img.shields.io/badge/Freemium-blue?style=flat-square) | ML + LLM lifecycle tracking |
| **[AgentOps](https://github.com/AgentOps-AI/agentops)** | ![Stars](https://img.shields.io/github/stars/AgentOps-AI/agentops?style=flat-square) | ![OSS](https://img.shields.io/badge/MIT-green?style=flat-square) | Agent-specific observability |
| **[OpenTelemetry for LLMs](https://github.com/open-telemetry/opentelemetry-python-contrib)** | — | ![OSS](https://img.shields.io/badge/Apache-green?style=flat-square) | OTEL-based LLM tracing standard |
| **[LangWatch](https://github.com/langwatch/langwatch)** | ![Stars](https://img.shields.io/github/stars/langwatch/langwatch?style=flat-square) | ![OSS](https://img.shields.io/badge/OSS-green?style=flat-square) | Real-time LLM quality monitoring |
| **[BrainTrust](https://www.braintrustdata.com)** | — | ![Proprietary](https://img.shields.io/badge/Proprietary-gray?style=flat-square) | Eval + observability for product teams |

---

## ✍️ Prompt Engineering

### Guides & Resources

| Resource | Description |
|----------|-------------|
| **[Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)** | ![Stars](https://img.shields.io/github/stars/dair-ai/Prompt-Engineering-Guide?style=flat-square) Comprehensive guide by DAIR.AI |
| **[PromptingGuide.ai](https://www.promptingguide.ai)** | Web version with papers, lessons, notebooks |
| **[Anthropic Prompt Library](https://docs.anthropic.com/en/prompt-library)** | Curated prompts from Anthropic |
| **[OpenAI Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering)** | Official OpenAI prompting best practices |
| **[Awesome Prompts](https://github.com/f/awesome-chatgpt-prompts)** | ![Stars](https://img.shields.io/github/stars/f/awesome-chatgpt-prompts?style=flat-square) Community prompts collection |

### Core Techniques

| Technique | Description | Paper |
|-----------|-------------|-------|
| **Zero-Shot** | No examples, direct instruction | — |
| **Few-Shot** | Provide examples in the prompt | [![arXiv](https://img.shields.io/badge/arXiv-2005.14165-B31B1B?style=flat-square)](https://arxiv.org/abs/2005.14165) |
| **Chain-of-Thought (CoT)** | Step-by-step reasoning | [![arXiv](https://img.shields.io/badge/arXiv-2201.11903-B31B1B?style=flat-square)](https://arxiv.org/abs/2201.11903) |
| **Self-Consistency** | Sample multiple reasoning paths | [![arXiv](https://img.shields.io/badge/arXiv-2203.11171-B31B1B?style=flat-square)](https://arxiv.org/abs/2203.11171) |
| **Tree of Thoughts (ToT)** | Tree-based deliberation | [![arXiv](https://img.shields.io/badge/arXiv-2305.10601-B31B1B?style=flat-square)](https://arxiv.org/abs/2305.10601) |
| **ReAct** | Reasoning + Acting interleaved | [![arXiv](https://img.shields.io/badge/arXiv-2210.03629-B31B1B?style=flat-square)](https://arxiv.org/abs/2210.03629) |
| **Reflexion** | Verbal reinforcement learning | [![arXiv](https://img.shields.io/badge/arXiv-2303.11366-B31B1B?style=flat-square)](https://arxiv.org/abs/2303.11366) |
| **Meta-Prompting** | Using LLMs to generate prompts | [![arXiv](https://img.shields.io/badge/arXiv-2401.12954-B31B1B?style=flat-square)](https://arxiv.org/abs/2401.12954) |
| **DSPY** | Automatic prompt optimization | [![arXiv](https://img.shields.io/badge/arXiv-2310.03714-B31B1B?style=flat-square)](https://arxiv.org/abs/2310.03714) |
| **Structured Output** | JSON mode, function calling | — |

---

## 🛡️ Safety & Alignment

### Safety Tools & Frameworks

| Tool | Stars | Description |
|------|-------|-------------|
| **[NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails)** | ![Stars](https://img.shields.io/github/stars/NVIDIA/NeMo-Guardrails?style=flat-square) | NVIDIA's programmable guardrails for LLM apps |
| **[Guardrails AI](https://github.com/guardrails-ai/guardrails)** | ![Stars](https://img.shields.io/github/stars/guardrails-ai/guardrails?style=flat-square) | Validate, structure and correct LLM outputs |
| **[DeepTeam](https://github.com/confident-ai/deepteam)** | ![Stars](https://img.shields.io/github/stars/confident-ai/deepteam?style=flat-square) | Open-source LLM red-teaming framework |
| **[Garak](https://github.com/NVIDIA/garak)** | ![Stars](https://img.shields.io/github/stars/NVIDIA/garak?style=flat-square) | LLM vulnerability scanner |
| **[LLM Guard](https://github.com/protectai/llm-guard)** | ![Stars](https://img.shields.io/github/stars/protectai/llm-guard?style=flat-square) | Security toolkit for LLM interactions |
| **[Rebuff](https://github.com/protectai/rebuff)** | ![Stars](https://img.shields.io/github/stars/protectai/rebuff?style=flat-square) | Prompt injection detector |
| **[Microsoft PyRIT](https://github.com/Azure/PyRIT)** | ![Stars](https://img.shields.io/github/stars/Azure/PyRIT?style=flat-square) | Python Risk Identification Toolkit |
| **[Meta Llama Guard](https://github.com/meta-llama/PurpleLlama)** | ![Stars](https://img.shields.io/github/stars/meta-llama/PurpleLlama?style=flat-square) | Input/output safety classifier |

### Key Safety Standards

| Standard | Organization | Description |
|----------|-------------|-------------|
| **[OWASP Top 10 for LLMs](https://owasp.org/www-project-top-10-for-large-language-model-applications/)** | OWASP | 2025 list: Prompt Injection #1, Sensitive Data Disclosure #2 |
| **[AI Safety Level (ASL)](https://www.anthropic.com/news/anthropics-responsible-scaling-policy)** | Anthropic | Responsible scaling policy framework |
| **[Constitutional AI](https://arxiv.org/abs/2212.08073)** | Anthropic | Harmlessness through AI feedback |
| **[NIST AI RMF](https://www.nist.gov/system/files/documents/2023/01/26/AI%20RMF%201.0.pdf)** | NIST | AI Risk Management Framework |
| **[EU AI Act](https://artificialintelligenceact.eu)** | EU | First binding AI regulation worldwide |

---

## 📦 Datasets

### Pre-training Datasets

| Dataset | Size | License | Description |
|---------|------|---------|-------------|
| **[The Pile](https://pile.eleuther.ai)** | 825GB | Mixed | EleutherAI's diverse text corpus |
| **[RedPajama](https://github.com/togethercomputer/RedPajama-Data)** | 1.2T tokens | Apache 2.0 | Together AI's open pre-training set |
| **[Dolma](https://huggingface.co/datasets/allenai/dolma)** | 3T tokens | ODC-BY | AI2's open language model corpus |
| **[FineWeb](https://huggingface.co/datasets/HuggingFaceFW/fineweb)** | 15T tokens | ODC-BY | HuggingFace's filtered web corpus |
| **[DCLM](https://huggingface.co/datasets/mlfoundations/dclm-baseline-1.0)** | 4T tokens | Apache 2.0 | DataComp for Language Models |
| **[StarCoder Data](https://huggingface.co/datasets/bigcode/starcoderdata)** | 783GB | Apache 2.0 | Code from GitHub (80+ languages) |

### Fine-tuning & Instruction Datasets

| Dataset | Size | Description |
|---------|------|-------------|
| **[OpenHermes 2.5](https://huggingface.co/datasets/teknium/OpenHermes-2.5)** | 1M | High-quality synthetic instruction data |
| **[UltraChat](https://huggingface.co/datasets/HuggingFaceH4/ultrachat_200k)** | 200K | Multi-turn conversational data |
| **[Alpaca](https://github.com/tatsu-lab/stanford_alpaca)** | 52K | Stanford self-instruct GPT-3.5 data |
| **[FLAN Collection](https://github.com/google-research/FLAN)** | 1M+ | Google's instruction-tuning collection |
| **[ShareGPT](https://huggingface.co/datasets/anon8231489123/ShareGPT_Vicuna_unfiltered)** | 90K | Real ChatGPT conversations |
| **[WizardLM Evol-Instruct](https://huggingface.co/datasets/WizardLM/WizardLM_evol_instruct_70k)** | 70K | Evolved complexity instructions |
| **[SlimOrca](https://huggingface.co/datasets/Open-Orca/SlimOrca)** | 518K | GPT-4 augmented reasoning data |
| **[Magpie](https://github.com/magpie-align/magpie)** | 3M | Self-synthesized instruction data |

### RLHF / Preference Datasets

| Dataset | Size | Description |
|---------|------|-------------|
| **[HH-RLHF](https://huggingface.co/datasets/Anthropic/hh-rlhf)** | 169K | Anthropic's Human preference data |
| **[UltraFeedback](https://huggingface.co/datasets/openbmb/UltraFeedback)** | 64K | GPT-4 annotated preference data |
| **[Orca DPO Pairs](https://huggingface.co/datasets/Intel/orca_dpo_pairs)** | 13K | Intel's DPO preference pairs |
| **[OpenHermesPreferences](https://huggingface.co/datasets/argilla/OpenHermesPreferences)** | 1M | Open-source preference data |

---

## 🎓 Courses & Learning

### Free Online Courses

| Course | Provider | Level | Topics |
|--------|----------|-------|--------|
| **[LLM Course](https://github.com/mlabonne/llm-course)** | Maxime Labonne | All | Complete roadmap, Colab notebooks |
| **[Hugging Face LLM Course](https://huggingface.co/learn/llm-course)** | HuggingFace | Beginner-Adv | Transformers, fine-tuning, RAG |
| **[Fast.ai Practical Deep Learning](https://course.fast.ai)** | fast.ai | Intermediate | DL foundations with PyTorch |
| **[DeepLearning.AI Short Courses](https://learn.deeplearning.ai)** | Andrew Ng | Beginner | LangChain, RAG, Agents, Fine-tuning |
| **[Full Stack LLM Bootcamp](https://fullstackdeeplearning.com/llm-bootcamp)** | FSDL | Intermediate | Production LLM apps |
| **[Andrej Karpathy's Neural Networks](https://karpathy.ai/zero-to-hero.html)** | Karpathy | Beginner | Backprop → GPT from scratch |
| **[CS324: Large Language Models](https://stanford-cs324.github.io/winter2022)** | Stanford | Advanced | LLM foundations & research |
| **[Prompt Engineering for Devs](https://learn.deeplearning.ai/courses/chatgpt-prompt-eng)** | DeepLearning.AI | Beginner | Practical prompt engineering |

### Books

| Title | Author | Year | Focus |
|-------|--------|------|-------|
| **Build a Large Language Model (From Scratch)** | Sebastian Raschka | 2024 | Implementation from scratch |
| **Designing LLM Applications** | Valliappa Lakshmanan | 2024 | Production architecture |
| **Natural Language Processing with Transformers** | Lewis Tunstall et al. | 2022 | HuggingFace ecosystem |
| **The Art of Prompt Engineering** | Nathan Hunter | 2024 | Practical prompting |

### YouTube Channels

| Channel | Focus |
|---------|-------|
| **[Andrej Karpathy](https://www.youtube.com/@AndrejKarpathy)** | LLM internals, from-scratch builds |
| **[Yannic Kilcher](https://www.youtube.com/@YannicKilcher)** | Paper explanations |
| **[Two Minute Papers](https://www.youtube.com/@TwoMinutePapers)** | Latest AI research summaries |
| **[AI Explained](https://www.youtube.com/@aiexplained-official)** | LLM news and analysis |
| **[Sentdex](https://www.youtube.com/@sentdex)** | Python + AI tutorials |

---

## 📄 Foundational Papers

### Must-Read Architecture Papers

| Paper | Year | Authors | Impact |
|-------|------|---------|--------|
| **[Attention Is All You Need](https://arxiv.org/abs/1706.03762)** | 2017 | Vaswani et al. | ![Foundation](https://img.shields.io/badge/Foundation-gold?style=flat-square) Original Transformer |
| **[BERT](https://arxiv.org/abs/1810.04805)** | 2018 | Devlin et al. | ![Milestone](https://img.shields.io/badge/Milestone-blue?style=flat-square) Bidirectional pre-training |
| **[GPT-3](https://arxiv.org/abs/2005.14165)** | 2020 | Brown et al. | ![Milestone](https://img.shields.io/badge/Milestone-blue?style=flat-square) Few-shot learning at scale |
| **[Scaling Laws](https://arxiv.org/abs/2001.08361)** | 2020 | Kaplan et al. | ![Foundation](https://img.shields.io/badge/Foundation-gold?style=flat-square) Neural scaling laws |
| **[Chinchilla](https://arxiv.org/abs/2203.15556)** | 2022 | Hoffmann et al. | ![Milestone](https://img.shields.io/badge/Milestone-blue?style=flat-square) Optimal compute-data tradeoff |
| **[LLaMA](https://arxiv.org/abs/2302.13971)** | 2023 | Touvron et al. | ![Milestone](https://img.shields.io/badge/Milestone-blue?style=flat-square) Open-weights scaling |
| **[Mistral 7B](https://arxiv.org/abs/2310.06825)** | 2023 | Jiang et al. | ![Milestone](https://img.shields.io/badge/Milestone-blue?style=flat-square) Efficient 7B architecture |
| **[Mixture of Experts](https://arxiv.org/abs/2101.03961)** | 2021 | Fedus et al. | ![Foundation](https://img.shields.io/badge/Foundation-gold?style=flat-square) Switch Transformer / MoE |
| **[Flash Attention](https://arxiv.org/abs/2205.14135)** | 2022 | Dao et al. | ![Foundation](https://img.shields.io/badge/Foundation-gold?style=flat-square) IO-aware attention algorithm |
| **[RoPE](https://arxiv.org/abs/2104.09864)** | 2021 | Su et al. | ![Foundation](https://img.shields.io/badge/Foundation-gold?style=flat-square) Rotary Position Embeddings |
| **[GQA](https://arxiv.org/abs/2305.13245)** | 2023 | Ainslie et al. | ![Foundation](https://img.shields.io/badge/Foundation-gold?style=flat-square) Grouped-Query Attention |

### Training & Alignment Papers

| Paper | Year | Key Contribution |
|-------|------|-----------------|
| **[InstructGPT / RLHF](https://arxiv.org/abs/2203.02155)** | 2022 | Alignment via human feedback |
| **[Constitutional AI](https://arxiv.org/abs/2212.08073)** | 2022 | Anthropic's AI safety approach |
| **[Direct Preference Optimization](https://arxiv.org/abs/2305.18290)** | 2023 | Simpler RLHF alternative |
| **[LoRA](https://arxiv.org/abs/2106.09685)** | 2021 | Low-rank fine-tuning |
| **[QLoRA](https://arxiv.org/abs/2305.14314)** | 2023 | Quantized LoRA |
| **[LIMA](https://arxiv.org/abs/2305.11206)** | 2023 | Less Is More for Alignment (1000 examples) |
| **[Phi-1](https://arxiv.org/abs/2306.11644)** | 2023 | Textbooks-quality data beats size |
| **[Toolformer](https://arxiv.org/abs/2302.04761)** | 2023 | LLMs that use external tools |
| **[Chain-of-Thought](https://arxiv.org/abs/2201.11903)** | 2022 | Reasoning via step-by-step |
| **[ReAct](https://arxiv.org/abs/2210.03629)** | 2022 | Reasoning + acting in agents |

### 2024–2025 Breakthrough Papers

| Paper | Year | Key Contribution |
|-------|------|-----------------|
| **[DeepSeek-R1](https://arxiv.org/abs/2501.12948)** | 2025 | RL-based reasoning without SFT |
| **[Llama 4](https://arxiv.org/abs/2504.07458)** | 2025 | Mixture-of-experts at Meta scale |
| **[Flash Attention 3](https://arxiv.org/abs/2407.08608)** | 2024 | H100-optimized attention |
| **[Mamba 2](https://arxiv.org/abs/2405.21060)** | 2024 | State-space model alternative to transformers |
| **[GRPO](https://arxiv.org/abs/2402.03300)** | 2024 | Group Relative Policy Optimization |
| **[KV Cache Compression](https://arxiv.org/abs/2406.07056)** | 2024 | Efficient long-context inference |

---

## 🌐 APIs & Providers

### Cloud API Providers

| Provider | Models | API | Free Tier |
|----------|--------|-----|----------|
| **[Anthropic](https://www.anthropic.com/api)** | Claude 4.6 family | REST + SDK | ![Yes](https://img.shields.io/badge/Limited-yellow?style=flat-square) |
| **[OpenAI](https://platform.openai.com)** | GPT-5, o3, o4 | REST + SDK | ![Yes](https://img.shields.io/badge/Limited-yellow?style=flat-square) |
| **[Google AI Studio](https://aistudio.google.com)** | Gemini family | REST + SDK | ![Yes](https://img.shields.io/badge/Yes-green?style=flat-square) |
| **[Mistral AI](https://console.mistral.ai)** | Mistral family | REST + SDK | ![Yes](https://img.shields.io/badge/Limited-yellow?style=flat-square) |
| **[Groq](https://console.groq.com)** | Llama, Gemma, Mistral | REST | ![Yes](https://img.shields.io/badge/Yes-green?style=flat-square) |
| **[Together AI](https://api.together.xyz)** | 100+ open models | REST | ![Yes](https://img.shields.io/badge/Limited-yellow?style=flat-square) |
| **[Fireworks AI](https://fireworks.ai)** | Open models | REST | ![Yes](https://img.shields.io/badge/Limited-yellow?style=flat-square) |
| **[Cohere](https://dashboard.cohere.com)** | Command R+ | REST + SDK | ![Yes](https://img.shields.io/badge/Limited-yellow?style=flat-square) |
| **[Perplexity AI](https://www.perplexity.ai/api)** | Sonar (online LLM) | REST | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| **[Replicate](https://replicate.com)** | 1000+ models | REST | ![Pay-as-go](https://img.shields.io/badge/Pay--as--go-blue?style=flat-square) |
| **[AWS Bedrock](https://aws.amazon.com/bedrock)** | Multi-provider | SDK | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| **[Azure OpenAI](https://azure.microsoft.com/en-us/products/ai-services/openai-service)** | OpenAI + Phi | SDK | ![No](https://img.shields.io/badge/No-red?style=flat-square) |
| **[Google Vertex AI](https://cloud.google.com/vertex-ai)** | Gemini + 3rd party | SDK | ![Limited](https://img.shields.io/badge/Limited-yellow?style=flat-square) |

### API Aggregators & Gateways

| Tool | Stars | Description |
|------|-------|-------------|
| **[LiteLLM](https://github.com/BerriAI/litellm)** | ![Stars](https://img.shields.io/github/stars/BerriAI/litellm?style=flat-square) | Single interface for 100+ LLM providers |
| **[PortKey](https://portkey.ai)** | — | AI gateway with fallbacks, caching, load balancing |
| **[OpenRouter](https://openrouter.ai)** | — | Unified API for 200+ models with routing |
| **[Martian](https://withmartian.com)** | — | Intelligent LLM routing by task |

---

## 🧰 Tools & Utilities

### Development Tools

| Tool | Stars | Description |
|------|-------|-------------|
| **[Hugging Face Hub](https://github.com/huggingface/huggingface_hub)** | ![Stars](https://img.shields.io/github/stars/huggingface/huggingface_hub?style=flat-square) | Model & dataset sharing platform |
| **[Weights & Biases](https://github.com/wandb/wandb)** | ![Stars](https://img.shields.io/github/stars/wandb/wandb?style=flat-square) | Experiment tracking for ML/LLM |
| **[MLflow](https://github.com/mlflow/mlflow)** | ![Stars](https://img.shields.io/github/stars/mlflow/mlflow?style=flat-square) | Open-source ML lifecycle platform |
| **[Tokenizers](https://github.com/huggingface/tokenizers)** | ![Stars](https://img.shields.io/github/stars/huggingface/tokenizers?style=flat-square) | Fast tokenizers in Rust |
| **[tiktoken](https://github.com/openai/tiktoken)** | ![Stars](https://img.shields.io/github/stars/openai/tiktoken?style=flat-square) | OpenAI's fast BPE tokenizer |
| **[Accelerate](https://github.com/huggingface/accelerate)** | ![Stars](https://img.shields.io/github/stars/huggingface/accelerate?style=flat-square) | Multi-GPU/TPU training made easy |
| **[PEFT](https://github.com/huggingface/peft)** | ![Stars](https://img.shields.io/github/stars/huggingface/peft?style=flat-square) | Parameter-Efficient Fine-Tuning methods |

### Data Processing & Synthesis

| Tool | Stars | Description |
|------|-------|-------------|
| **[Distilabel](https://github.com/argilla-io/distilabel)** | ![Stars](https://img.shields.io/github/stars/argilla-io/distilabel?style=flat-square) | Synthetic data generation for LLMs |
| **[Argilla](https://github.com/argilla-io/argilla)** | ![Stars](https://img.shields.io/github/stars/argilla-io/argilla?style=flat-square) | Data annotation platform for LLMs |
| **[Label Studio](https://github.com/HumanSignal/label-studio)** | ![Stars](https://img.shields.io/github/stars/HumanSignal/label-studio?style=flat-square) | Data labeling platform |
| **[Datasets (HF)](https://github.com/huggingface/datasets)** | ![Stars](https://img.shields.io/github/stars/huggingface/datasets?style=flat-square) | Library for working with ML datasets |
| **[Datatrove](https://github.com/huggingface/datatrove)** | ![Stars](https://img.shields.io/github/stars/huggingface/datatrove?style=flat-square) | Large-scale data preprocessing at scale |

### UI & Interfaces

| Tool | Stars | Description |
|------|-------|-------------|
| **[Open WebUI](https://github.com/open-webui/open-webui)** | ![Stars](https://img.shields.io/github/stars/open-webui/open-webui?style=flat-square) | Self-hosted ChatGPT-like interface |
| **[LobeChat](https://github.com/lobehub/lobe-chat)** | ![Stars](https://img.shields.io/github/stars/lobehub/lobe-chat?style=flat-square) | Modern, extensible LLM chat UI |
| **[Gradio](https://github.com/gradio-app/gradio)** | ![Stars](https://img.shields.io/github/stars/gradio-app/gradio?style=flat-square) | Build ML demos in Python |
| **[Streamlit](https://github.com/streamlit/streamlit)** | ![Stars](https://img.shields.io/github/stars/streamlit/streamlit?style=flat-square) | Build data apps in pure Python |
| **[Chainlit](https://github.com/Chainlit/chainlit)** | ![Stars](https://img.shields.io/github/stars/Chainlit/chainlit?style=flat-square) | Build conversational AI apps |
| **[AnythingLLM](https://github.com/Mintplex-Labs/anything-llm)** | ![Stars](https://img.shields.io/github/stars/Mintplex-Labs/anything-llm?style=flat-square) | All-in-one desktop & docker LLM app |

---

## 🏛️ Communities & Blogs

### Communities

| Community | Platform | Focus |
|-----------|----------|-------|
| **[Hugging Face Forums](https://discuss.huggingface.co)** | Forum | Open-source ML ecosystem |
| **[r/LocalLLaMA](https://reddit.com/r/LocalLLaMA)** | Reddit | Local & open-source LLMs |
| **[r/MachineLearning](https://reddit.com/r/MachineLearning)** | Reddit | General ML research |
| **[EleutherAI Discord](https://discord.gg/zBGx3azzUn)** | Discord | Open-source LLM research |
| **[LangChain Discord](https://discord.gg/langchain)** | Discord | LangChain ecosystem |
| **[Together AI Discord](https://discord.gg/6PEpnmzs8R)** | Discord | Open model inference |
| **[AI Alignment Forum](https://www.alignmentforum.org)** | Forum | AI safety & alignment |
| **[LessWrong](https://www.lesswrong.com)** | Forum | Rationality & AI safety |

### Must-Follow Blogs & Newsletters

| Blog | Author | Topics |
|------|--------|--------|
| **[Sebastian Raschka](https://magazine.sebastianraschka.com)** | Sebastian Raschka | LLM research, papers, tutorials |
| **[Lilian Weng's Blog](https://lilianweng.github.io)** | Lilian Weng (OpenAI) | Agents, RLHF, deep dives |
| **[Simon Willison's Blog](https://simonwillison.net)** | Simon Willison | LLM tools, practical guides |
| **[The Batch (deeplearning.ai)](https://www.deeplearning.ai/the-batch)** | Andrew Ng | Weekly AI news |
| **[Import AI](https://importai.substack.com)** | Jack Clark | AI research newsletter |
| **[Ahead of AI](https://magazine.sebastianraschka.com)** | Sebastian Raschka | In-depth LLM coverage |
| **[Ben's Bites](https://bensbites.com)** | Ben Tossell | Daily AI news digest |
| **[The Gradient](https://thegradient.pub)** | Community | Research-focused AI writing |
| **[spboucher.ai](https://www.spboucher.ai)** | Simon-Pierre Boucher | LLM research, tools & insights |

### Research Labs & Organizations

| Organization | Focus | Notable Models |
|-------------|-------|----------------|
| **[Anthropic](https://www.anthropic.com)** | Safety-first AI | Claude family |
| **[OpenAI](https://openai.com)** | General AI research | GPT, o-series |
| **[Google DeepMind](https://deepmind.google)** | Fundamental AI research | Gemini, Gemma |
| **[Meta AI (FAIR)](https://ai.meta.com)** | Open research | Llama, OPT |
| **[Mistral AI](https://mistral.ai)** | Efficient open models | Mistral, Mixtral |
| **[EleutherAI](https://www.eleuther.ai)** | Open-source research | GPT-NeoX, Pythia |
| **[Hugging Face](https://huggingface.co)** | Open ML platform | BLOOM, SmolLM |
| **[Allen Institute for AI](https://allenai.org)** | Open science | OLMo, Dolma |
| **[Together AI](https://together.ai)** | Open model inference | RedPajama |
| **[DeepSeek](https://deepseek.com)** | Open reasoning models | DeepSeek-R1, V3 |

---

## 🔖 Other Awesome Lists

| List | Stars | Description |
|------|-------|-------------|
| **[Awesome-LLM](https://github.com/Hannibal046/Awesome-LLM)** | ![Stars](https://img.shields.io/github/stars/Hannibal046/Awesome-LLM?style=flat-square) | LLM papers and resources |
| **[Awesome LLM Agents](https://github.com/kaushikb11/awesome-llm-agents)** | ![Stars](https://img.shields.io/github/stars/kaushikb11/awesome-llm-agents?style=flat-square) | Agent frameworks curated list |
| **[Awesome RAG](https://github.com/Danielskry/Awesome-RAG)** | ![Stars](https://img.shields.io/github/stars/Danielskry/Awesome-RAG?style=flat-square) | RAG implementations and papers |
| **[Awesome Prompt Engineering](https://github.com/promptslab/Awesome-Prompt-Engineering)** | ![Stars](https://img.shields.io/github/stars/promptslab/Awesome-Prompt-Engineering?style=flat-square) | Prompt engineering resources |
| **[LLM Course (mlabonne)](https://github.com/mlabonne/llm-course)** | ![Stars](https://img.shields.io/github/stars/mlabonne/llm-course?style=flat-square) | Complete LLM learning roadmap |
| **[Awesome ChatGPT Prompts](https://github.com/f/awesome-chatgpt-prompts)** | ![Stars](https://img.shields.io/github/stars/f/awesome-chatgpt-prompts?style=flat-square) | Prompt collection |
| **[Awesome AI Tools](https://github.com/mahseema/awesome-ai-tools)** | ![Stars](https://img.shields.io/github/stars/mahseema/awesome-ai-tools?style=flat-square) | Curated AI tools directory |
| **[Awesome Deep Learning](https://github.com/ChristosChristofidis/awesome-deep-learning)** | ![Stars](https://img.shields.io/github/stars/ChristosChristofidis/awesome-deep-learning?style=flat-square) | Deep learning resources |

---

<div align="center">

## 🤝 Contributing

Contributions are very welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.

[![Contributors](https://img.shields.io/github/contributors/simonpierreboucher02/awesome-llm?style=flat-square)](https://github.com/simonpierreboucher02/awesome-llm/graphs/contributors)
[![Issues](https://img.shields.io/github/issues/simonpierreboucher02/awesome-llm?style=flat-square)](https://github.com/simonpierreboucher02/awesome-llm/issues)
[![Pull Requests](https://img.shields.io/github/issues-pr/simonpierreboucher02/awesome-llm?style=flat-square)](https://github.com/simonpierreboucher02/awesome-llm/pulls)

---

## 📬 Contact & Author

**Simon-Pierre Boucher**

[![Website](https://img.shields.io/badge/Website-spboucher.ai-blue?style=flat-square&logo=safari)](https://www.spboucher.ai)
[![Email](https://img.shields.io/badge/Email-spbou4@protonmail.com-red?style=flat-square&logo=protonmail)](mailto:spbou4@protonmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-simonpierreboucher02-black?style=flat-square&logo=github)](https://github.com/simonpierreboucher02)

**Curated with AI assistance from Claude Sonnet 4.6 by Anthropic**

[![Anthropic](https://img.shields.io/badge/Powered%20by-Anthropic%20Claude-blueviolet?style=flat-square&logo=anthropic)](https://www.anthropic.com)

---

*If this list helped you, please give it a ⭐ — it motivates continued maintenance!*

[![Star History Chart](https://api.star-history.com/svg?repos=simonpierreboucher02/awesome-llm&type=Date)](https://star-history.com/#simonpierreboucher02/awesome-llm&Date)

</div>

---

> **Disclaimer:** This list is curated for educational purposes. Tool stars and metrics are approximate and change frequently. Last verified: February 2026.
