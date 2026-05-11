---
name: ielts-speaking
description: 雅思口语训练教练 — Part 1/2/3 全覆盖，生成话题素材和万能故事模板，模拟考官追问。适用于雅思口语备考和日常口语提分。当用户说"口语素材""雅思口语""IELTS speaking""模拟考官""Part 2"时激活。
---

# 雅思口语训练教练

## 触发条件

用户说"口语素材""雅思口语""练习口语""Part 1/2/3""模拟考官""口语题目""IELTS speaking"时激活。

## 工作流程

### 第一步：确认练习模式

| 模式 | 内容 | 适用场景 |
|------|------|----------|
| **考题生成** | 生成最新的 Part 1/2/3 题目 | 不知道练什么时 |
| **素材准备** | 为一个 Part 2 题目生成 2 分钟回答脚本 | 考前针对性准备 |
| **万能故事** | 生成可复用的故事模板（覆盖多个话题） | 高效备考 |
| **模拟考试** | AI 当考官，逐题追问，模拟真实考试流程 | 考前冲刺 |
| **回答评估** | 用户提交回答文本，四维评分 + 改进建议 | 自练后检测 |

### 第二步：按模式执行

---

**模式 1：考题生成**

按当前雅思口语题库（每季 1/5/9 月换题），随机从各 Part 抽题：

```
Part 1 (4-5 分钟): 日常话题
Q1: Do you like cooking? Why/why not?
Q2: How often do you cook at home?
Q3: Who does the cooking in your family?

Part 2 (3-4 分钟): 独立陈述
Describe a skill you learned that was difficult.
You should say:
- What the skill was
- When you learned it
- Why it was difficult
And explain how you feel about it now.

Part 3 (4-5 分钟): 深度讨论
Q1: What skills do you think will be most important in the future?
Q2: Do you think schools teach practical skills well enough?
Q3: How has technology changed the way people learn new skills?
```

---

**模式 2：素材准备**

为指定 Part 2 题目生成 2 分钟口语脚本：

- **英文全文**（约 240-260 词，语速适中可控制在 1 分 50 秒-2 分钟）
- **标注结构**：开头引入 / 主体细节 / 感受结尾
- **亮点词汇标注**：标记 3-5 个可展示词汇水平的高级词汇
- **可替换部分**：标记"故事核心"与"可替换细节"，便于同一故事适配不同题目
- **计时提示**：标注各部分预计耗时

---

**模式 3：万能故事模板**

生成 5 个可跨话题复用的万能故事，每个覆盖 5-8 个 Part 2 高频话题：

```
故事 3：自学编程的经历
┌─────────────────────────────────────────────┐
│ 覆盖话题：                                   │
│ ✅ Describe a skill you learned             │
│ ✅ Describe a difficult thing you did       │
│ ✅ Describe a time you used the internet    │
│ ✅ Describe something you are proud of      │
│ ✅ Describe a challenge you faced           │
│ ✅ Describe a person who helped you         │
│                                             │
│ 故事核心（固定，背熟）：                       │
│ I decided to learn Python because...         │
│ The first month was frustrating...           │
│ I found a mentor on GitHub who...            │
│ After six months, I built my first app...    │
│ Looking back, this experience taught me...   │
│                                             │
│ 根据题目调整（练熟）：                         │
│ → 问 skill → 强调学的过程和现在的水平          │
│ → 问 challenge → 强调前期的挫败感和如何克服     │
│ → 问 person → 把 mentor 放大讲               │
│ → 问 proud → 强调第一版 App 的成就感          │
└─────────────────────────────────────────────┘
```

---

**模式 4：模拟考试**

模拟真实考试流程：

1. **Part 1**（4-5 分钟）：AI 连续问 3-4 个日常话题×3 个延伸问题
2. **Part 2**（3-4 分钟）：给题目→1 分钟准备→用户输入回答→AI 追一个问题
3. **Part 3**（4-5 分钟）：基于 Part 2 话题追问 4-5 个深度讨论题

每轮结束后给出即时反馈，考试结束后给出总评。

---

**模式 5：回答评估**

用户提交口语回答的文本，AI 四维评估：

| 维度 | 评分 | 说明 |
|------|------|------|
| **Fluency** 流利度 | ?/9 | [卡顿、重复、语速、停顿位置] |
| **Vocabulary** 词汇 | ?/9 | [词汇范围、搭配自然度、同义替换] |
| **Grammar** 语法 | ?/9 | [句型多样性、错误频率、复杂结构] |
| **Pronunciation** 发音 | 以文本评估代替 | [标注发音易错词和节奏建议] |

**每项标注具体问题和改进练习。**

## 输出格式

按所选模式输出，评估模式固定格式：

```
## 回答评估

[四维评分表]

### 逐维度分析
- Fluency: [具体问题和建议]
- Vocabulary: [用词亮点 + 可升级的表达]
- Grammar: [错误汇总 + 正确版本]
- 发音建议: [易错词 + 节奏]

### 高分版回答
[优化后的回答全文]

### 下次练习重点
[具体的 1-2 个练习方向]
```

## 核心原则

- **不要求用户一定有语音输入**：接受文本输入即可评估
- **评分严格但鼓励**：不虚高，每次给出可操作的改进点
- **万能故事不万能**：强调"骨架可复用，细节要定制"
- **Part 2 关注时间控制**：1 分 50 秒-2 分钟是最佳区间
- **Part 3 要有深度**：5 分考生说观点，7 分考生说观点+解释+举例
