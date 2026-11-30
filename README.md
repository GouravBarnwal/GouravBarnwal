<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=220&section=header&text=Gourav%20Barnwal&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=AI%20Engineer%20%7C%20LLM%20Apps%2C%20RAG%20%26%20Agents&descAlignY=58&descSize=18" alt="header" />
</p>

<p align="center">
  <a href="https://readme-typing-svg.demolab.com">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=36BCF7&center=true&vCenter=true&width=650&lines=AI+Engineer;LLM+Apps+%26+RAG;LangGraph+Agents+that+verify+their+work;Open+to+AI+Engineer+roles" alt="typing" />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/grv1404"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://gouravs-portfolio.vercel.app"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" /></a>
  <a href="mailto:barnwalgourav547@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://drive.google.com/file/d/1JJHWuWTgBjOE43BXYYB0Sg9OeC9vZvEY/view"><img src="https://img.shields.io/badge/Resume-Download-blue?style=for-the-badge" /></a>
  <img src="https://img.shields.io/badge/Open%20to%20Work-AI%20Engineer-brightgreen?style=for-the-badge" />
</p>

---

## 👋 About Me

I'm an AI engineer who likes building things that actually run. I work on LLM applications, retrieval and agents, and I take them all the way from the model to the backend to deployment. 📍 Bengaluru

## 🔭 What I'm Working On

- **DevLens**: an AI debugging assistant that reads an error from a screenshot, generates a fix and tests with an LLM, and verifies the fix in an isolated sandbox
- **VISYN**: an anomaly detection service deployed with FastAPI and Docker (0.9511 macro AUROC)
- **Discord RAG chatbot**: a retrieval-augmented chatbot that answers questions grounded in retrieved context
- Getting stronger at DSA, ML system design and production LLM deployment

---

## 🛠️ Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,pytorch,tensorflow,sklearn,fastapi,flask,django,nodejs,express,react,nextjs,ts,js,postgres,mysql,mongodb,firebase,docker,git,github,vercel,linux&perline=11" alt="skills" />
</p>

**LLMs & GenAI:** `LangChain` `LangGraph` `RAG` `FAISS` `Sentence Transformers` `LoRA` `Hugging Face` `Prompt Engineering` `Embeddings` `LLM Evaluation` `Gemini API` `Ollama`
**Also:** `DistilBERT` `FinBERT` `pytest` `E2B` `GitHub Actions` `Render`

---

## 🚀 Featured Projects

### 🔎 DevLens: AI Debugging Assistant

**Tech:** Python, LangChain, LangGraph, FastAPI, Next.js, Gemini API, DistilBERT, Sentence Transformers, FAISS, LoRA, Tesseract OCR, Docker, E2B, pytest

- Agentic pipeline built with LangChain and LangGraph: reads an error from a screenshot or pasted text, diagnoses it with an LLM, searches the codebase, and generates a fix plus regression tests
- **Runs the generated tests in an isolated E2B sandbox** with pytest instead of trusting the LLM output
- Code search with exact filename matching, fuzzy matching and semantic search (code chunks embedded with Sentence Transformers, indexed in FAISS)
- Fine-tuned DistilBERT on 2,069 examples across 22 error types (**82% held-out accuracy**); applied LoRA to an open-weight LLM and compared it with the baseline on F1, output-format validity and sandbox verification
- Maintains a full version and a lightweight version, so the live demo works within free-tier memory limits

