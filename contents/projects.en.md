### **LLM-Assisted Coding and Structural-Break Analysis of Climate Policy in Asia-Pacific**
**Jul 2025 – Nov 2025 | Research Project**

- Built a crawler and metadata pipeline for the Asia-Pacific Energy Policy Database, assembling **~4,800 policy documents from 157 economies (1900s–2021)** and mapping them onto a **10-category, 101-indicator** energy-policy taxonomy.
- Developed an LLM-based multilingual pipeline (Qwen3 via Ollama, DeepSeek, OpenAI-compatible APIs) for language detection, semantic chunking, and translation of non-English policy text.
- Implemented zero-/few-shot **SDG extraction**, classifying policy passages against the **UN SDG indicator framework (A/RES/71/313)** with structured, multi-label JSON output.
- Laid the groundwork for **policy-effect estimation**: linking coded policy instruments to structural breaks in emissions time series (difference-in-differences / `getspanel` in R) — *planned, in progress*.

*Python · LLMs (Qwen3, DeepSeek) · multilingual NLP · scikit-learn-style pipelines*

---

### **CupVoice**
**Jun 2026 | Berkeley AI Hackathon**

- Built an AI-powered accessibility layer for live sports in **24 hours** with Raelene Chow, Aaron W., and Yiyao L., translating simulated match events into **AI audio commentary** (Claude API + Deepgram TTS), captions, event cards, and **Braille-ready USB output**.
- Designed **selectable accessibility profiles** for blind, low-vision, deaf, hard-of-hearing, deafblind, and sensory-sensitive fans.
- Developed the **React web prototype and demo experience**: profile selection, sport switching, adaptive commentary cards, and the end-to-end demo flow.
- Integrated with a teammate's **ESP32 Braille hardware** prototype; the demo used **simulated events** rather than a real broadcast feed.

*React · Node.js/Express · Claude API · Deepgram TTS · Web Serial API*
