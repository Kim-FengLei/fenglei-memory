# Fenglei Memory · Learn, Don't Store
**风雷记忆 · 学而非存**

> A long-term memory methodology for AI Agents — it teaches agents to **learn from collaboration**, instead of just **storing content**.
> 风雷Agent 长期记忆方法论 —— 让 Agent 从协作中"学会做事"，而不是只"存下内容"

---

## 1. What This Skill Does
**技能定位**

This skill does **not** stuff every chat, every file, and every context into long-term memory.

The problem it solves is more fundamental:
**Enable Fenglei Agent to "learn how to do things" from every collaboration, instead of just "storing content".**

In other words:

- Not: piling up more and more memories
- But: distilling reusable experience into sharper and sharper forms
- Until stable, callable judgment standards, operating procedures, and skill packs emerge

The core idea draws from Hindsight:
**retain / recall / reflect — but the final goal is not archiving; it is forming mental models.**

> 这套技能不是把所有聊天、所有文件、所有上下文一股脑塞进长期记忆，而是让风雷Agent 从一次次协作里"学会做事"，把可复用的经验越炼越精，最后沉淀成稳定可调用的判断标准、操作流程和技能包。

---

## 2. The Old Pattern This Skill Replaces
**这套技能要替代的旧模式**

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

## 3. Key Ideas Learned from Hindsight
**从 Hindsight 学到的关键思想**

### 3.1 Retain — Keep raw facts first, but don't treat them as the end
**先保留原始事实，但不把原始事实当终点**

Raw facts must be recorded, but they are raw material, not the final output.

For example:

- The leader confirmed a product direction
- A deployment hit a pitfall
- A button on an entry page failed, eventually traced to a JS parsing error

All of these should be retained first.

> 原始事实要记，但它只是原料，不是最终成果。掌门确认了某个产品方向、某次部署踩中了某个坑、某个入口按钮失灵最终定位到 JS 解析错误——这些都应该先保留。

### 3.2 Recall — Retrieval relies on structure and context, not just keywords
**召回不能只靠关键词，还要靠结构和上下文**

Useful recall is not just searching literal words; it searches by:

- User preferences
- Project stage
- Problem type
- Risk boundaries
- Historical decisions

...to pull out the relevant experience.

> 真正有用的召回，不是只搜字面词，而是按用户偏好、项目阶段、问题类型、风险边界、历史决策，去把相关经验调出来。

### 3.3 Reflect — Reflection matters more than storage
**反思比存储更重要**

This is where the real gap is created:
**Extract cross-scenario reusable patterns from a single event.**

For example:

- This time it is not "a button broke", but "when multiple touchpoints fail at once on the frontend, check JS syntax errors first"
- This time it is not "the upload succeeded", but "before verifying key resources, you cannot judge delivery as successful"

> 真正拉开差距的是这一步：从一次事件里提炼出可跨场景复用的规律。比如"前端多个点触一起失灵时，优先排查 JS 语法错误"、"未核对关键资源前，不能判断交付成功"。

### 3.4 Mental Model — Eventually grow into skills, not pile into archives
**最后要长成技能，而不是堆成档案**

The most valuable things are not raw records, but:

- Judgment criteria
- SOPs
- Checklists
- Risk boundaries
- Reusable working methods

This is what "Learn, Don't Store" really means.

> 最有价值的不是原始记录，而是判断准则、SOP、检查清单、风险边界、可复用工作法。这才叫"学而非存"。

---

## 4. The Four Layers of Long-Term Memory
**长期记忆分层**

Long-term memory is fixed into four layers:

### Layer 1: World Facts
**第 1 层：世界事实**

Relatively stable background facts of the long-term collaboration.

Examples:

- Who the leader is, what collaboration style is preferred
- Where the official project directory is
- What the fixed conventions are for local testing and cloud deployment
- What the current product direction and stage decisions are

→ Goes into `MEMORY.md`

> 相对稳定，是长期合作的背景事实：掌门是谁、偏好什么协作方式、项目正式目录在哪里、本地测试与云端部署的固定口径、当前产品路线和阶段决策。→ 进入 MEMORY.md

### Layer 2: Experience Facts
**第 2 层：经验事实**

Traces of a real action.

