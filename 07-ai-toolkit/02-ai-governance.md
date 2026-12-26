# AI Governance

AI governance answers three questions: what may AI see, what may it do, and who is accountable for the result?

Good governance is short enough to remember. If people need a meeting to find out whether they can summarize their own notes, they will work around the rules.

This chapter is a starting point for product teams. It doesn't replace your organization's security, privacy or legal policies.

---

# Decide What AI May See

Sort information before choosing a tool.

| Type | Examples | Default |
|---|---|---|
| Public | Published docs, public websites | Any approved tool |
| Internal | Roadmaps, specs, meeting notes | Company-approved tools only |
| Confidential | Customer names, contracts, pricing | Approved tools, only when the task needs it |
| Restricted | Passwords, payment data, health data | Never in a prompt |

For each approved tool, know the answers to these:

- Does the vendor train on our data?
- How long is it kept, and where?
- Who else in the company can see it?
- Which connected systems can it reach?

A connected AI tool often works with **your** permissions. If you can open a file, it may be able to as well.

---

# Decide What AI May Do

I follow one rule: **a person reviews before AI acts.** That means before it writes to a live system, and before a number it produced reaches anyone who might rely on it.

| Action | Who approves |
|---|---|
| Summarize, search, draft | No approval, but the user checks the result |
| Share with the team | The person sharing it |
| Create or change records | A person, for each change or small batch |
| Send to customers or executives | The accountable owner |
| Commit to price, scope or dates | Never delegated to AI |

A useful approval shows what will change, where and based on what evidence. "Proceed?" isn't enough to review.

---

# Keep People Accountable

"The AI said so" is never a reason.

- Whoever shares the work owns it, including its mistakes.
- Important decisions go in a [Decision Record](../04-discovery/04-decision-records.md), with a named owner.
- Say when AI did a meaningful part of the work and someone will rely on it.

---

# Treat Outside Content as Untrusted

Documents, emails and web pages can contain text written to redirect an AI tool. This is called prompt injection.

It is most dangerous when one agent can do all three of these:

1. Read private information
2. Read content from outsiders
3. Send information out

Remove at least one. For example, an agent that reads customer emails shouldn't also be able to send messages without approval.

---

# Check Before You Share

Prompts, skills and agent files look harmless because they are only text. They are also written from real work, so they pick up real details.

Before sharing one outside your team, look for:

- Customer, partner and colleague names
- Links to internal systems
- Rates, prices and formulas
- Ticket numbers and real examples
- Product code names, including those in file names

Then check three things that are easy to miss:

1. **Version history.** Deleting a line doesn't remove it from earlier versions.
2. **Meaning.** An internal process can be confidential even with every name removed.
3. **Permission.** Removing confidential details doesn't settle who owns the work.

An automated scan is a good first pass. Have a person read it too.

---

# When Something Goes Wrong

Decide this before you need it:

1. **Stop** the agent, or remove access to what was shared.
2. **Report it** to the right owner quickly, even if you aren't sure.
3. **Find the extent:** what was exposed or changed, for how long and who could see it.
4. **Fix the cause,** not only the instance.
5. **Add a test** so that it doesn't happen again.

People report problems early when doing so is safe. Make it safe.

---

# A One-Page Policy

> 1. Use approved tools for company information.
> 2. Never enter passwords or restricted data.
> 3. Check important claims against the source.
> 4. A person approves before AI changes a system or contacts anyone.
> 5. Whoever shares the work owns it.
> 6. Check for confidential details and permission before sharing outside.
> 7. Report mistakes quickly.

Review it every quarter. Tools change faster than policies do.

---

# Signs It's Working

- People know which tools they may use without asking
- Reviewers catch real problems, and don't approve everything
- Problems are reported early
- Every agent has an owner, and unused ones are retired

Previous: [Building Product Agents](01-building-product-agents.md)
