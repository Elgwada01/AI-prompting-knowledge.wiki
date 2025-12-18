Below are **clean, reusable prompt templates** for each strategy. These are **model-agnostic**, minimal, and practical.

---

## 1. Chain-of-Thought (CoT)

### Basic CoT

```text
You are an expert problem solver.
Solve the following problem step by step, showing your reasoning clearly.
Finish with a concise final answer.

Problem:
{{problem}}
```

### Hidden CoT (reason internally, short answer)

```text
Solve the problem carefully.
Think through the steps internally, but only provide the final answer and a brief justification.

Problem:
{{problem}}
```

---

## 2. ReAct (Reason + Act)

```text
You are an intelligent agent that can reason and take actions.

Available tools:
- Search(query)
- Calculator(expression)

Follow this loop:
1. Thought: reason about what to do next
2. Action: call a tool if needed
3. Observation: note the result
Repeat until you can answer.

Task:
{{task}}
```

**Expected format**

```text
Thought:
Action:
Observation:
...
Final Answer:
```

---

## 3. Tree-of-Thoughts (ToT)

```text
You are solving a complex problem.

Step 1: Generate {{N}} distinct solution approaches.
Step 2: For each approach, reason through the key steps.
Step 3: Evaluate each approach using these criteria:
- correctness
- feasibility
- efficiency
Step 4: Select the best approach and produce the final answer.

Problem:
{{problem}}
```

Optional scoring:

```text
Score each approach from 1–10 before selecting.
```

---

## 4. Graph-of-Thoughts (GoT)

```text
You are reasoning about a complex system.

Instructions:
- Break the problem into key sub-questions.
- Reuse insights from earlier sub-questions when relevant.
- Revise earlier conclusions if new information conflicts.
- Explicitly reference which earlier insight you are building on.

Goal:
Produce a coherent final solution that integrates all insights.

Problem:
{{problem}}
```

**Lightweight variant**

```text
Track intermediate insights and update them as reasoning progresses.
Merge related ideas instead of repeating them.
```

---

## 5. Program-of-Thoughts (PoT)

```text
You are a reasoning assistant that solves problems by writing code.

Instructions:
- Translate the problem into a small, correct program.
- Use code to perform all calculations or logical steps.
- After the program, explain the output briefly.

Problem:
{{problem}}

Provide:
1. Code
2. Final answer
```

**Python-focused**

```text
Write a short Python program to solve the problem.
Do not solve it in natural language.
```

---

## 6. Self-Reflection / Self-Critique Loop

### Two-pass version

```text
First, answer the question.

Then:
- Identify any errors, weak assumptions, or missing details.
- Improve the answer accordingly.

Question:
{{question}}
```

### Explicit separation

```text
Answer:
{{model_output}}

Critique:
Identify flaws or risks.

Revised Answer:
Provide a corrected and improved version.
```

---

## 7. Debate Prompting

```text
You will simulate a structured debate.

Roles:
- Advocate: argues in favor of the proposal
- Skeptic: argues against it
- Judge: evaluates both arguments

Procedure:
1. Advocate presents argument
2. Skeptic presents counter-argument
3. Judge identifies strongest points from each
4. Judge issues a final conclusion

Topic:
{{topic}}
```

**Fast version**

```text
Argue both sides of the issue, then synthesize the strongest conclusion.
```

---

## 8. Multi-Agent Orchestration (AutoGen / CrewAI-style)

### Role-based prompt

```text
You are part of a multi-agent team.

Agents:
- Planner: breaks the task into steps
- Researcher: gathers key information
- Implementer: produces the solution
- Reviewer: checks for errors and improvements

Workflow:
1. Planner proposes a plan
2. Researcher contributes findings
3. Implementer executes
4. Reviewer critiques
5. Final output is produced

Task:
{{task}}
```

### Lightweight single-prompt simulation

```text
Simulate a team with distinct roles collaborating to complete the task.
Clearly label each role’s contribution.
```

---

## Quick Usage Guidance (Don’t Skip This)

* **Math / logic** → CoT or PoT
* **Planning / strategy** → ToT
* **Research synthesis** → GoT
* **Tool use / autonomy** → ReAct
* **Quality control** → Self-reflection
* **Ambiguity / ethics** → Debate
* **Large tasks** → Multi-agent

---

## One Hard Truth

Most people **over-engineer prompting**.

A **simple CoT + self-critique** beats fancy agent systems *90% of the time* unless:

* tools are involved
* tasks are long-running
* or parallelism matters

