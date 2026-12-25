<p align="center">
  <img src="./assets/readme/hero-zh.svg" width="100%" alt="active-learning — 基于测试效应与间隔重复的 AI 主动学习教练 Skill，附 1 周记忆留存对比（40% 对比 61%）与 1-3-7-14-30 天间隔刻度">
</p>

<p align="center">
  <strong>简体中文</strong> · <a href="./README.en.md">English</a>
</p>

---

## 这是什么

`active-learning` 是一个面向 AI Agent（Claude Code、Cursor、Orca、Antigravity 等支持 `SKILL.md` 规范的助手）的**主动学习教练 Skill**。

大多数人用 AI 学习时，习惯把问题丢给模型、看一遍流畅的回答、点点头关掉窗口，一周后几乎忘光。`active-learning` 用硬性护栏改写了 AI 的互动方式：它先问清你的目标和真实起点，拆出按依赖排序的学习路线，卡住时只讲卡住的那一步并要求你独立重做，学完后闭卷复述，并把全部进度、错题、闪卡和笔记持久化到本地 Markdown 档案中。

## 为什么这套机制有效

Skill 里的每一条规则都对应已发表的认知与教育心理学研究（完整引用见 [`references/learning-science.md`](./references/learning-science.md)）：

- **测试效应（Testing Effect）**：Roediger & Karpicke (2006) 实验表明，被动重读 4 遍在 1 周后仅记得 **40%**；读 1 遍加测试 3 次，1 周后记得 **61%**。
- **AI 导师必须有护栏**：Bastani 等 (2025, PNAS) 发现，练习时不受限地直接用 GPT 拿答案，撤掉 AI 后考试成绩反而低 **17%**，且学习者误以为自己已经学会；Kestin 等 (2025) 证明，分步引导的 AI 导师能带来显著更高的学习收获。
- **间隔重复（Spaced Repetition）**：Cepeda 等 (2008) 表明，拉大复习间隔比集中刷题更有利于长期留存；本 Skill 按 `1 → 3 → 7 → 14 → 30` 天推进，答错回退到 1 天。
- **闭卷解释与直面误区**：Bisra 等 (2018) 证实自我解释（g ≈ 0.55）与反驳式纠错（g ≈ 0.41）能显著提升迁移能力。

## 运作方式与本地档案

<p align="center">
  <img src="./assets/readme/workflow-zh.svg" width="100%" alt="主动学习 5 阶段闭环与 6 个 AI 教练角色，分别实时写入 map.md、mistakes.md、cards.md、notes.md 与 summary.md">
</p>

Skill 启用 6 个职责分离的教练角色（详见 [`references/roles.md`](./references/roles.md)）：

| 角色 | 触发时机 | 核心规则 |
| --- | --- | --- |
| **Interviewer + Mapmaker** | 开局 | 一次一问（最多 4 问）定清目标、基础与检验标准，拆出 4–8 个按依赖排序的模块 |
| **Examiner** | 摸底 / 模块通过后 | 从易到难逐题加难，直到你开始猜，答错的那一题标为下一步边界 |
| **Explainer** | 尝试后真正卡住 | 只讲卡住的那一步（正文 ≤ 4 句），讲完将模块标为「待重做」，要求脱稿独立重做 |
| **Checker** | 你提交代码/解答/草稿后 | 只逐处指出缺失与逻辑漏洞（it points, you fix），绝不替你重写完整答案 |
| **Listener** | 模块结束 / 完结串联 | 闭卷用自己的话复述，按「你讲的 / 改正后的」对照反馈，确认后写入笔记 |
| **Clerk** | 收尾 / 完结 | 整理你的原始笔记，把新知识与换问法的错题写成单点闪卡，完结时汇编速查表 |

## 快速开始

### 1. 安装 Skill

将本仓库克隆到你的 Agent 工具对应的 Skills 目录：

```bash
# 通用 Agent Skills 目录（如 Antigravity / Orca / Codex 等）
git clone https://github.com/yuxiang1987/active-learning-skill.git ~/.agents/skills/active-learning

# 或者 Claude Code 项目/用户目录
git clone https://github.com/yuxiang1987/active-learning-skill.git ~/.claude/skills/active-learning
```

### 2. 用口令启动学习

日常提问、查资料或让 AI 直接写代码时，这个 Skill **不会**乱触发；只有在你说出以下口令时才会进入教练模式：

| 你说 | 触发动作 |
| --- | --- |
| `开始学 <主题>` | 创建本地档案目录，进入开局访谈、拆路线图与摸底测试 |
| `继续学 <主题>` | 读取本地档案，先抽查到期闪卡，再从 `map.md` 中未通过的模块继续 |
| `复习 <主题>` | 只做 `cards.md` 里的到期闪卡复习，不引入新内容 |
| `直接说` | 跳过当前挣扎直接看答案，并在 `mistakes.md` 记一条记录 |
| `今天到这` | 执行收尾：更新进度、整理笔记、追加闪卡并安排下次复习提醒 |
| `归档 <主题>` | 将已完结主题移入 `_archived/` 目录，停止后续复习提醒 |

> 建议每次学习开启一个新会话：开头说「继续学 XX」，结尾说「今天到这」。全部状态保存在本地 Markdown 中，不依赖聊天上下文。

## 本地档案结构

默认学习档案目录为 `<learning-dir>/<主题>/`（可在 `SKILL.md` 中改成你偏好的本地目录，例如 `~/learning/`）：

```text
<learning-dir>/
├── profile.md            # 所有主题共用的学习者档案（工具、背景、偏好）
└── <主题>/
    ├── map.md            # 目标、当前水平、模块路线图、进行中状态、术语底稿与推荐资料
    ├── mistakes.md       # 错题与卡点日志（结构化，只追加不覆盖）
    ├── cards.md          # 间隔重复闪卡（1 → 3 → 7 → 14 → 30 天）
    ├── notes.md          # 用户原始复述与确认后的整理大纲
    └── summary.md        # 全部模块通过并完成全局串讲后生成的一页速查表
```

本仓库同时内置了开箱即用的 5 份模板文件，位于 [`templates/`](./templates/)。

## 仓库目录

```text
active-learning-skill/
├── SKILL.md                      # 核心 Skill 指令与完整状态机流程
├── references/
│   ├── roles.md                  # 6 个教练角色的操作细则与提示词依据
│   └── learning-science.md       # 认知与学习科学实证文献清单
├── templates/                    # 5 份本地学习档案 Markdown 模板
│   ├── profile.md
│   ├── map.md
│   ├── mistakes.md
│   ├── cards.md
│   └── notes.md
├── assets/readme/                # 纯原生 SVG 视觉素材（中英文）
├── README.md                     # 中文文档（默认）
├── README.en.md                  # 英文文档
└── LICENSE                       # MIT License
```

## 适用边界与说明

- **支持两类主题**：`学知识`（按概念拆模块、出题与复述检验）与 `做项目`（按用户自定验收标准拆可交付小步，逐条评判差距并迭代）。
- **不做代写**：这个 Skill 故意制造「合意困难（Desirable Difficulty）」。如果你只想快速拿一段现成代码或查一个参数，直接普通提问即可，不必使用触发口令。
- **隐私与定制**：公开版 `SKILL.md` 使用 `<learning-dir>/` 占位路径，你可以直接改成本机 Obsidian 仓库或任意笔记目录，无缝同步到自己的知识库。

## 许可证

本项目基于 [MIT License](./LICENSE) 开源。
