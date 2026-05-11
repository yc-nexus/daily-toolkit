# Daily Toolkit

为日常生活和学习场景打造的 Claude Code 实用技能包。

## 已包含技能

| 技能 | 用途 | 触发词 |
|------|------|--------|
| [简历定制师](.claude/skills/resume-tailor/SKILL.md) | JD 匹配分析、简历改写、投递策略 | "改简历"、"匹配JD"、"投这个岗位" |

## 安装

### 方法 1：npx skills（推荐）

```bash
npx skills add yc-nexus/daily-toolkit --skill resume-tailor -g -y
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

## 更多技能

计划中：职场沟通、学习效率、个人财务管理。

## 许可

MIT