[GitHub](https://github.com/GouravBarnwal/DevLens) · [Lite version](https://github.com/GouravBarnwal/DevLens-Lite) · [Live demo](https://dev-lens-lite.vercel.app/)

---

### 🏭 VISYN: Industrial Anomaly Detection Service

**Tech:** Python, PyTorch, FastAPI, React, TypeScript, Docker, MobileNetV3-Small

- Inspection system that flags defective products across six industrial categories, reaching **0.9511 macro AUROC** and **0.9525 macro AP**
- Compares new images against category-specific reference banks, using MobileNetV3-Small features from L4 and L8 and P99 thresholds to return PASS, REVIEW or FAIL
- Defect localization using feature-level anomaly maps
- FastAPI inspection API with health checks, upload validation, error handling and image-size protection
- Containerized with Docker; backend on Render, React/TypeScript frontend on Vercel
- Lazy loading of reference banks to cut cloud memory usage

[GitHub](https://github.com/GouravBarnwal/VISYN) · [API](https://visyn.onrender.com) · [Frontend](https://visyn-chi.vercel.app)

---

### 🎓 Student Management & Attendance Alert System

**Tech:** React, Flask, Firebase, ReportLab, RAG/LLM

- Student management platform for NIAMT with role-based dashboards for attendance, course administration and summaries
- Automatic email alerts when attendance falls below the threshold, OTP-based password recovery, PDF reports and admit cards with ReportLab
- Source-grounded policy assistant (RAG) that answers student questions from the attendance policy
- Integrated SBI Collect payment workflows

[GitHub](https://github.com/GouravBarnwal/Students-Attendance-Monitoring-and-Alert-Generation-System)

---

### 📈 TickerPulse: Stock Trend & Sentiment Tracker

**Tech:** React, FastAPI, PostgreSQL, FinBERT

- Built with a 7-member international team at PM Accelerator
- Sentiment analysis (FinBERT) on stock mentions across news and financial content, with AI-generated alerts for sudden changes in market interest
- Backend data flow around external financial APIs and PostgreSQL

[GitHub](https://github.com/viswans435/tickerpulse/tree/main/src)

---

### 🔥 Deforestation Fire Classification (MODIS Satellite Data)

**Tech:** Python, scikit-learn, Streamlit, Pandas, NumPy

- Classified fire types using MODIS satellite data from 2021–2023, with exploratory analysis of class imbalance and interactive maps
- Deployed as a Streamlit app

[GitHub](https://github.com/GouravBarnwal/Deforestation_Detection_Fire) · [Live app](https://deforestation-fire-detection-grv.streamlit.app/)

---

## 💼 Experience

**AI Research Intern** · DRDO Young Scientist Laboratory (DYSL-AI), Bengaluru · *Mar 2026 – Oct 2026*
- Evaluated generative and multimodal models on spatial, temporal, causal, numerical and negation prompts, and extended the tests to audio-video reasoning with Whisper transcripts
- Wrote a research paper on multimodal LLM evaluation, now under DRDO peer review
- Built a reproducible benchmark of 9 deep-learning and classical models; LoFTR reached a 71.1% average inlier ratio at about half of RoMa's runtime

**AI Engineer Intern** · PM Accelerator (Remote, Boston, USA) · *Sep 2025 – Dec 2025*
- Built FinBERT sentiment analysis and AI-generated alerts for TickerPulse in a 7-member international team
- Wrote FastAPI REST APIs and PostgreSQL integrations for authentication, watchlists, news and alerts

**Software Development Intern & Project Lead** · NIAMT, Ranchi · *May 2025 – Jul 2025*
- Led a 3-member team and was the main developer of the student management and attendance platform above

**AI/ML Intern** · AICTE × Edunet × Shell
- Applied machine learning to practical datasets and ML workflows

---

## 🎓 Education

**B.Tech, Computer Science & Engineering** · Government Engineering College, Ramgarh · Dec 2022 – Jun 2026

---

## 📊 GitHub Stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=GouravBarnwal&show_icons=true&theme=tokyonight&hide_border=true" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=GouravBarnwal&layout=compact&theme=tokyonight&hide_border=true" />
</p>

## 🧊 3D Contribution Graph

<p align="center">
  <img src="./profile-3d-contrib/profile-night-rainbow.svg" alt="3D contribution graph" width="100%" />
</p>

---

## 📚 Currently Improving

- Data Structures & Algorithms
- RAG evaluation and agent design
- ML system design
- Production LLM deployment

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" alt="footer" />
</p>
