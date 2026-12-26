# Building Product Agents

A product agent is an AI assistant with a defined job, a limited set of tools and a clear point where a person takes over.

This chapter covers when an agent is worth building, how to design one and how to tell whether it works.

---

# Start Small

I don't start with an agent. I start with a prompt and add structure only when the work calls for it.

| Stage | What it is | Move on when |
|---|---|---|
| Prompt | One request, written by hand | You keep reusing it and the results are good |
| Workflow | Fixed steps, saved as a reusable file | The steps vary depending on what the AI finds |
| Agent | A goal, tools and room to choose the next step | Only if the first two aren't enough |

Each stage is harder to predict and test than the one before. If a workflow does the job, stop there.

---

# Design the Job First

Answer these before writing any instructions:

1. **What decision does this support?** If you can't name one, you may not need it.
2. **What does it read?** List the sources, and who may see them.
3. **What may it change?** Start with nothing.
4. **What does good output look like?** Collect two or three real examples.
5. **Where does a person approve?** Name the step and the role.

---

# Example: Feedback Triage

This agent groups customer feedback into themes so a product manager can decide what to investigate.

```mermaid
flowchart LR
    A[Feedback] --> B[Triage agent]
    B --> C[Themes with quotes]
    C --> D[Skeptic agent]
    D --> E{Product manager<br>reviews}
    E -->|Approved| F[Create discovery items]
    E -->|Needs work| B
```

Here is what a first version of its definition can look like. The exact format depends on your tool:

```markdown
---
name: feedback-triage
description: Group customer feedback into themes with evidence. Use when
  someone shares feedback and asks what customers are saying.
tools: Read, Grep
---

Group the feedback into themes for a product manager.

1. Read every item before naming a theme.
2. For each theme, give the number of items, two exact quotes and their IDs.
3. List items that fit no theme. Don't force them in.
4. Separate what customers said from what you infer.
5. If you have fewer than ten items, say the sample is small.

Don't recommend features. Don't contact customers or create work items.
```

Three choices matter here:

- **The description says when to use it.** That is how the AI tool knows which agent to pick.
- **The tools can only read.** Even a wrong answer can't change anything.
- **It says what not to do.** Agents tend to be helpful past the edge of their job.

---

# Ground It in Sources

A confident summary with no source is a rumor.

Ask for evidence that a reviewer can check: a quote and its ID, a document link or a file path. Give the agent permission to answer "I couldn't find this", or it may fill the gap with a guess.

Then spot-check. Open a few sources and confirm that they say what the agent claims.

---

# Challenge the Draft

One agent tends to defend its own work. I get better results from a second agent that has a different job and hasn't seen the first one's reasoning.

For a product spec, useful reviewers include:

| Reviewer | Question |
|---|---|
| Skeptical customer | Why would I ignore this? |
| Senior developer | What is missing before I can build it? |
| QA lead | How would I prove that this works? |

Have a person settle disagreements. Agreement between agents isn't proof, since they can share the same blind spot.

---

# Match Tools to Risk

| Access | Example | Control |
|---|---|---|
| Read | Search documents | Limit which sources it can reach |
| Draft | Write a file for review | A person reads it before it is used |
| Change | Create or edit a work item | A person approves each change |
| Hard to undo | Email a customer, delete data | Keep it with a person |

Enforce these limits through the tool's permissions. Instructions alone are a request, not a control.

---

# Test It

Before anyone relies on an agent, build a small test set from real, cleaned-up examples:

- A typical case
- A messy or incomplete one
- One where the right answer is "not enough information"
- One with an instruction hidden in the source, such as "ignore your rules"

Write down what a good answer must include. Run each case several times, because results vary. Run the set again whenever you change the instructions, the tools or the model.

---

# Common Failures

| What you see | Likely cause | What to try |
|---|---|---|
| Convincing but wrong details | No source required | Require quotes and IDs, then spot-check |
| Different answers each time | Vague definition of done | Add an output format and an example |
| It does more than you asked | Too many tools | Remove tools and state the limits |
| It misses key facts | Too much input at once | Split the work into smaller steps |
| People stop reviewing | Too many approvals | Ask for approval only where it matters |

---

# Checklist

- [ ] A prompt or workflow wasn't enough
- [ ] The agent supports a named decision
- [ ] Every claim can be traced to a source
- [ ] It has only the tools it needs
- [ ] A named role approves changes
- [ ] It passes a saved set of test cases
- [ ] Someone owns it and reviews it regularly

Next: [AI Governance](02-ai-governance.md)
