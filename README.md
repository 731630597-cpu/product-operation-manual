# Product Operation Manual

> 面向 Codex 的产品操作手册 Skill：把产品页面、截图、功能说明和流程规则整理成带截图圈注、编号说明、操作步骤和检查清单的中文产品手册。

![GitHub Repo stars](https://img.shields.io/github/stars/731630597-cpu/product-operation-manual?style=social)
![GitHub forks](https://img.shields.io/github/forks/731630597-cpu/product-operation-manual?style=social)
![License](https://img.shields.io/badge/license-MIT-blue)
![Codex Skill](https://img.shields.io/badge/Codex-Skill-111111)
![Manual](https://img.shields.io/badge/Product-Manual%20Builder-2563eb)

仓库地址：https://github.com/731630597-cpu/product-operation-manual

## 📖 项目介绍

`product-operation-manual` 是一个用于生成产品操作手册的 Codex Skill，适合把 Web 产品、后台系统、业务工具、AI 工作台、内部运营平台等整理成可交付的中文用户指南、SOP、培训手册或 HTML 操作说明。

它强调**截图优先、圈注清楚、步骤可执行、边界讲明白**：不仅告诉用户“点哪里”，还说明“什么时候用、点击后发生什么、哪些操作会产生费用/提交/权限变化/状态变化”。

## ✨ 核心功能

- ✅ **自包含 HTML 手册**：默认生成单文件 HTML，可嵌入截图为 base64，方便微信、邮件、IM 转发
- ✅ **截图圈注说明**：支持红框高亮、编号标记、浮动说明和图下注释
- ✅ **场景入口判断**：适合多入口、多流程、多角色产品，先帮用户判断该走哪条路径
- ✅ **步骤化操作说明**：用清晰的“做什么 -> 结果是什么”结构写流程
- ✅ **规则/字段/变量表**：适合解释模板、提示词、开关、变量、导入导出、权限和任务状态
- ✅ **风险与边界提醒**：突出费用、模型调用、不可逆提交、权限限制、发布边界等关键事项
- ✅ **打印友好**：HTML 模板包含响应式和 print-friendly 样式，可作为培训资料或归档文档
- ✅ **多格式延展**：需要 Word/PDF 时，可结合 Codex 文档能力继续产出 DOCX/PDF

## 🖼️ 效果预览

典型手册结构：

```text
产品操作手册
├── 封面：标题、对象、日期、版本
├── 目录
├── 一、先判断用哪个入口/场景
├── 二、核心流程 A：图上看操作
├── 三、核心流程 A：规则/字段/模板怎么写
├── 四、核心流程 B：图上看操作
├── 五、提交前/上线前/发布前检查
└── 页脚：版本、维护人、更新时间
```

截图圈注结构：

```html
<figure class="shot annotated-shot">
  <div class="shot-title">任务创建页</div>
  <div class="shot-wrap">
    <img src="data:image/png;base64,..." alt="任务创建页" />
    <div class="mark" style="left:17%;top:18%;width:19%;height:16%;">
      <span class="pin">1</span>
    </div>
  </div>
  <ol class="legend">
    <li><b>1</b>填写批次名，用于后续检索。</li>
  </ol>
</figure>
```

工作流预览：

```mermaid
flowchart LR
  A[产品页面/截图/说明] --> B[手册大纲]
  B --> C[截图圈注与步骤说明]
  C --> D[规则/字段/边界补充]
  D --> E[HTML/DOCX/PDF 操作手册]
```

## 🚀 快速开始

### 环境依赖

- Codex Desktop / Codex CLI
- 可选：浏览器或截图工具，用于采集产品界面截图

### 1. 克隆仓库

```bash
git clone https://github.com/731630597-cpu/product-operation-manual.git
cd product-operation-manual
```

### 2. 安装 Skill

```bash
mkdir -p ~/.codex/skills
cp -R . ~/.codex/skills/product-operation-manual
```

### 3. 刷新 Codex

重启 Codex，或新开一个会话，让 Skill 列表重新加载。

### 4. 开始使用

```text
帮我把这个后台系统写成一份产品操作手册，包含截图圈注、编号说明和提交前检查。
```

```text
根据这些截图，生成一份中文 HTML 操作手册，适合发给一线运营同事。
```

```text
把这个 AI 工作台整理成 SOP，说明每个入口适合什么场景、点击后会发生什么。
```

## ⚙️ 配置说明

这个 Skill 本身不需要 API Key 或环境变量。可选输入包括：

- 产品 URL、本地页面或运行中的 Web App
- 用户上传的截图
- 功能说明、PRD、培训材料或操作流程
- 需要复刻的历史手册样式

默认输出为自包含 HTML。如果明确要求 Word 或 PDF，可在 Codex 中结合文档能力生成 DOCX/PDF。

## 📚 完整文档

- Skill 主说明：[SKILL.md](./SKILL.md)
- 手册样式指南：[references/style-guide.md](./references/style-guide.md)
- HTML 手册模板：[assets/manual-template.html](./assets/manual-template.html)
- Codex UI 元信息：[agents/openai.yaml](./agents/openai.yaml)

## 🧩 项目结构

```text
.
├── SKILL.md                         # Skill 入口、工作流和输出规则
├── agents
│   └── openai.yaml                  # Codex UI 元信息
├── assets
│   └── manual-template.html         # 自包含 HTML 手册模板
├── references
│   └── style-guide.md               # 手册文案、截图圈注和版式规范
├── README.md                        # 项目说明
└── LICENSE                          # 开源协议
```

## ❓ 常见问题

### 1. 没有截图能生成手册吗？

可以，但会使用清晰标注的占位截图块，并说明还需要补哪些截图。要做正式交付，建议提供关键页面截图或让 Codex 访问本地/线上界面。

### 2. 为什么默认生成 HTML？

HTML 更适合承载截图、红框圈注、编号说明、响应式排版和打印样式，也便于后续转 PDF 或放进知识库。

### 3. 截图为什么建议嵌入 base64？

单文件 HTML 更适合通过微信、邮件、飞书、IM 等渠道传递，不容易丢失 `assets` 文件夹。图片很多或文件很大时，也可以改为外链资源目录。

### 4. 适合写哪些产品？

适合后台系统、运营平台、AI 工具、数据看板、内容中台、审核系统、任务平台、CRM、内部工作台等需要清楚说明操作流程的产品。

## 🤝 参与贡献

欢迎提交 Issue 和 PR，尤其是这些方向：

1. 增加更多 HTML 手册模板
2. 优化截图圈注组件和打印样式
3. 补充不同产品类型的手册结构
4. 增加 DOCX/PDF 转换实践
5. 改进移动端阅读和长图截图排版

建议流程：

```bash
git checkout -b feature/your-feature
git commit -m "Describe your change"
git push origin feature/your-feature
```

然后发起 Pull Request。

## 📝 更新日志

### v0.1.0

- 初始化产品操作手册 Skill
- 增加自包含 HTML 手册模板
- 增加截图圈注、步骤说明、场景入口和检查清单规范
- 增加中文与英文 README

## 👨‍💻 作者

- GitHub：[@731630597-cpu](https://github.com/731630597-cpu)

## 📜 开源协议

本项目使用 MIT 协议，详情查看 [LICENSE](./LICENSE)。

## ⭐ 支持项目

如果这个 Skill 对你有帮助，欢迎点个 Star。你的支持会帮助我持续沉淀更好用的产品手册生成方法。

---

# Product Operation Manual

> A Codex Skill for creating product operation manuals with screenshots, annotations, step-by-step instructions, callouts, and final checklists.

## What It Does

`product-operation-manual` turns product pages, screenshots, feature notes, and workflow rules into polished Chinese product manuals, SOPs, training handbooks, and HTML user guides.

It is designed for operational clarity: screenshot-first explanations, numbered annotations, explicit side effects, and practical checklists.

## Features

- **Self-contained HTML manuals** with embedded CSS and optional base64 screenshots
- **Screenshot annotations** with red highlight boxes, numbered pins, notes, captions, and legends
- **Scenario-based entry guidance** for products with multiple workflows
- **Step-by-step user instructions** focused on actions and outcomes
- **Rules and field tables** for variables, toggles, templates, imports, exports, permissions, and task states
- **Risk callouts** for cost, model calls, irreversible submissions, permissions, and publishing boundaries
- **Print-friendly layout** for training and archive use

## Quick Start

```bash
git clone https://github.com/731630597-cpu/product-operation-manual.git
cd product-operation-manual
mkdir -p ~/.codex/skills
cp -R . ~/.codex/skills/product-operation-manual
```

Restart Codex or open a new session so the Skill list refreshes.

Example prompt:

```text
Create a Chinese product operation manual from these screenshots, with numbered annotations and a final checklist.
```

## Documentation

- [SKILL.md](./SKILL.md)
- [Style guide](./references/style-guide.md)
- [HTML template](./assets/manual-template.html)

## License

MIT. See [LICENSE](./LICENSE).
