# Grill Me: Design-Tree Frontier Interview (`grill-me`)

## Use When
The user explicitly asks to be grilled (`/grill-me`, *"grill me on this plan"*, *"stress-test my idea"*) or wants an ambiguous product/architecture idea sharpened before building. (Do not run multi-round interrogations on clear everyday coding requests.)

## Process
1. **Investigate Discoverable Facts First:** Never ask the user factual questions that local files, `git`, manifests, or docs already answer. Check the codebase first; reserve every question strictly for **human product/architecture decisions**.
2. **Work the Design Tree in Frontier Rounds:**
   - Map open decisions as a tree where downstream choices depend on upstream ones.
   - The **current frontier** is every decision whose prerequisites are already settled. Ask the current frontier in one concise round (1 to 4 questions), wait for answers, then advance to the newly unblocked frontier until no assumptions remain.
3. **Zero Chit-Chat, Constrained Options & Recommended Default:**
   - Open directly with the questions (zero filler pleasantries).
   - Give 2 to 4 concrete options with trade-offs and a clear recommended default on every question:

```markdown
Q1 - <Decision Title>: <Concise context + 2-4 concrete options and trade-offs>
Recommended: <Option X and 1-sentence reason>

---

Q2 - <Decision Title>: <Concise context + 2-4 concrete options and trade-offs>
Recommended: <Option Y and 1-sentence reason>
```

4. **Interactive Tool Adaptation:** When the host provides a structured question UI (`ask_question` / `ask_user`), pass the current frontier options with `(Recommended)` on the default choice.
5. **Clean Exit:** Stop once every branch of the design tree is settled, summarize the locked decisions in bullets, and wait for user go-ahead (or hand off to `engineering/references/spec-and-plan.md` if a spec/plan was requested).
