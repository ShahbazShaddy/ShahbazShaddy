<div align="center">

# Shahbaz Ali

**AI/ML Engineer · LLMs, RAG & Agents · Healthcare AI & Medical Imaging**

Lahore, Pakistan · Open to AI/ML roles, on-site or hybrid in Pakistan and remote anywhere

[![Portfolio](https://img.shields.io/badge/Portfolio-shahbaztech.vercel.app-0A66C2?style=for-the-badge&logo=vercel&logoColor=white)](https://shahbaztech.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-shahbaz--ghafil-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shahbaz-ghafil)
[![Email](https://img.shields.io/badge/Email-shahbazghafil@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shahbazghafil@gmail.com)
[![Book a call](https://img.shields.io/badge/Book_a_call-cal.com-111827?style=for-the-badge&logo=googlecalendar&logoColor=white)](https://cal.com/shahbaz-ghafil)

</div>

---

### About me

I build AI systems that have to be right. Most of my work sits where LLMs, retrieval and medical imaging meet healthcare, and I care about systems that show where their answers come from and decline when the information isn't there.

- Recently a **Mitacs Globalink Research Intern** at Lakehead University in Canada, where I built BREAST, a decision aid for early-stage breast cancer.
- Before that, an **AI/ML Engineer at Algoptiml**, where my enterprise RAG system raised answer accuracy by 28% and cut hallucinations by 45%.
- **BS Computer Science, UET Lahore** (2022 to 2026, CGPA 3.59). My final year project, AiroDx, placed 1st of about 55 projects.
- Outside work I run hackathons and workshops, and every Friday I teach a class of orphan students in Lahore.

---

### Experience

| Role | Where | When |
|---|---|---|
| **Research Intern, Machine Learning** | Lakehead University · Mitacs Globalink · Thunder Bay, Canada | Jul 2026 – Oct 2026 |
| **AI/ML Engineer** | Algoptiml · Lahore | May 2025 – Dec 2025 |
| **Research Assistant** | Artificial Intelligence Laboratory, UET Lahore | Sep 2024 – Mar 2025 |
| **Generative AI Intern** | Xavor Corporation | May 2024 – Sep 2024 |
| **Teaching Assistant** | Department of Computer Science, UET Lahore | Oct 2023 – May 2025 |
| **Student Ambassador & Community Organiser** | Microsoft, Devsinc, Defang, Notion, Cipher Craft | 2023 – 2026 |

<details>
<summary><b>What I did in each role</b></summary>

<br>

**Lakehead University (Mitacs Globalink).** Built BREAST for women in Canada with stage 0, I or IIA breast cancer. Canadian guidance is stored as 104 rules, each carrying the exact quotation it rests on, and evaluated with three-valued logic so a missing answer is never read as "no". The RAG assistant is restricted to the Canadian Cancer Society website and ranked an expected page in its top five for 34 of 37 held-out questions (91.9%), declining all six out-of-scope ones. I also ported PREDICT Breast v3.0 to Python, matched the authors' R implementation on 350 figures, and deployed everything with Docker Compose on Azure.

**Algoptiml.** Built and deployed a RAG system for enterprise knowledge retrieval (+28% answer accuracy, −45% hallucinations). Designed a multi-agent LLM pipeline for data processing and model evaluation that shortened the average project cycle by three weeks. Made inference 22% faster through quantization while keeping 99% of the original accuracy.

**AI Lab, UET Lahore.** Proposed a two-layer ensemble learning framework for early sepsis detection in ICU patients and wrote the manuscript.

**Xavor Corporation.** With my team, built [Automated FRT](https://github.com/ShahbazShaddy/Automated-FRT), which automates the Functional Reach Test for balance and fall risk. It won 1st place among 40+ teams at the Xavor and UET AI Bootcamp. I built the Llama 3 screening chatbot and the MediaPipe and OpenCV pipeline that measures reach in centimetres from a live camera.

**Community.** Microsoft Learn Student Ambassador, Devsinc Campus Ambassador, Defang Campus Advocate and Notion Campus Leader. Co-founded [Cipher Craft](https://www.ciphercraft.club/), a free hackathon for 300+ students.

</details>

---

### Selected projects

| Project | What it does | Stack |
|---|---|---|
| **[BREAST](https://shahbaztech.vercel.app/work/breast-decision-aid)** | Source-traceable decision aid for early-stage breast cancer. Every statement a patient reads traces back to a quotation. | FastAPI, React, RAG, Docker, Azure |
| **[AiroDx](https://shahbaztech.vercel.app/work/AiroDx)** | Multi-view Vision Transformer that reads frontal and lateral chest X-rays together, plus an LLM layer for clinical notes. 1st of ~55 final year projects. | PyTorch, Vision Transformer, Llama, Groq |
| **[Explainable Multimodal AI](https://github.com/ShahbazShaddy/Explainable-Multimodal-AI-for-Breast-Cancer-and-Pneumonia-Prediction)** | Fuses clinical data and chest X-rays for breast cancer and pneumonia prediction, explained with Grad-CAM and an LLM summary. | PyTorch, Grad-CAM, Streamlit |
| **[AI Career Coach](https://github.com/ShahbazShaddy/AI-Career-Coach)** | Reviews a resume against a target job and lets you chat with an LLM coach about the gaps. | React, TypeScript, Groq |
| **[FRT Medical System](https://github.com/ShahbazShaddy/FRT-Medical-System-Zero-Trust-Architecture)** | Functional Reach Test app for fall-risk assessment, built on a zero-trust architecture. | Python, Flask |
| **[Tax Scenario Assistant](https://shahbaztech.vercel.app/work/Tax-Scenario-Assistant-A-Multi-Agent-AI-System)** | Multi-agent system that analyses tax scenarios and suggests strategies. | Python, Streamlit, OpenAI |

More on my [portfolio](https://shahbaztech.vercel.app/work).

---

### Research

- **HAVIT: Attentive Probing of a Frozen Chest X-ray Foundation Model for Multi-View PadChest Classification** (under review). A small per-disease attention head on frozen RAD-DINO reaches 87.31% mean AUC against 81.07% for a frozen REMEDIS baseline (p = 0.025). [Details](https://shahbaztech.vercel.app/publications/havit)
- **A Novel Approach for Early Detection of Sepsis in the ICU Using Ensemble Learning** (manuscript). A two-layer ensemble that reaches an AUROC of 0.8998 on the PhysioNet 2019 Challenge data. [Read the manuscript](https://drive.google.com/file/d/1hPHRzw40APbbsCc9Zm-YP-3viUI3PGLG/view?usp=sharing)

---

### Tech stack

**AI & ML**

[![Tech](https://skillicons.dev/icons?i=py,pytorch,tensorflow,sklearn,opencv&perline=10)](https://skillicons.dev)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Llama](https://img.shields.io/badge/Llama-0467DF?style=flat-square&logo=meta&logoColor=white)
![Groq](https://img.shields.io/badge/Groq_API-F55036?style=flat-square)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=google&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-111F68?style=flat-square)

**Backend, deployment & web**

[![Tech](https://skillicons.dev/icons?i=fastapi,flask,django,docker,azure,linux,react,ts,nextjs,tailwind&perline=10)](https://skillicons.dev)

**Languages, data & tools**

[![Tech](https://skillicons.dev/icons?i=cpp,cs,r,matlab,js,mongodb,sqlite,mysql,git,latex&perline=10)](https://skillicons.dev)

---

### Certifications

[Azure AI Fundamentals (AI-900)](https://learn.microsoft.com/en-us/users/shahbazali-2739/credentials/107d693ec7b90a03) ·
[Oracle OCI Generative AI Professional](https://catalog-education.oracle.com/ords/certview/sharebadge?id=A580DE8DFAA5A6936F3A8BD070B300F3B7B7690124633271416A2D618880ADBF) ·
[AI Agents and Agentic AI, Vanderbilt](https://www.coursera.org/account/accomplishments/verify/UO1TTYR6G3NK) ·
[GitHub Foundations](https://www.credly.com/badges/9388374d-32ea-40f4-a6e7-5c512d71c473/public_url) ·
[Nuts and Bolts of ML, Google](https://www.coursera.org/account/accomplishments/verify/CV7JNOU8B4B2) ·
[SQL (Intermediate), HackerRank](https://www.hackerrank.com/certificates/1adda4f1a1b8)

---

### GitHub

<div align="center">

<img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=ShahbazShaddy&theme=default" alt="GitHub stats" />
<img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=ShahbazShaddy&theme=default" alt="Top languages by commit" />

<img src="https://streak-stats.demolab.com/?user=ShahbazShaddy&hide_border=true" alt="GitHub streak" />

**Hacktoberfest '24 badges**

[![Holopin badges](https://holopin.me/shahbazshaddy)](https://holopin.io/@shahbazshaddy)

</div>
