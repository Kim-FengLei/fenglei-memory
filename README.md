# 风雷记忆 · 学而非存 🧠

> **Fenglei Memory · Learn, Don't Store**
> 风雷Agent 长期记忆方法论 —— retain / recall / reflect，学会做事，而非堆存内容

[English](#english) | [中文](#中文)

---

## 中文

### 这是什么？

一套给 AI Agent（智能体）用的**长期记忆方法论**，来自风雷令。

解决一个核心问题：**让 Agent 从协作中"学会做事"，而不是只会"存下内容"。**

核心思想借鉴自 Hindsight 项目：
**retain（保留）→ recall（召回）→ reflect（反思）→ mental models（心智模型）**

但最终目标不是存档，而是**形成可复用的判断标准、SOP 和技能包**。

### 为什么需要它？

旧的记忆模式长这样：

- 发生一件事，就记一条
- 聊过一次，就存一段
- 做过一个修复，就丢一份日志
- 时间一长：**存了很多，却没有真正"学会"**

结果就是记忆库越来越像仓库，检索越来越像捞针，明明做过，下次还得重新想。

### 四层记忆架构

| 层级 | 内容 | 去向 |
|---|---|---|
| L1 世界事实 | 用户偏好、项目规则、稳定约定 | `MEMORY.md` |
| L2 经验事实 | 某次真实行动的留痕 | 每日日志 |
| L3 观察与规律 | 从多次事实中抽出的模式 | `MEMORY.md` / 规范文档 |
| L4 技能/心智模型 | 稳定规律升格为可调用技能 | **技能包 / SOP / 清单** |

### 核心工作流

```
记事实（只记有长期价值的）→ 每轮问自己"学到了什么" → 发现重复就升格 → 技能优先于原始记录
```

升格条件（满足任意一条）：

- 同类动作重复 2 次以上
- 同类坑重复踩 2 次以上
- 忘一次就带来明显返工
- 规律横跨多个任务仍然成立

### 记忆管理五步法

```
写入（四要素规范）→ 检索（三层检索法）→ 反思（轻反思）→ 升格（技能化）→ 清理（日清周结月升格）
```

配套规范：记忆写入四要素、三层检索法、记忆生命周期、质量五标准、三套模板、四大误区，全部在 `SKILL.md` 中。

### 怎么用？

1. 把 `SKILL.md` 作为你 Agent 的技能正文（skill prompt）安装
2. 按四层架构规划你的记忆体系
3. 每次有效工作后执行一次"轻反思"（Reflect）
4. 发现重复规律 → 升格为技能 → 下次优先调用技能

### 适用对象

- 使用 AI Agent / Copilot / 自建 LLM 应用做长期项目的人
- 被"记忆越堆越多但检索越来越难"困扰的团队
- 关注 Agent Memory 架构的技术爱好者

---

## English

### What is this?

A **long-term memory methodology for AI agents**, from Fenglei.

It solves one core problem: **teaching agents to "learn how to work" from collaboration — instead of just "storing what happened".**

Inspired by the Hindsight project:

**retain → recall → reflect → mental models**

But the ultimate goal is not archiving — it's forming **reusable judgment criteria, SOPs, and skill packages**.

### Four-layer memory architecture

| Layer | Content | Destination |
|---|---|---|
| L1 World Facts | User preferences, project rules, stable conventions | `MEMORY.md` |
| L2 Experience Facts | Traces of real actions | Daily logs |
| L3 Observations | Patterns distilled from repeated facts | `MEMORY.md` / specs |
| L4 Skills / Mental Models | Stable patterns promoted to invokable skills | **Skill packages / SOPs / checklists** |

### Core workflow

```
Record facts (only long-term value) → ask "what did I learn" each round → promote on repetition → skills take priority over raw records
```

Promotion triggers (any one):

- Same action repeated 2+ times
- Same pitfall hit 2+ times
- Forgetting once causes significant rework
- The pattern holds across multiple tasks

### Memory lifecycle

```
Write (4-element rule) → Retrieve (3-layer search) → Reflect → Promote (to skill) → Clean (daily/weekly/monthly)
```

All detailed in `SKILL.md`: writing rules, retrieval methods, lifecycle management, quality standards, templates, and common pitfalls.

### How to use

1. Install `SKILL.md` as your agent's skill prompt
2. Design your memory system with the four-layer architecture
3. Do a light reflection after each substantive round of work
4. Promote recurring patterns into skills — then invoke skills first next time

### Who is it for?

- People running long-term projects with AI agents / copilots / LLM apps
- Teams struggling with "more memory but harder retrieval"
- Anyone interested in agent memory architecture

---

## License

MIT © 2026 风雷令 · Fenglei

## Star History

If this resonates with you, give it a ⭐ — it helps more people find it.
