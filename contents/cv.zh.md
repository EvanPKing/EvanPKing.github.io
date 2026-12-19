<div class="cv-actions">
  <a class="cv-btn" href="static/assets/cv/cv-zh.pdf" target="_blank" rel="noopener"><i class="bi bi-file-earmark-pdf"></i> 下载 PDF 简历</a>
  <span class="cv-hint">一页版 · 与下方内容一致</span>
</div>

**王晟皓（Shenghao Wang）** &nbsp;|&nbsp; 香港科技大学 · 数据科学与技术  
研究兴趣：机器学习 · 大语言模型 · AI 智能体 · 可信人工智能

#### 教育背景

### **香港科技大学**
**2025.09 – 2029.06（预计）**

数据科学与技术 本科（BSc in Data Science and Technology） · CGA: 3.91 / 4.3

- 香港科技大学全额学费入学奖学金（2025–2029）
- 理学院院长嘉许名单（2025 年秋季、2026 年春季）

#### 论文发表

### **会议论文（共同作者）：Multimodal Behaviour Modeling for LLM-based Virtual Standardized Patients**
**ICLR 2027（审稿中） | [OpenReview](https://openreview.net/forum?id=nZSmwi6BZe)**

*虚拟标准化病人多模态行为建模*

Lefang Fan, Yuxiang Nie, Qibo Yuan, **Shenghao Wang**, Hao Chen.

#### 科研与实习经历

### **香港科技大学　医疗健康大模型方向本科生研究员**
**2026.05 – 至今 · 混合办公 | 医疗健康大模型课题组**

- **虚拟标准化病人：** 以大语言模型扮演可交互的“病人”，为医学生提供可重复、可评分的问诊训练；参与多模态行为建模，作为共同作者投稿 ICLR 2027（见「论文发表」）。
- **医学影像检测判定层的跨站认证（研究设计阶段）：** 研究检测器出框后“报不报”的判定，在没有训练数据的新医院需要多少目标站标注才能被重新认证；核心假设是零样本判定接口（JEV）不依赖源站拟合参数，跨站漂移小于源站线性探针，所需重新认证标注更少。
- 设计主实验：JEV 零样本与源站探针迁移为主比较，检测器原始分数 + 温度缩放、目标站训练探针为对照；标注预算扫 20–500 张，每档重复抽样 200 次并给出 Wilson 置信带。
- 定义统一评测接口（同类别、IoU ≥ 0.5、最大基数一对一匹配），拟以 VinDr-CXR 与 RSNA 构建源站/目标站设定。

### **香港科技大学　本科助教（Teaching Assistant）**
**2026.09 – 至今 · 兼职 | Python 程序设计课程 · 定量社会科学专业**

- 负责课程答疑、作业反馈与日常教学支持。

#### 项目经历

### **亚太地区气候政策的 LLM 辅助编码与结构断点分析**
**2025.07 – 2025.11 | 研究项目**

- 构建爬虫与元数据流水线，整理约 4,800 份政策文件（157 个经济体，1900s–2021），映射到 10 大类、101 项指标的能源政策工具分类体系。
- 基于大语言模型（Qwen3、DeepSeek、OpenAI 兼容接口）搭建多语言流水线，完成语种识别、语义分块与英译，并按联合国 SDG 框架做零样本/少样本抽取。
- 将政策工具编码与排放时间序列的结构性断点关联（双重差分），为政策效果估计奠定基础（进行中）。

*Python · Qwen3 / DeepSeek · 多语言 NLP*

---

### **CupVoice** &nbsp;[GitHub](https://github.com/Abulala1/cupvoice)
**2026.06 | Berkeley AI Hackathon**

- 24 小时内从零搭建面向现场体育赛事的 AI 无障碍层：AI 音频解说、字幕、事件卡片与 Braille 盲文输出。
- 设计可切换的无障碍用户档案，开发 React 原型与端到端演示流程，并与队友的 ESP32 盲文硬件联动。

*React · Node.js / Claude API / Deepgram TTS*

---

### **GraphCode：图原生架构 IDE** &nbsp;[GitHub](https://github.com/EvanPKing/graph-code)
**2026.07 – 至今 | 开源项目**

- 参与开发本地优先的图原生 IDE，将代码仓库映射为源码关联的交互式图谱，使 AI 修改限定在选中节点内并以可审查的提案呈现。
- 构建编码智能体的 unified diff 解析与应用流程，加入有界重试并加固 Claude Code CLI 集成。
- 增加 DeepSeek 支持与托管 API 的直接编辑处理，实现 3D 图谱画布与语音驱动的导航命令。

*TypeScript · React Flow · Fastify · SQLite*

#### 技能与竞赛

- **编程语言：** Python、TypeScript / JavaScript、LaTeX
- **大模型 / NLP：** LLM 应用开发、本地部署（Ollama：Qwen3、DeepSeek）、多语言 NLP
- **研究方法：** 模型校准、保形风险控制、目标检测评测、跨域泛化、统计检验（Wilson 区间）
- **框架与工具：** React、Node.js / Express、Fastify、SQLite、Git、Linux
- **竞赛：** HiMCM 美国高中数学建模竞赛 Finalist（决赛入围），2023
- **语言能力：** 英语精通，听说流利