Examples:

- What was changed in this round
- How a problem was located
- Which version has been synced where
- Which pipeline has been verified working

→ Goes into the daily memory log `YYYY-MM-DD.md`, or into development logs / special reports when necessary

> 某次真实行动的留痕：这轮改了什么、问题怎么定位的、哪个版本已同步到哪里、哪条链路已跑通。→ 进入当日记忆日志 YYYY-MM-DD.md，必要时进入开发日志或专项报告

### Layer 3: Observations
**第 3 层：观察与规律**

Patterns extracted from repeated facts.

Examples:

- Why a certain type of problem keeps recurring
- Where a certain testing convention is most likely to misjudge
- How a certain type of requirement converges most reliably

→ Goes into project decisions / long-term conventions in `MEMORY.md`, or into new specification documents

> 从多次事实中抽出来的模式：某类问题为什么总重复出现、某种测试口径最容易误判在哪、某类需求怎么收敛最稳。→ 进入 MEMORY.md 的项目决策 / 长期约定部分，或新的规范文档

### Layer 4: Skills / Mental Models
**第 4 层：技能与心智模型**

The highest-value layer.

When a pattern is stable enough and will be used repeatedly, it should no longer be saved as memory only — it should be promoted into a skill.

→ Condensed into: skill packs, SOPs, fixed checklists, long-term methodology documents

> 最高价值层。当某类规律已经足够稳定且会反复使用时，不再只当记忆保存，直接升格为技能。→ 沉淀成技能包、SOP、固定清单、长期方法论文档

---

## 5. Memory Writing Rules
**记忆的写入规范**

### When to Write
**什么时候写**

Must write memory when:

- After completing a round of effective work
- After hitting a pitfall and finding the solution
- After making a decision that affects the future
- After discovering a recurring pattern
- After the leader explicitly confirms a convention or preference

> 以下时刻必须写记忆：完成一轮有效工作之后、踩到一个坑并找到解法之后、做出影响后续的决策之后、发现重复出现的规律之后、掌门明确确认了某个口径或偏好之后。

### What to Write — Four Elements
**写什么（四要素）**

Every effective memory entry contains at least four elements:

| Element | Meaning | Example |
|---|---|---|
| **Time** | When it happened | 2026-08-13 |
| **Context** | In what task / environment | Cloud deployment stage |
| **Conclusion** | What the fact is, how it was solved | Used `nohup` in background to avoid the process being killed |
| **Next Step** | How to reuse / what to watch later | All long-running processes must be started in background |

> 每条有效记忆至少包含四要素：时间（什么时候发生的）、场景（在什么任务/环境下）、结论（事实是什么、怎么解决的）、下一步（以后怎么复用/注意什么）。

### What NOT to Write
**不写什么**

- Temporary error outputs (unless they carry pattern value)
- One-off search fragments
- Expired temporary paths
- Trivial details with no reuse value

> 临时错误输出（除非有规律价值）、一次性搜索碎片、已失效的临时路径、没有复用价值的细枝末节——不写。

---

## 6. Memory Retrieval Techniques
**记忆的检索技巧**

### Three-Layer Retrieval (in order)
**三层检索法（按顺序）**

```
Layer 1: Call the corresponding skill first (if any)
Layer 2: Then search recent memory (MEMORY.md / logs)
Layer 3: Only at last, read raw logs / historical conversations
```

The order must not be reversed. Skills are refined weapons; raw records are the last resort.

> 第 1 层先调用对应技能（如果有）；第 2 层再检索最近记忆（MEMORY.md / 日志）；第 3 层最后才补读原始日志/历史对话。顺序不可颠倒——技能是提炼过的兵器，原始记录是最后的底牌。

### Retrieval Dimensions
**检索维度**

Don't just search literal keywords. Combine dimensions:

- **User preferences** (how the leader demanded it)
- **Project stage** (what is being done, how far along)
- **Problem type** (deployment? frontend? data? permissions?)
- **Risk boundaries** (what not to touch, what must be confirmed)
- **Historical decisions** (why it was decided this way before)

> 不要只搜字面关键词，按用户偏好、项目阶段、问题类型、风险边界、历史决策组合检索。

### When Retrieval Fails
**检索失败时**

