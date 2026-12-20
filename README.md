# Awesome Gaokao [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> 高考备考资源精选 · 真题库、备考工具、学习方法、逻辑思维、AI 辅助、志愿填报，全部开源免费

A curated list of open-source tools, exam banks, learning methods, and resources for China's National College Entrance Examination (高考). Covers all major subjects and study strategies.

---

## Contents

- [🧰 备考工具 · Study Tools](#-备考工具--study-tools)
- [📐 数学 · Math](#-数学--math)
- [⚡ 物理 · Physics](#-物理--physics)
- [📖 英语 · English](#-英语--english)
- [🧬 生物 · Biology](#-生物--biology)
- [📚 综合资料 · Study Materials](#-综合资料--study-materials)
- [🧠 学习方法 · How to Study](#-学习方法--how-to-study)
- [🎬 数学动画与可视化 · Math Visualization](#-数学动画与可视化--math-visualization)
- [🎓 志愿填报 · College Application](#-志愿填报--college-application)
- [🤖 AI 辅助 · AI-Powered Tools](#-ai-辅助--ai-powered-tools)
- [🔬 AI 基准数据 · Benchmarks](#-ai-基准数据--benchmarks)
- [🔗 延伸 · Related Lists](#-延伸--related-lists)

---

## 🧰 备考工具 · Study Tools

可以直接在浏览器里用的交互工具，无需安装，手机可用。

- [gaokao-tools](https://github.com/daligao/gaokao-tools) — 免费离线备考工具箱，22个工具覆盖6科：英语词汇/语法/写作/完形/阅读真题，数学公式闪卡78张，物理公式闯关60题，生物真题380套，化学/物理/语文考点速查。手机可用，无需登录。· [在线试用](https://daligao.github.io/gaokao-tools/)
- [EXAM-MASTER](https://github.com/CiE-XinYuChen/EXAM-MASTER) ⭐182 — 基于 Flask 的在线刷题系统，支持题库管理、随机出题、模拟考试、收藏标记、统计分析，可自托管部署。
- [gaokao_exam](https://github.com/shaodongtang/gaokao_exam) ⭐86 — 高考试卷 LaTeX 模板集合，可本地排版生成标准格式试卷，适合老师自制模拟卷。
- [carden](https://github.com/alyssaxuu/carden) ⭐486 — 带间隔重复和游戏化机制的闪卡工具，开源可自托管。间隔重复是目前科学证明最有效的记忆方法之一，适合背高考词汇和公式。
- [gaokao_tutor](https://github.com/chipfighter/gaokao_tutor) ⭐60 — 基于 LangGraph 的高考辅导 Agent，集成情感识别、RAG 试卷检索与个性化学习规划。
- [education-skills](https://github.com/flysheep-ai/education-skills) ⭐80 — Claude Code 教育类 Skills 集合，含各科辅导和学习支持工具，可接入 AI 对话式辅导。
- [ReMynd](https://remyndai.com) - macOS 桌面应用，为你和你的 AI Agent 提供本地照相记忆。捕获当前窗口并在 Mac 本地进行语音转录，默认保存在你的电脑上。

## 📐 数学 · Math

- [gaokaomath](https://github.com/deekur/gaokaomath) ⭐1416 — 历年高考数学真题完整收录（1952–2026），按年份整理，GitHub 上最全的高考数学真题库。
- [manim](https://github.com/3b1b/manim) ⭐90017 — 3Blue1Brown 出品的数学动画引擎，用代码生成优美的数学可视化视频。配合 [3B1B YouTube](https://www.youtube.com/c/3blue1brown) 频道，是理解高中数学底层逻辑最好的免费资源。
- [project-asteria](https://github.com/woct0rdho/project-asteria) ⭐45 — 面向竞赛和拔高方向的进阶数学入门，涵盖高等数学与理论物理基础，适合尖子生冲刺。

## ⚡ 物理 · Physics

- [gaokaophysics](https://github.com/deekur/gaokaophysics) ⭐91 — 历年高考物理真题收录，与 gaokaomath 同一作者，按年份整理，包含全国卷及各省卷。
- [Physics-Notebook](https://github.com/CasberryIndia/Physics-Notebook) ⭐280 — 物理概念交互可视化集合，含实时仿真动画，帮助直观理解力学/电磁/光学等抽象概念。· [在线访问](https://physics-notebook.casberry.in)
- [physicshub](https://github.com/physicshub/physicshub.github.io) ⭐60 — 开源物理学习平台，用交互仿真演示公式，支持用户贡献新演示。· [在线访问](https://physicshub.github.io)

## 📖 英语 · English

- [awesome-gaokao-english](https://github.com/daligao/awesome-gaokao-english) — 高考英语资源精选列表：词汇、语法、写作、完形填空、阅读，收录工具、学习平台、GitHub 项目。
- [GAOKAO-Bench](https://github.com/OpenLMLab/GAOKAO-Bench) ⭐788 — 含英语科目的高考 AI 评测框架，2811道真题（2010–2022），结构化数据可用于题型分析。
- [AI-Gaokao](https://github.com/ExpressAI/AI-Gaokao) ⭐109 — Gaokao English AI benchmark，含听力、完形、阅读、填空四类题型的标准化数据集。

## 🧬 生物 · Biology

- [gaokao-tools/shengwu](https://github.com/daligao/gaokao-tools) — 内含生物选择题真题380套（全国卷+各省卷）、生物填空对对碰、生物考点速查手册（30+章节130+考点），离线可用。
- [GAOKAO-MM](https://github.com/OpenMOSS/GAOKAO-MM) ⭐82 — ACL 2024，含生物图表题的多模态高考基准，覆盖含图选择题，可用于了解图表题考点分布。

## 📚 综合资料 · Study Materials

- [Mathematics_Physics_Chemistry_Books](https://github.com/weiyayun925104/Mathematics_Physics_Chemistry_Books) ⭐302 — 小学/初中/高中数理化自学资料汇总，含经典甲种本、中学数学实验教材、数物化生英语语文全科 PDF，适合自学补基础。
- [Gaokao-Study-Materials](https://github.com/HK-SHAO/Gaokao-Study-Materials) ⭐39 — 高中各科学习资料和高考备考资料汇总，包含英语真题 PDF、各科笔记，学生自发整理。
- [Laosheng.top](https://github.com/DiamonWoo/Laosheng.top) ⭐145 — 汇总教育、新闻、工具类资源，含高考相关资源入口，节约搜寻时间。

## 🧠 学习方法 · How to Study

> 备考不只是刷题，方法对了事半功倍。以下是经过认知科学验证的高效学习策略和工具。

**核心方法（无需任何工具）：**
- **间隔重复 (Spaced Repetition)** — 不要集中背，每隔一天/三天/一周复习一次，遗忘曲线决定了这比连续背高效3-5倍。工具：[carden](https://github.com/alyssaxuu/carden) ⭐486
- **主动回忆 (Active Recall)** — 看完知识点后合上书，强迫自己默写而不是重读。背公式、背词汇都应用这个方式。
- **费曼技巧 (Feynman Technique)** — 把某个知识点用最简单的语言讲给一个小学生听，讲不清楚的地方就是还没真正理解的地方。适合物理/化学概念。
- **番茄工作法 (Pomodoro)** — 25分钟专注 + 5分钟休息，手机放另一个房间。注意力是稀缺资源，保护它。
- **错题本原则** — 不要抄题，只记：①我哪里想错了 ②正确思路是什么。一个月后再做一遍错题，还错的才是真弱点。

**工具推荐：**
- [carden](https://github.com/alyssaxuu/carden) ⭐486 — 间隔重复闪卡，开源，支持游戏化
- [awesome-cognitive-science](https://github.com/daligao/awesome-cognitive-science) — 认知科学资源列表，含记忆、注意力、学习策略相关研究

## 🎬 数学动画与可视化 · Math Visualization

理解数学最快的方式是"看见"它，而不是死记公式。

- [manim](https://github.com/3b1b/manim) ⭐90017 — 3Blue1Brown 的数学动画引擎，用 Python 生成精美的数学概念动画。看不懂某个高中数学概念，先去 [3B1B YouTube](https://www.youtube.com/c/3blue1brown) 搜一搜。
- [Physics-Notebook](https://github.com/CasberryIndia/Physics-Notebook) ⭐280 — 物理概念交互可视化，直接在浏览器里"做实验"
- [physicshub](https://github.com/physicshub/physicshub.github.io) ⭐60 — 物理公式交互演示，开源可贡献

## 🎓 志愿填报 · College Application

- [gkvr_system](https://github.com/electronic-pig/gkvr_system_backend) ⭐112 — 高考志愿推荐系统，前后端完整开源，基于往年录取数据智能推荐院校专业。
- [Zhangxuefeng-AI-gaokao](https://github.com/Pilot1799/Zhangxuefeng-AI-gaokao) ⭐88 — 基于本地知识库 + 向量引擎 + 大模型的高考志愿咨询系统，开源可自托管。
- [gaokao-advisor-skill](https://github.com/ZeoxCode/gaokao-advisor-skill) ⭐68 — 站在考生和家长一边的高考志愿决策 Agent，可接入 Claude Code 使用。
- [gaokao-mentor-wisdom](https://github.com/dongsheng123132/gaokao-mentor-wisdom) ⭐62 — 张雪峰志愿填报语录结构化 JSON 数据集，含专业选择、院校推荐、就业前景分析。
- [gaokao](https://github.com/firmianay/gaokao) ⭐46 — 高考志愿参考系统，整理各省历年录取分数线数据。

## 🤖 AI 辅助 · AI-Powered Tools

- [gaokao_tutor](https://github.com/chipfighter/gaokao_tutor) ⭐60 — LangGraph 多智能体框架，集成 RAG 试卷检索，提供个性化学习建议。
- [gaokao-advisor-skill](https://github.com/ZeoxCode/gaokao-advisor-skill) ⭐68 — Claude Code Skill，志愿填报决策辅助。
- [education-skills](https://github.com/flysheep-ai/education-skills) ⭐80 — Claude Code 教育 Skills，各科辅导对话接入。

## 🔬 AI 基准数据 · Benchmarks

> 以高考题为测试集评估 AI 能力的数据集，也可用于了解各科考点分布和出题规律。

- [GAOKAO-Bench](https://github.com/OpenLMLab/GAOKAO-Bench) ⭐788 — 最广泛使用的高考 AI 评测框架，语文/数学/英语/理综/文综，2811题（2010–2022）。
- [GAOKAO-Eval](https://github.com/open-compass/GAOKAO-Eval) ⭐125 — OpenCompass 出品，支持主流大模型自动评测，含多科目分类统计。
- [GAOKAO-MM](https://github.com/OpenMOSS/GAOKAO-MM) ⭐82 — ACL 2024，多模态高考基准，含物理、化学、生物图表类选择题。
- [AI-Gaokao](https://github.com/ExpressAI/AI-Gaokao) ⭐109 — 英语专项 benchmark，听力/完形/阅读/填空四类结构化数据。
- [AGIEval](https://github.com/ruixiangcui/AGIEval) — 含 gaokao-english 子集，广泛用于测试 GPT-4 等模型的考试水平。
- [GAOKAO-Bench-Updates](https://github.com/OpenLMLab/GAOKAO-Bench-Updates) ⭐48 — GAOKAO-Bench 持续更新版，补充最新年份真题。

## 🔗 延伸 · Related Lists

我们维护的相关 awesome 列表，可配合使用：

- [awesome-gaokao-english](https://github.com/daligao/awesome-gaokao-english) — 高考英语专项资源
- [awesome-cognitive-science](https://github.com/daligao/awesome-cognitive-science) — 认知科学：记忆、注意力、学习策略
- [awesome-interactive-learning](https://github.com/daligao/awesome-interactive-learning) — 交互式学习工具
- [awesome-mental-models](https://github.com/daligao/awesome-mental-models) — 思维模型：提升逻辑思考能力
- [awesome-educational-games](https://github.com/daligao/awesome-educational-games) — 寓教于乐的教育游戏
- [awesome-productivity](https://github.com/daligao/awesome-productivity) — 效率工具：时间管理/专注力

---

## Contributing

欢迎提交 PR 添加优质资源。请确保：
- 仓库公开且持续维护（或虽不更新但内容完整有价值）
- 与高考备考或高中学习直接相关
- 附简短中文说明

## License

[CC0](LICENSE)
