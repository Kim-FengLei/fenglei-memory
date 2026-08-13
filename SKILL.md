# Hindsight: Learn, Don't Store — A Long-Term Memory Methodology for AI Agents

> 中文名：学而非存 — AI Agent 长期记忆方法论

## Positioning

This skill does NOT stuff every chat, every file, and every context into long-term memory.

It solves a more fundamental problem:
**Teaching an AI Agent to "learn how to do things" from collaboration — instead of just "storing what happened".**

In other words:

- Don't pile up more and more memories
- Refine reusable experience into sharper and sharper form
- Finally crystallize it into stable, invokable judgment standards, SOPs, and skill packages

This methodology is directly inspired by the Hindsight philosophy:
**retain / recall / reflect — but the ultimate goal is not archiving, it's forming mental models.**

---

## What This Skill Replaces (The Old Pattern)

The old pattern usually looks like this:

- Something happens → record an entry
- A conversation ends → save a transcript
- A fix is made → file a log
- Over time, information grows, but truly reusable "methods" become harder to find

The result:

- The memory base becomes a warehouse
- Retrieval becomes searching for a needle in a haystack
- You've done it before, but next time you still have to figure it out from scratch
- In the end: "stored a lot" but never really "learned"

That is NOT the long-term collaboration mode we want.

---

## Key Ideas Learned from Hindsight

### 1. Retain: Capture raw facts first — but never treat raw facts as the endpoint

Raw facts matter. They are the raw material, not the final product.

Examples:

- The user confirmed a product direction
- A deployment hit a specific pitfall
- A button on the entry page failed, ultimately traced to a JS parse error

All of these should be retained first.

### 2. Recall: Retrieval relies not only on keywords, but on structure and context

Truly useful recall is not just literal keyword search. It retrieves relevant experience by:

- User preferences
- Project stage
- Problem type
- Risk boundaries
- Historical decisions

### 3. Reflect: Reflection matters more than storage

This is where the real gap is created:
**Distill cross-scenario reusable patterns from a single event.**

Examples:

- This time it's not "a button broke", but "when multiple frontend touch points fail together, check JS syntax errors first"
- This time it's not "upload succeeded", but "never declare delivery successful before verifying all key resources"

### 4. Mental Models: The final goal is growing skills, not piling up archives

The most valuable output is not raw records, but:

- Judgment criteria
- SOPs
- Checklists
- Risk boundaries
- Reusable working methods

This is what "learn, don't store" truly means.

---

## Four-Layer Long-Term Memory Architecture

Layer 1: **World Facts** — stable background facts for long-term collaboration

- Who the user is and their collaboration preferences
- Where the project's canonical directory is
- The fixed conventions for local testing vs. cloud deployment
- Current product roadmap and stage decisions

→ Goes into `MEMORY.md`

Layer 2: **Experience Facts** — traces of real actions

- What was changed in this round
- How the problem was diagnosed
- Which version was synced where
- Which pipeline has been verified end-to-end

→ Goes into daily memory logs (`YYYY-MM-DD.md`), or dev logs / special reports when needed

Layer 3: **Observations** — patterns distilled from repeated facts

- Why a certain type of problem keeps recurring
- Which verification convention is most often misjudged
- How a certain type of requirement converges most stably

→ Goes into `MEMORY.md`'s project decisions / long-term conventions section, or a new specification doc

Layer 4: **Skills / Mental Models** — the highest-value layer

Once a pattern is stable enough and will be used repeatedly, it should no longer stay as a mere memory entry — it gets **promoted to a skill**.

→ Crystallized as: skill packages, SOPs, fixed checklists, long-term methodology documents

---

## The "Learn, Don't Store" Standard Workflow

### Step 1: Record facts — but only facts with long-term value

Not everything deserves long-term memory.

Keep these:

- Long-term user preferences
- Fixed project rules
- Important technical decisions
- Recurring problem patterns
- Experience that will definitely be reused

Don't keep these:

- Temporary error outputs
- One-off search fragments
- Expired temporary paths
- Trivial details with no reuse value

### Step 2: After each round of substantive work, ask one question

**"What did I actually learn this time?"**

Not "what did I do", but "how should I do it more reliably next time".

### Step 3: When repetition is detected, upgrade

Promote a memory to a skill when ANY of these conditions is met:

- The same type of action has been repeated 2+ times
- The same type of pitfall has been hit 2+ times
- Forgetting it once causes significant rework
- The pattern holds across multiple tasks
- It is no longer "this time's experience" but "the way forward"

### Step 4: Skills take priority over raw records

Next time you encounter a similar task, you should NOT re-read all historical conversations.

The correct order:

1. Invoke the corresponding skill first
2. Then check recent memories
3. Only then read raw logs if needed

In other words:
**Use what you've already learned first; then look up what hasn't been upgraded yet.**

---

## Fixed Execution Principles

### Principle 1: Memory is not inventory — memory is training data

If a piece of information cannot improve the quality of future judgment, it does not deserve to stay long-term.

### Principle 2: Whatever can be promoted to a skill should not stay at the log layer forever

Logs are raw ore. Skills are the refined tools.

### Principle 3: After every substantive piece of work, do a light reflection

At minimum, judge:

- Did this round produce a new pattern?
- Should this pattern go into MEMORY, or be promoted directly to a skill?
- Which type of task is it most likely to be reused in?

### Principle 4: Skills must serve "faster and more stable next time"

If a memory only proves "I've done this before", but doesn't help "I'll do it more reliably next time", its value is not high enough.

---

## How to Know This Skill Is Actually Working

You're not just "writing a document" — you're working in the Hindsight way when:

- You no longer mechanically expand long-term memory; you actively filter for value
- You can summarize scattered facts into project-level patterns
- You can upgrade recurring patterns into SOPs or skill packages
- Next time you face a similar task, you invoke the skill first instead of re-reading history from zero
- As the project advances, skills grow while long-term memory stays cleaner

That's the real meaning of:

**Not accumulating more — but getting better at doing.**

---

## Inspiration

The core ideas come from studying and absorbing the Hindsight project, including:

- The retain / recall / reflect three-stage model
- The escalation from facts → observations → mental models
- Emphasizing "learning over time" rather than just being a memory store

This skill does not copy its technical implementation. It translates the philosophy into a practical working method for AI agents collaborating with users over the long term.

---

## License

MIT
