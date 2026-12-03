### **亚太地区气候政策的 LLM 辅助编码与结构断点分析**
**2025 年 7 月 – 11 月 | 研究项目**

- 构建亚太能源政策数据库的爬虫与元数据流水线，整理**约 4,800 份政策文件（157 个经济体，1900s–2021）**，并映射到**10 大类、101 项指标**的能源政策工具分类体系。
- 开发基于大语言模型的多语言流水线（Ollama 上的 Qwen3、DeepSeek、OpenAI 兼容接口），完成语种识别、语义分块与非英语政策文本的英译。
- 实现零样本/少样本 **SDG 抽取**：依据**联合国 SDG 指标框架（A/RES/71/313）**，将政策语句分类到对应 SDG，输出结构化、多标签 JSON。
- 为**政策效果估计**奠定基础：将编码后的政策工具与排放时间序列的结构性断点关联（双重差分 / R 语言 `getspanel`）——*规划中、进行中*。

*Python · 大语言模型（Qwen3、DeepSeek）· 多语言 NLP · scikit-learn 风格流水线*

---

### **CupVoice**
**2026 年 6 月 | Berkeley AI Hackathon**

- 与 Raelene Chow、Aaron W.、Yiyao L. 在 **24 小时**内从零搭建面向现场体育赛事的 AI 无障碍层，将模拟比赛事件转化为 **AI 音频解说**（Claude API + Deepgram TTS）、字幕、事件卡片及 **Braille 盲文 USB 输出**。
- 设计**可切换的无障碍用户档案**，覆盖盲人/低视力、聋人/听障、盲聋、色盲及感官敏感的观众。
- 开发 **React 网页原型与演示体验**：用户档案选择、运动项目切换、自适应解说卡片，以及端到端演示流程。
- 与队友的 **ESP32 盲文硬件**原型联动；demo 使用**模拟赛事事件**而非真实转播信号。

*React · Node.js/Express · Claude API · Deepgram TTS · Web Serial API*

---

### **GraphCode：图原生架构 IDE**
**2026 年 7 月 – 至今 | 开源贡献者**

- 参与开发本地优先的**图原生 IDE**，将代码仓库映射为源码关联的交互式图谱，使 AI 修改限定在选中节点内、并以可审查的提案形式呈现。
- 构建面向编码智能体的 **unified diff 解析与应用**流程，加入有界重试并加固 **Claude Code CLI** 集成。
- 增加 **DeepSeek** 支持与托管 API 提供商的直接编辑处理，改进**自动布局**与扫描后的图谱刷新，并加固 AI 扫描 JSON 解析。
- 实现 **Deepgram Voice Agent** 全双工语音接口与 **3D 图谱画布**，支持语音驱动的导航与布局命令。

*TypeScript · React Flow · Fastify · SQLite · pnpm monorepo · Claude Code / Codex CLI*
