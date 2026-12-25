# Brand Concept Coach · 品牌策略顾问

一个中文 Codex Skill。用一场一次只问一个问题的访谈，帮你找到品牌在同类品牌中的位置，选出一个能指导实际决策的核心概念，再写出一句品牌主张和一段品牌故事。

## 安装

在有仓库读取权限的 Codex 中发送

```text
请用 $skill-installer 安装 https://github.com/jingyibi93/brand-concept-coach/tree/main/skills/brand-concept-coach
```

也可以将 [skills/brand-concept-coach](skills/brand-concept-coach) 整个目录复制到 `~/.codex/skills/` 下。确认 `~/.codex/skills/brand-concept-coach/SKILL.md` 存在后，重启 Codex。

## 开始练习

**有品牌资料**　附上公司介绍、品牌手册或访谈记录，发送

```text
$brand-concept-coach 请从我这次提供的资料开始，只问还缺的信息。
```

**想直接聊**　新建对话，发送

```text
$brand-concept-coach 开始一次新的品牌概念提炼练习，直接访谈，每次只问我一个问题。
```

独立测试时，请先移除资料中已经确定的概念和口号。切换品牌时，建议新开对话。

## 访谈过程

1. **画定位图**　先确定四象限的两条轴，再逐个放入参照品牌和自己的品牌，选出两家最接近的品牌。
2. **核实差异**　对照同行的公开表达和自己的真实做法，确认品牌愿意兑现的承诺。
3. **找出品牌精神**　说清团队为什么坚持这么做，以及希望人们的生活发生什么变化。
4. **挑选概念**　比较五个候选词，用同一个产品问题检验两个词会带来哪些不同选择。你也可以提出自己的词。
5. **写主张与故事**　选定概念并说明理由后，围绕品牌的整体愿景和精神，写出一句主张和一段故事。

## 复测

[复测说明与方法参考](evals/README.md) 和 [20 个模拟用例](evals/evals.json) 供维护时使用。日常安装只需要 Skill 目录。