- Search again with synonyms, or from another angle
- Expand scope: daily log → weekly log → special report
- Still not found → the memory was poorly recorded; add a "retrieval blind spot" observation

> 换同义词、换角度再搜一次；扩大范围：从当日日志 → 周日志 → 专项报告；仍找不到 → 说明当时没记好，补记一条"检索盲区"观察。

---

## 7. Memory Lifecycle Management
**记忆的生命周期管理**

Memory is not "written once, permanent". It has a full lifecycle:

```
Write → Retrieve → Reflect → Promote → Clean
写入 → 检索 → 反思 → 升格 → 清理
```

### Five Stages
**五阶段**

1. **Write**: record per the four-element rules
2. **Retrieve**: correctly recalled in later tasks
3. **Reflect**: distill stable patterns after multiple uses
4. **Promote**: stable pattern → upgrade to skill / SOP
5. **Clean**: expired, merged, or skill-covered → archive or delete

> 写入：按四要素规范记录。检索：在后续任务中被正确召回。反思：多轮使用后提炼出稳定规律。升格：规律稳定 → 升级为技能/SOP。清理：失效的、被合并的、被技能覆盖的 → 归档或删除。

### Review Cadence
**复盘节奏**

- **Daily**: at day end, scan today's log, mark items that can be promoted
- **Weekly**: summarize observation-type memories, merge duplicates
- **Monthly**: formally promote stable patterns into skill packs

> 日清：当天结束，扫一遍当日日志，标记可升格项。周结：每周归纳观察类记忆，合并重复项。月升格：每月把稳定规律正式升格为技能包。

### Cleanup Rules
**清理规则**

- Raw records fully covered by skills → archive, out of daily retrieval
- Entries expressing the same pattern repeatedly → merge into one, keep the most refined version
- Expired temporary info (stale paths, abandoned decisions) → delete or mark invalid
- Low-frequency but important background facts → keep but move to the cold layer

> 已被技能完全覆盖的原始记录 → 归档，不再参与日常检索；重复表达同一规律的条目 → 合并成一条，保留最精炼版；已失效的临时信息 → 删除或标记失效；低频但重要的背景事实 → 保留但移到冷层。

---

## 8. Memory Quality Evaluation
**记忆质量评估**

Before writing a memory, self-check with five criteria:

| Criterion | Question | Failing sign |
|---|---|---|
| **Reusable** | Will it be needed again? | One-off info |
| **Has conclusion** | Is there a clear conclusion / solution? | Only describes the phenomenon |
| **Has boundaries** | Are applicable conditions and risks stated? | Mindless "always do this" |
| **Retrievable** | Can it be found later? | No context, no keywords |
| **Timely** | Is time / version marked? | Old and new info mixed together |

All five pass → worth writing. Any one fails → complete it first, or don't write.

> 写一条记忆前，用五条标准自检：可复用（以后还会用到吗？）、有结论（有明确的结论/解法吗？）、有边界（说清适用条件和风险了吗？）、可检索（以后能搜到吗？）、有时效（标注时间/版本了吗？）。五条全过 → 值得写入；任何一条不过 → 先补全再写，或者不写。

---

## 9. Common Memory Templates
**常用记忆模板**

### Template 1: Experience Fact
**模板一：经验事实**

```
[Date] YYYY-MM-DD
[Context] Task / environment description
[What happened] Objective facts
[Conclusion / Solution] How it was solved
[Next step] How to reuse later
```

### Template 2: Observation Pattern
**模板二：观察规律**

```
[Pattern] One sentence that states the pattern
[Evidence] At least two occurrences
[Applicable boundary] When it holds, when it doesn't
[Promotion suggestion] Whether it has reached skill level
```

### Template 3: Skill Promotion
**模板三：技能升格**

```
[Skill name] Concise and callable
[Trigger scenario] When to call it
[Execution steps] SOP-ized, followable
[Completion criteria] What counts as done
[Risk boundaries] What not to do
```

> 模板一：经验事实（日期/场景/发生了什么/结论解法/下一步）。模板二：观察规律（规律/证据/适用边界/升格建议）。模板三：技能升格（技能名/触发场景/执行步骤/完成标准/风险边界）。

---

