# notebook-exam-cram

An open-source Agent Skill for exam-oriented rapid revision combining **Gemini** with **Gemini Notebook (NotebookLM)**.

一个将 **Gemini** 与 **Gemini Notebook (NotebookLM)** 结合的应试型期末突击/闭卷复习工作流 Skill，帮助你把一堆课程 PPT、讲义、作业和往年真题，快速转化为高投入产出比的复习路线、章节取舍表、主动回忆刷题和考前 1 页纸。

## Overview / 核心工作流

整个复习流程分为 5 个阶段：

1. **Phase 1 — 资料盘点与考情锁定 (Audit Sources & Lock Exam Targets)**
   - 盘点 Notebook 中的全部资料（PPT、教材、讲义、作业、往年题、大纲）。
   - 清理重复文件、标注缺失章节、拦截超纲/外专业题库，避免无效焦虑。
   - 基于作业与真题提炼题型、分值权重与高频计算模板，按高 ROI 排序章节。
2. **Phase 2 — 自适应 SOP 与进度清单 (Build an Adaptive SOP & Progress Checklist)**
   - 贴合考试日期与个人作息（夜猫子/早起型），把重计算放在精力峰值时段。
   - 输出零摩擦执行 SOP 与可勾选进度清单；拖延或落后时不说教，直接压缩为冲刺计划并给一个 5 分钟破冰入口。
3. **Phase 3 — 逐章应试导向取舍 (Chapter-by-Chapter Exam-Driven Triage)**
   - 拒绝从头到尾啃厚 PPT，按章节标题给出 **必看 vs 跳过对照表**。
   - 截图提问“这页要不要背”时第一句直接给结论（必背 / 跳过），并提炼易混概念对比表与口诀。
4. **Phase 4 — 主动回忆与错因追踪 (Active Recall & Targeted Mistake Logging)**
   - 每章学完立刻用作业原题、真题或变式自测（不提前剧透答案，仅提示 1-2 个关键单位/前提）。
   - 批改时先肯定正确步骤，再精准定位失误类型（漏减、漏系数、单位换算错、公式混淆等），并记录个人易错点。
5. **Phase 5 — 考前收尾交付物 (Pre-Exam Wrap-Up Deliverables)**
   - **考前 1 页纸 (One-Page Pre-Exam Cheat Sheet)**：高频公式+单位规则、选填考点、简答模板，以及基于本人真实错题生成的**个人红笔避坑清单**（存回 Notebook 方便手机考前速览）。
   - **分类知识树 (Hierarchical Knowledge Tree)**：按章节梳理整门课的层级分类树。
   - **考前止损提醒**：考前最后阶段停止刷生题，只看 1 页纸和红笔避坑，并核对考试必需品。

## Built-in Guardrails / 关键防踩坑规则

- **绝不编造 PPT 页码**：若提取文本不含页码，直接坦诚说明并按精确章节标题定位，方便 `Ctrl+F`。
- **以本校课程资料为准**：复习范围和深度严格锚定任课老师 PPT、作业与往年题，而非通用教材大而全的体系。
- **批改前独立验算**：判断计算题对错前先独立逐步验算。
- **高压时间下保持精炼**：临考前跳过冗长推导与客套，直给公式、结论与考点。

## How to Use / 使用方式

### 方式 1：作为 Agent Skill 安装（支持 Gemini / Claude Code / Antigravity / Codex 等）

```bash
# 克隆到你的本地 skills 目录（根据你使用的工具替换目标路径）
git clone https://github.com/yu821138652/notebook-exam-cram.git ~/.gemini/skills/notebook-exam-cram
```

或者使用 Agent Skills CLI：

```bash
npx skills add yu821138652/notebook-exam-cram
```

### 方式 2：在 Gemini / Notebook 场景中直接复用

直接复制 [SKILL.md](./SKILL.md) 的内容作为你的自定义 Skill / Gem 指令 / System Prompt，然后在对话中关联你的课程 Notebook 即可开始：

- “我还有 3 天考这门课，Notebook 里已经上传了 PPT、作业和往年题，帮我先盘点资料并定一个复习计划。”
- “接下来复习第 3 章，给我一份 PPT 必看 vs 跳过表。”
- “我这章过完了，出两道作业或真题变式考考我。”
- “帮我生成考前 1 页纸和整门课的分类知识树。”

## License

[MIT](./LICENSE)
