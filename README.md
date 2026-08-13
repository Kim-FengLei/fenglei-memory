![Fenglei Memory Banner](banner.png)

# Fenglei Memory · Learn, Don't Store

**风雷记忆 · 学而非存**

[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/Kim-FengLei/fenglei-memory.svg)](https://github.com/Kim-FengLei/fenglei-memory)

> A long-term memory methodology for AI Agents — it teaches agents to **learn from collaboration**, instead of just **storing content**.
>
> 风雷Agent 长期记忆方法论 —— 让 Agent 从协作中"学会做事"，而不是只"存下内容"。

---

## <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="#6C5CE7" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M13 2 L3 14 h7 l-1 8 10-12 h-7z"/></svg> What Is It

**是什么**

This skill does **not** stuff every chat, every file, and every context into long-term memory.

The problem it solves is more fundamental:
**Enable agents to "learn how to do things" from every collaboration, instead of just "storing content".**

- Not: piling up more and more memories
- But: distilling reusable experience into sharper and sharper forms
- Until stable, callable judgment standards, operating procedures, and skill packs emerge

The core idea draws from Hindsight:
**retain / recall / reflect — but the final goal is not archiving; it is forming mental models.**

> 这套技能不是把所有内容一股脑塞进长期记忆，而是让 Agent 从一次次协作里"学会做事"，把可复用的经验越炼越精，最后沉淀成稳定可调用的判断标准、操作流程和技能包。

---

## <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="#6C5CE7" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 3h18v18H3z"/><path d="M8 8h8M8 12h8M8 16h5"/></svg> Why It Matters

**为什么需要它**

The old pattern usually looks like this:

- One event happens → record one entry
- One conversation ends → save one snippet
- One fix is done → drop one log
- Over time, information grows, but the truly reusable "methods" get harder and harder to find

The result:

- Memory becomes a warehouse
- Retrieval becomes fishing with a needle
- You have done it before, yet you still have to rethink from scratch
- In the end: "stored a lot", but never really "learned"

That is not the long-term collaboration Fenglei Memory wants.

> 旧模式：发生一件事就记一条、聊过一次就存一段、做过一个修复就丢一份日志。时间一长，记忆库越来越像仓库，检索越来越像捞针——存了很多，却没有真正学会。

---

## <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="#6C5CE7" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 2 L2 7 l10 5 10-5-10-5z"/><path d="M2 17l10 5 10-5"/><path d="M2 12l10 5 10-5"/></svg> The Four Layers of Long-Term Memory

**长期记忆分层**

| Layer | Content | Destination |
|---|---|---|
| **L1 World Facts** | Stable background: leader, conventions, project direction | `MEMORY.md` |
| **L2 Experience Facts** | Traces of a real action: what changed, how it was located | Daily log `YYYY-MM-DD.md` |
| **L3 Observations** | Patterns distilled from repeated facts | `MEMORY.md` / specification docs |
| **L4 Skills / Mental Models** | Stable patterns promoted into callable skills | Skill packs / SOPs / checklists |

The higher the layer, the closer to "learned". The goal is to keep pushing facts upward.

> 层级越高，离"学会"越近。世界事实是背景，经验事实是留痕，观察规律是从重复中抽出的模式，技能与心智模型是最高价值层——目标就是不断把事实向上推。

---

## <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="#6C5CE7" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 2 L11 13"/><path d="M22 2 L15 22 L11 13 L2 9z"/></svg> Core Workflow

**核心工作流**

```
Record facts (only long-term value)
  → ask "what did I learn" each round
  → promote on repetition
  → skills take priority over raw records
```

Promotion triggers (any one):

- Same action repeated 2+ times
- Same pitfall hit 2+ times
- Forgetting once causes significant rework
- The pattern holds across multiple tasks

> 记事实（只记有长期价值的）→ 每轮问自己"学到了什么" → 发现重复就升格 → 技能优先于原始记录。升格条件：同类动作重复 2 次以上、同类坑重复踩 2 次以上、忘一次就带来明显返工、规律跨任务仍然成立。

---

## <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="#6C5CE7" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M23 4v6h-6"/><path d="M1 20v-6h6"/><path d="M3.5 9a9 9 0 0 1 14.9-3.4L23 10"/><path d="M1 14l4.6 4.4A9 9 0 0 0 20.5 15"/></svg> Memory Lifecycle

**记忆生命周期**

Memory is not "written once, permanent". It has a full lifecycle:

```
Write → Retrieve → Reflect → Promote → Clean
写入 → 检索 → 反思 → 升格 → 清理
```

Review cadence:

- **Daily**: scan today's log, mark items that can be promoted
- **Weekly**: summarize observation-type memories, merge duplicates
- **Monthly**: formally promote stable patterns into skill packs

> 记忆不是"一次写入、永久保存"，它有完整的生命周期。复盘节奏：日清（标记可升格项）、周结（归纳合并）、月升格（正式沉淀为技能包）。

---

## <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="#6C5CE7" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4.5 16.5c-1.5 1.26-2 5-2 5s3.74-.5 5-2c.71-.84.7-2.13-.09-2.91a2.18 2.18 0 0 0-2.91-.09z"/><path d="M12 15l-3-3a22 22 0 0 1 2-3.95A12.88 12.88 0 0 1 22 2c0 2.72-.78 7.5-6 11a22.35 22.35 0 0 1-4 2z"/><path d="M9 12H4s.55-3.03 2-4c1.62-1.08 5 0 5 0"/><path d="M12 15v5s3.03-.55 4-2c1.08-1.62 0-5 0-5"/></svg> Quick Start

**怎么用**

1. Install `SKILL.md` as your agent's skill prompt
2. Design your memory system with the four-layer architecture
3. Do a light reflection after each substantive round of work
4. Promote recurring patterns into skills — then invoke skills first next time

All supporting rules are in `SKILL.md`: writing rules, three-layer retrieval, lifecycle management, five quality criteria, templates, and common pitfalls.

> 把 SKILL.md 作为 Agent 的技能正文安装 → 按四层架构规划记忆体系 → 每次有效工作后做一次轻反思 → 发现重复规律就升格为技能，下次优先调用。配套规范全部在 SKILL.md 中。

---

## <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="#6C5CE7" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg> License

MIT © 2026 Fenglei · 风雷益

---

## Contact

Technical exchange: **kimsunjian@vip.qq.com**

> 技术交流：kimsunjian@vip.qq.com
