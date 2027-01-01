# Hi, I'm Yuvraj Gosain 👋

**AI/ML Systems Engineer — LLM Post-Training (RLVR/GRPO), 3D/Multimodal Computer Vision, Voice Agents & MLOps.**

I build end-to-end AI systems from first principles—focused on real-world latency, safety, and constrained-hardware engineering (from Intel i3 laptops to single T4/A100 GPUs).

[![Portfolio](https://img.shields.io/badge/Portfolio-Live-0ea5e9?style=for-the-badge&logo=vercel&logoColor=white)](https://yuviiitm26.github.io/portfolio/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yuvraj-gosain-65708b2aa)
[![Kaggle](https://img.shields.io/badge/Kaggle-Profile-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/yuvrajgosainiitm)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:yuvraj.gosain2003@gmail.com)

---

### 👨‍💻 About Me
* 🎓 Pursuing a **BS in Data Science and Applications** at **IIT Madras** (Class of 2026).
* ⚙️ **Core Thesis:** Pair foundation models with deterministic systems engineering—OS accessibility trees, isolated Linux sandboxes, strict VRAM orchestration, and zero-abstraction ML fundamentals.
* 🏆 **Highlights:** Top 250 in the **Microsoft Unlock AI Hackathon** · Top 2% leaderboard in ML malware telemetry forecasting · Multiple deployed AI & 3D web demos.

---

### 🚀 Flagship Systems

#### 1. [LayerCraft 3D](https://github.com/yuviiitm26/LayerCraft-3D) — Zero-Shot 3D Layered Image Decomposition Studio
> **[Live Three.js 3D Viewer](https://yuviiitm26.github.io/LayerCraft-3D/)** · **[E-Commerce Demo](https://yuviiitm26.github.io/LayerCraft-3D/product.html)** · **[Real Android Photo Demo](https://yuviiitm26.github.io/LayerCraft-3D/campus.html)**
* Decomposes any single flat 2D RGB image into metric-depth-sorted RGBA layers, native-resolution LDI inpainted backgrounds, and physics-based intrinsic maps (Albedo, Diffuse Shading, Specular Residual).
* Chains **Florence-2 Large → Grounding DINO → SAM 2.1 Large → Apple Depth Pro → Big-LaMa / SDXL / FLUX.1-Fill → Marigold IID**, auto-scaling across **T4 (~9 MB residual VRAM), L4, and A100** GPUs.
* Exports editable **`.psd` / `.ora`**, Blender/Unity **`.glb`** 3D scenes, After Effects **`.jsx`**, 6-DOF 3D camera renders (Orbit, Hitchcock Dolly Zoom, Rack Focus), **ComfyUI custom nodes**, and a **headless MCP server** for AI agents. *(Evolved from [`DLP_CV_project`](https://github.com/yuviiitm26/DLP_CV_project))*

#### 2. [Skydive (`av-voice-pipeline`)](https://github.com/yuviiitm26/av-voice-pipeline) — Low-Cost 4-Tier Voice Desktop Automation Engine
* Noise-immune, real-time Windows voice agent engineered to run even on an **Intel i3 / 8 GB RAM** laptop with zero continuous video streaming and zero heavy local GPU.
* Combines a **5-layer `<2 ms` local audio noise gate** (`120–3400 Hz` bandpass, adaptive noise floor, pure-NumPy FFT speech-band ratio, ASR hallucination filter, Wake-Word guard) with a **4-tier cascade**: local `$0` fast-path → OS-native **Windows UIA** text-only planning (`0` image tokens) → targeted `960px` Set-of-Mark Vision fallback → **pytest-verified deterministic safety policy**.

#### 3. [RLVR (`rlvr-project`)](https://github.com/yuviiitm26/rlvr-project) — Reinforcement Learning with Verifiable Rewards
> **[Kaggle Training Run](https://www.kaggle.com/code/yuvrajgosainiitm/rlvr-project-phase-5)**
* End-to-end post-training framework fine-tuning **`Qwen2.5-1.5B-Instruct`** to write code and self-correct from compiler tracebacks using custom **GRPO + PPO clipping + KL penalty + DAPO advantage filtering** (Unsloth 4-bit LoRA on a single Kaggle T4).
* Replaces Docker overhead with an isolated Linux (`unshare` + `setrlimit`) Python compiler sandbox serving as a verifiable, zero-human-in-the-loop reward function in a Multi-Turn MDP.

#### 4. [MigratAI](https://github.com/yuviiitm26/MigratAI) — Autonomous Self-Healing Cloud DevSecOps Pipeline
* Cognitive multi-agent system built with **Microsoft AutoGen** (**Architect**, **Checkov Risk Analyst**, **DevSecOps Sentry**, and **Human-in-the-Loop Governance Officer**) that generates Dockerfiles & Azure IaC, runs shift-left security/cost audits, and automatically self-heals failed Azure Container Instances deployments.

---

### 🧪 Research, Agents & Applied AI Projects

| Project | Domain | Summary |
| :--- | :--- | :--- |
| **[Applied Research Lab](https://github.com/yuviiitm26/Applied-Research-Lab)** | Deep Learning Fundamentals | Zero-abstraction implementations from scratch: custom **autograd engine**, **GPT tokenizer**, and **GPT from scratch**. |
| **[FastContext AI Subagent](https://github.com/yuviiitm26/microsoft-fastContext-paper-demo)** | Coding Agents | Multi-turn local codebase explorer using native Linux tools (`glob`, `grep`, `sed`) with schema-hallucination recovery and XML citations. |
| **[Syngenta Co-Pilot](https://github.com/yuviiitm26/Syngenta_IITM_Hackathon_2026)** | Full-Stack Applied AI | Enterprise predictive sales dashboard fusing 7-day weather fungal disease forecasting (Scikit-learn) with GenAI B2B/B2C pitching — FastAPI + React ([Live Demo](https://syngenta-iitm-hackathon-2026.vercel.app)). |
| **[Hybrid SQL + RAG Agent](https://github.com/yuviiitm26/Syngenta_AI_agent_hackathon)** | Agentic RAG | Claude 3.5 Sonnet CoT query router combining **PostgreSQL Text-to-SQL** (with automatic error retry) and **FAISS** policy RAG + Streamlit cost/latency telemetry. |
| **[DDColor Failure Analysis](https://github.com/yuviiitm26/DLCV_PROJECT_2)** | Computer Vision Eval | Empirical failure taxonomy of DDColor (ICCV '23) across specular lighting, fine textures, semantic boundaries, and OOD distribution shifts. |
| **[System Threat Forecaster](https://github.com/yuviiitm26/ML_project_System-Threat-Forecaster)** | Tabular ML / Security | Top 2% leaderboard **XGBoost** malware infection probability pipeline on high-dimensional antivirus telemetry. |
| **[Autolysis](https://github.com/yuviiitm26/TDS_project_2_IITM_BS)** | Automated Analytics | Python CLI for automated EDA, statistical visualization, and LLM-generated analytical narratives. |
| **[MLOps Production Pipelines](https://github.com/yuviiitm26/22F3001690_IITMBS_MLOPS_OPPE2)** | MLOps & Infra | End-to-end training, serving, and drift detection with **Docker, Kubernetes, MLflow, Feast, DVC, GCP Vertex AI**, and GitHub Actions ([OPPE1](https://github.com/yuviiitm26/22F3001690_IITMBS_MLOPS_OPPE1) · [OPPE2](https://github.com/yuviiitm26/22F3001690_IITMBS_MLOPS_OPPE2)). |

---

### 🛠️ Technical Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white) ![Azure](https://img.shields.io/badge/Azure-0089D6?style=for-the-badge&logo=microsoft-azure&logoColor=white) ![GCP](https://img.shields.io/badge/GCP-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white)

* **Post-Training & Agents:** PyTorch, Unsloth, GRPO / DAPO / LoRA, Microsoft AutoGen, LangGraph, MCP, RAG, Claude / OpenAI / HuggingFace
* **Vision & Audio AI:** Florence-2, Grounding DINO, SAM 2.1, Apple Depth Pro, Depth Anything V2, Big-LaMa, SDXL / FLUX.1-Fill, Marigold IID, Whisper / Silero VAD, Three.js
* **MLOps, Backend & Cloud:** FastAPI, Flask, React, Gradio, Streamlit, PostgreSQL, Redis, FAISS, MLflow, Feast, DVC, Docker, Kubernetes, Checkov, Azure, GCP Vertex AI, AWS

---

### 📊 GitHub Stats
[![Yuvraj's GitHub Stats](https://github-readme-stats.vercel.app/api?username=yuviiitm26&show_icons=true&theme=radical&hide_rank=true&hide=stars,issues)](https://github.com/yuviiitm26)
[![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=yuviiitm26&layout=compact&theme=radical)](https://github.com/yuviiitm26)
