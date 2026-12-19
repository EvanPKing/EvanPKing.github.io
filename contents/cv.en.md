<div class="cv-actions">
  <a class="cv-btn" href="static/assets/cv/cv-zh.pdf" target="_blank" rel="noopener"><i class="bi bi-file-earmark-pdf"></i> Download CV (PDF, Chinese)</a>
  <span class="cv-hint">One page · matches the content below</span>
</div>

**Shenghao Wang (王晟皓)** &nbsp;|&nbsp; The Hong Kong University of Science and Technology · Data Science and Technology  
Research interests: Machine Learning · Large Language Models · AI Agents · Trustworthy AI

#### Education

### **The Hong Kong University of Science and Technology**
**Sep 2025 – Jun 2029 (expected)**

BSc in Data Science and Technology · CGA: 3.91 / 4.3

- HKUST Full Tuition Admission Scholarship (2025–2029)
- Dean's List, School of Science (Fall 2025, Spring 2026)

#### Publications

### **Conference Paper (co-author): Multimodal Behaviour Modeling for LLM-based Virtual Standardized Patients**
**ICLR 2027 (under review) | [OpenReview](https://openreview.net/forum?id=nZSmwi6BZe)**

Lefang Fan, Yuxiang Nie, Qibo Yuan, **Shenghao Wang**, Hao Chen.

#### Research & Internship Experience

### **HKUST — Undergraduate Researcher, LLM for Healthcare**
**May 2026 – Present · Hybrid | Healthcare LLM Group**

- **Virtual Standardized Patients (VSP):** Using an LLM to play an interactive "patient" for reproducible, gradable consultation training; contributed to multimodal behaviour modeling and co-authored a submission to ICLR 2027 (see Publications).
- **Cross-site certification of a detection decision layer (study design stage):** Studies the decision of whether to report a detected box at a new hospital with no training data — how many target-site annotations are needed to re-certify it. Core hypothesis: a zero-shot decision interface (JEV) that does not rely on source-fitted parameters drifts less across sites than a source-site linear probe and therefore needs fewer re-certification labels.
- Main experiment: JEV zero-shot vs. source-site probe transfer; controls are raw detector scores + temperature scaling and a target-site trained probe; annotation budget swept over 20–500 images with 200 resamples per budget and Wilson confidence bands.
- Unified evaluation protocol (same category, IoU ≥ 0.5, maximum-cardinality one-to-one matching); source/target sites planned with VinDr-CXR and RSNA.

### **HKUST — Undergraduate Teaching Assistant**
**Sep 2026 – Present · Part-time | Python Programming · Quantitative Social Analysis students**

- Tutorials, office hours, and feedback on coursework.

#### Projects

### **LLM-Assisted Coding and Structural-Break Analysis of Climate Policy in Asia-Pacific**
**Jul 2025 – Nov 2025 | Research Project**

- Built a crawler and metadata pipeline, assembling about 4,800 policy documents (157 economies, 1900s–2021) and mapping them onto a 10-category, 101-indicator energy-policy taxonomy.
- Developed an LLM-based multilingual pipeline (Qwen3, DeepSeek, OpenAI-compatible APIs) for language detection, semantic chunking, and translation, plus zero-/few-shot SDG extraction under the UN SDG framework.
- Linked coded policy instruments to structural breaks in emissions time series (difference-in-differences) as groundwork for policy-effect estimation (in progress).

*Python · Qwen3 / DeepSeek · Multilingual NLP*

---

### **CupVoice** &nbsp;[GitHub](https://github.com/Abulala1/cupvoice)
**Jun 2026 | Berkeley AI Hackathon**

- Built an AI accessibility layer for live sports in 24 hours: AI audio commentary, captions, event cards, and Braille output.
- Designed selectable accessibility profiles and developed a React prototype and end-to-end demo, integrated with a teammate's ESP32 Braille hardware.

*React · Node.js · Claude API · Deepgram TTS*

---

### **GraphCode: Graph-Native Architecture IDE** &nbsp;[GitHub](https://github.com/EvanPKing/graph-code)
**Jul 2026 – Present | Open Source**

- Co-developed a local-first graph-native IDE that maps repositories into source-linked interactive graphs, keeping AI edits scoped to selected nodes and reviewable as proposals.
- Built unified-diff parsing and application for coding agents, adding a bounded retry and hardening Claude Code CLI integration.
- Added DeepSeek support and direct-edit handling for hosted APIs, implemented a 3D graph canvas with voice-driven navigation commands.

*TypeScript · React Flow · Fastify · SQLite*

#### Skills & Competitions

- **Programming:** Python, TypeScript / JavaScript, LaTeX
- **LLM / NLP:** LLM application development, local deployment (Ollama: Qwen3, DeepSeek), multilingual NLP
- **Research methods:** model calibration, conformal risk control, object detection evaluation, cross-domain generalization, statistical testing (Wilson intervals)
- **Frameworks & tools:** React, Node.js / Express, Fastify, SQLite, Git, Linux
- **Competitions:** HiMCM — Finalist, 2023
- **Languages:** English (proficient; fluent speaking and listening)
