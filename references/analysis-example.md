# Analysis Writing Reference — Brary

## Structure: The Brary Analysis Framework

```
一、课题起点        — Start with a personal observation/question
二、产品分析        — Structured competitive comparison (control variables)
三、用户调研        — Real interviews with methodology disclosure
四、问题重定义      — Reframe: the real problem is NOT what you initially thought
五、方案探索与取舍  — Show the compromise chain
六、最终方案        — Concrete design with interaction prototypes
七、反思与局限      — Honest self-critique (3-5 items minimum)
```

## The Compromise Chain Pattern

This is Brary's signature analytical move. Show how the ideal solution was progressively constrained:

```
最初的设想：
  分析聊天内容中的购物意图 → 在搜索中召回

第一步妥协：
  不分析聊天文本，但识别聊天中出现的商品链接
  → 这些是结构化数据，不涉及用户的自然语言表达

第二步妥协：
  不索引所有出现在聊天中的商品卡片，只索引用户明确点击过的
  → 点击是一个确定的意图信号

第三步妥协：
  索引数据存在端侧（手机本地），不上传服务器
  → 与微信现有的聊天记录搜索机制类似
```

Each step: state what you gave up, state what you preserved, explain why the tradeoff is worth it.

## Opening Pattern

Always start with a personal, honest observation:

> 在开始这个课题之前，我先问了自己一个问题：我上一次在微信搜一搜里搜商品是什么时候？
> 答案是——我想不起来。

This grounds the analysis in reality, not theory.

## Self-Critique Patterns

Name your biases explicitly:

- "我可能高估了中老年用户场景的重要性...我需要警惕这种 proximity bias"
- "两个方案尚未经过用户原型验证。'逻辑自洽'和'用户真的会用'之间可能隔着很远的距离"
- "隐私边界的判断基于我个人的感受，缺乏系统验证"

## Decision Tables

Use tables to make tradeoffs explicit:

| 设计决策 | 原因 |
|---------|------|
| 只索引用户明确点击过的商品卡片 | 点击是确定的意图信号，用户能理解因果关系 |
| 不分析聊天文本内容 | 自然语言聊天是用户的私密对话 |
| 数据存储在端侧 | 不上传服务器，与现有机制一致 |

## The "能做 vs 该做" Principle

> 知道什么不应该做，可能和知道什么应该做一样重要。

Always include a section on what you explored and deliberately rejected, with reasons.
