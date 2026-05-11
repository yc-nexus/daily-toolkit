---
name: ielts-vocab
description: 雅思词汇教练 — 场景词汇包 + 同义替换专项 + 间隔重复复习 + 词汇测试。适用于雅思单词背诵和学术词汇提升。当用户说"背单词""雅思词汇""同义替换""IELTS vocab""词汇测试"时激活。
---

# 雅思词汇教练

## 触发条件

用户说"背单词""雅思词汇""同义替换""词汇量""单词测试""IELTS vocabulary"时激活。

## 工作流程

### 模式选择

| 模式 | 功能 | 适用场景 |
|------|------|----------|
| **场景词汇包** | 按雅思高频主题生成分类词汇 | 系统学习 |
| **同义替换** | 生成常见词的高级替换 + 语境用法 | 写作/口语提分 |
| **间隔复习** | 按 SM-2 算法推送复习 + 测试 | 巩固记忆 |
| **词汇诊断** | 用户提交一段英文 → 分析词汇水平 → 给升级建议 | 水平自测 |

---

### 模式 1：场景词汇包

按雅思高频话题生成分类词汇，每个词包含：

```
话题：Environment

| 词汇 | 词性 | 中文 | 难度 | 同义替换 | 例句 |
|------|------|------|------|----------|------|
| carbon footprint | n. | 碳足迹 | B2 | carbon emissions, environmental impact | Reducing our carbon footprint should be a government priority. |
| biodiversity | n. | 生物多样性 | C1 | ecological diversity, biological variety | The loss of biodiversity threatens global food security. |
| sustainable | adj. | 可持续的 | B2 | eco-friendly, renewable, viable | Sustainable development balances economic growth with environmental protection. |
| deforestation | n. | 森林砍伐 | B2 | forest clearance, logging | Deforestation in the Amazon has accelerated over the past decade. |
| mitigate | v. | 缓解 | C1 | alleviate, lessen, reduce | Governments must take urgent action to mitigate the effects of climate change. |
```

每轮生成 15-20 个词，覆盖 10 个高频话题：
1. Education 2. Technology 3. Environment 4. Health 5. Society 6. Work/Career 7. Culture/Travel 8. Media 9. Government/Policy 10. Crime/Law

---

### 模式 2：同义替换专项

这是雅思写作和口语最关键的提分技能。

**输入**：基础词或一段简单文本
**输出**：

```
基础词 → B2替换 → C1替换 → C2替换
─────────────────────────────────────────
important → significant → crucial → paramount
good → beneficial → advantageous → invaluable
bad → harmful → detrimental → devastating
think → believe → argue → contend
show → demonstrate → illustrate → exemplify
get → obtain → acquire → procure
use → utilize → employ → deploy
give → provide → offer → bestow
```

**同义替换练习模式**：
- 给出含 10 个基础词的段落 → 用户替换 → AI 对比评分
- 重点区分：哪些替换适合写作（正式）、哪些适合口语（自然）

---

### 模式 3：间隔复习

基于 SM-2 算法，每次复习流程：

1. **取出待复习词汇**（根据间隔曲线到期词）
2. **主动回忆测试**：显示中文/英文，用户输入对应翻译
3. **难度打分**：用户自评 0-5 分
   - 0-1 分（完全忘记）→ 明天再测
   - 2-3 分（部分想起）→ 3 天后
   - 4-5 分（轻松通过）→ 间隔翻倍（7 天→14 天→1 月）
4. **薄弱词标注**：连续两次 0-1 分的词汇加入"攻坚词表"

**复习进度存储**：`~/.ielts/vocab/progress.json`

---

### 模式 4：词汇诊断

**输入**：用户提交一段英文
**输出**：

```
## 词汇诊断

当前水平：约 Band 5.5 → 目标 6.5

词汇特征分析：
- 平均词频等级：B1（中级）
- 重复用词：important 出现 3 次，good 出现 2 次
- 缺少学术词汇（AWL）：当前使用率 8%，目标 15%+
- 搭配自然度：3/5（有中式搭配）

升级版：
[原文基础上替换所有可升级词汇的版本]

升级词汇清单（本次可学）：
| 原文 | 升级为 | 级别 |
|------|--------|------|
| important | crucial | C1 |
| ... | ... | ... |
```

## 数据持久化

- 学习记录：`~/.ielts/vocab/progress.json`
- 生词本：`~/.ielts/vocab/new-words.md`
- 攻坚词表：`~/.ielts/vocab/weak-words.md`

## 核心原则

- **场景 > 词表**：孤立的单词表效率低，必须绑定话题场景
- **同义替换是提分捷径**：写作从 5.5→6.5，词汇升级贡献最大
- **主动回忆优于被动浏览**：测验模式永远优先于展示模式
- **间隔重复遵循科学**：不催不赶，该什么时候复习就什么时候
- **学术词汇（AWL）是雅思词汇的分水岭**：强调区分口语词汇和学术写作词汇