## 10. Common Memory Mistakes
**常见记忆误区**

### Mistake 1: Record everything
**误区一：什么都记**

Thinking more records = better memory. Result: memory bloat, slow retrieval, useful info drowned.

**Fix**: only record facts with long-term value; pass the five quality criteria first.

> 以为记得多就是记得好，结果是记忆库膨胀、检索变慢、真正有用的被淹没。纠正：只记有长期价值的事实，先过五条质量标准。

### Mistake 2: Record but never act
**误区二：只记不做**

Record and stop — never review, never promote. Memory stays loose logs forever.

**Fix**: follow the daily / weekly / monthly cadence to push memory into skills.

> 记完就完，从不复盘、从不升格，记忆永远是散装日志。纠正：按日清/周结/月升格节奏，把记忆推向技能。

### Mistake 3: Record but never retrieve
**误区三：记完不检索**

Never query what was written; next time starts from zero again; memory is a decoration.

**Fix**: check skills and memory first when a task comes; make retrieval a default action.

> 写了从来不查，下次还是从零开始，记忆形同虚设。纠正：遇到任务先查技能和记忆，把检索变成默认动作。

### Mistake 4: Keep everything forever
**误区四：永久保存**

Thinking deleting memory is a loss. In fact, expired memory only interferes with judgment.

**Fix**: clean when needed, archive when needed, keep the memory lean.

> 以为删除记忆就是损失，其实失效记忆只会干扰判断。纠正：该清理就清理，该归档就归档，保持记忆库精炼。

---

## 11. Standing Principles for Fenglei Agent
**风雷Agent 后续的固定执行原则**

### Principle 1: Memory is not inventory; memory is training data
**原则 1：记忆不是库存，记忆是训练数据**

If a piece of information cannot improve future judgment, it does not deserve long-term retention.

> 如果一条信息不能提升后续判断质量，那它就不配长期留下。

### Principle 2: What can be promoted into a skill should not stay at log level
**原则 2：能升格成技能的，不长期停留在日志层**

Logs are raw ore; skills are the refined weapons.

> 日志是原矿，技能才是提炼后的兵器。

### Principle 3: After every substantive work, do a light reflection
**原则 3：每次完成 substantive work，都要做一次轻反思**

At minimum, judge:

- Did this round form a new pattern?
- Should this pattern go into MEMORY, or be promoted into a skill directly?
- In which type of task will it most likely be reused?

> 每次完成有效工作后，至少判断：这次有没有形成新规律、这条规律是写进 MEMORY 还是直接升成技能、它以后最可能在哪类任务复用。

### Principle 4: Skills should serve "faster and steadier next time"
**原则 4：技能应服务于"下一次更快更稳"**

If a memory only proves "I did it", but does not help "I will do it more steadily next time", its value is not high enough.

> 如果一个记忆只能证明"我做过"，但不能帮助"我下次更稳地做"，那它的价值就不够高。

---

## 12. How to Know This Skill Has Truly Taken Effect
**什么时候说明这套技能已经真正生效**

The following points mean it is not just "a document written", but truly working in the "learn, don't store" way:

- No longer mechanically expanding long-term memory; proactively filtering value
- Can summarize scattered facts into project patterns
- Can upgrade recurring patterns into SOPs or skill packs
- Next time doing similar tasks, calls skills first instead of re-reading history from zero
- As the project advances, skills grow, while long-term memory becomes clearer

This is:
**Not storing more and more — but doing better and better.**
**不是越存越多，而是越做越会。**

---

## 13. Inspiration
**灵感来源**

The core ideas of this skill come from learning and absorbing the Hindsight project:

- The retain / recall / reflect three-stage pattern
- The upgrade path from facts → observations → mental models
- Emphasizing "learning over time" rather than just being a memory store

We did not copy its technical implementation; we translated it into a working methodology suited to Fenglei Memory and Fenglei Agent's long-term collaboration.

> 本技能的核心思想来自对 Hindsight 项目的学习与吸收：retain/recall/reflect 三段式、从 facts 到 observations 再到 mental models 的升维思路、强调 learning over time。我们没有照搬它的技术实现，而是把它翻译成适合风雷记忆、适合风雷Agent 长期协作的工作方法。

---

## License

MIT
