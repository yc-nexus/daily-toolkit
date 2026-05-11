# Daily Toolkit

为日常生活和学习场景打造的 Claude Code 实用技能包。

## 已包含技能

| 技能 | 用途 | 触发词 |
|------|------|--------|
| [简历定制师](.claude/skills/resume-tailor/SKILL.md) | JD 匹配分析、简历改写、投递策略 | "改简历"、"匹配JD"、"投这个岗位" |
| [雅思写作批改](.claude/skills/ielts-writing/SKILL.md) | 四维评分 + 逐句精批 + 范文改写 | "批改作文"、"雅思写作"、"帮我打分" |
| [雅思口语训练](.claude/skills/ielts-speaking/SKILL.md) | 考题生成 / 素材准备 / 万能故事 / 模拟考官 | "口语素材"、"模拟考官"、"Part 2" |
| [雅思词汇教练](.claude/skills/ielts-vocab/SKILL.md) | 场景词包 + 同义替换 + 间隔复习 + 水平诊断 | "背单词"、"同义替换"、"词汇测试" |
| [雅思阅读听力](.claude/skills/ielts-reading-listening/SKILL.md) | 错题诊断 + 同义替换提取 + 精听精读 | "阅读错题"、"听力错题"、"精听" |

## 安装

### 方法 1：npx skills（推荐）

```bash
npx skills add yc-nexus/daily-toolkit --skill resume-tailor -g -y
npx skills add yc-nexus/daily-toolkit --skill ielts-writing -g -y
npx skills add yc-nexus/daily-toolkit --skill ielts-speaking -g -y
npx skills add yc-nexus/daily-toolkit --skill ielts-vocab -g -y
npx skills add yc-nexus/daily-toolkit --skill ielts-reading-listening -g -y
```

### 方法 2：手动复制

```bash
cp -r .claude/skills/* ~/your-project/.claude/skills/
```

### 方法 3：Git Submodule

```bash
git submodule add https://github.com/yc-nexus/daily-toolkit.git .claude/skills/daily-toolkit
```

## 使用

在 Claude Code 对话中自然触发：

```
这是字节跳动产品经理的 JD，这是我的简历，帮我匹配优化一下
```

```
帮我批改这篇雅思大作文，目标 Band 7
```

```
生成一个 Part 2 万能故事，可以覆盖"难忘经历""学习技能""挑战"三个话题
```

## 更多技能

计划中：职场沟通、学习效率、个人财务管理。

## 许可

MIT
