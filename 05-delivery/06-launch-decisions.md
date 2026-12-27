# Launch Decisions

A launch decision answers one question: should we put this in front of these customers, on this date, knowing what we know?

[Release Planning](04-release-planning.md) covers the preparation. This chapter covers the decision itself: who makes it, what it's based on and how to handle a risk nobody wants to hear about.

---

# Agree What "Launch" Means

People can argue about a launch date for weeks before noticing that they mean different events.

Write down which one you're deciding:

| Stage | Who gets it | What you're promising |
|---|---|---|
| Internal use | Employees | Nothing. Expect problems |
| Pilot | A few customers who agreed to help | Close support and quick answers |
| Limited release | A defined group | It works for this group's needs |
| General release | Anyone who qualifies | It works, and we can support it |

Each stage needs its own decision. Approval for a pilot isn't approval for general release.

---

# Set the Criteria Before the Date Gets Close

Criteria written in the final week tend to describe whatever is already finished.

Agree on them when work enters delivery, while nobody is defending a date. Good criteria are:

- **Few.** Five to eight that would really stop the launch.
- **Checkable.** Two people looking at the same evidence would reach the same answer.
- **Owned.** One named person confirms each one.
- **Tied to a stage.** A pilot needs less than a general release.

| Weak | Better |
|---|---|
| Quality is good | No open defects that lose data, block a core task or charge the wrong amount |
| Support is ready | Support has handled five practice cases without help from Engineering |
| Refunds work | Ten test refunds went through, and the bank, the receipt and the sales report all agree |
| We can roll back | We rolled back in a test environment within the agreed time |

If a criterion changes later, record who changed it and why. Changing one is sometimes right. Changing one quietly never is.

---

# Name One Decision Maker

| Role | Responsibility |
|---|---|
| Decision maker | Makes the call and accepts the remaining risk |
| Product | Recommends, and explains the effect on customers and the business |
| Engineering and QA | State what works, what doesn't and how sure they are |
| Support, Sales and Operations | State whether they can handle what comes next |

The people giving evidence should never have to guess whether they are also making the decision.

If the team can't name the decision maker, settle that before discussing the date.

---

# Raise a Risk So It Can Be Acted On

"I'm worried about the date" is easy to agree with and easy to forget. A useful warning gives the decision maker something to decide.

Include five things:

1. **What could happen,** and to which customers
2. **What we know,** separate from what we suspect
3. **When it becomes too late** to choose differently
4. **The options,** including going ahead
5. **What you recommend**

> **Risk:** Some clinics may see appointment times in the wrong time zone.<br>
> **Known:** 3 of 20 test clinics did. We don't know why yet.<br>
> **Decide by:** Thursday, before the announcement goes out.<br>
> **Options:** Launch as planned, delay a week, or launch to 20 clinics and check each one by hand.<br>
> **Recommendation:** Launch to 20 clinics.

Send it to the decision maker directly, in writing, and ask for a reply. A risk mentioned in a meeting hasn't necessarily been heard, and a risk entered in a tracker hasn't necessarily been read.

Then record the answer. **Accepting a risk is a legitimate decision. Not answering isn't.**

---

# Consider Narrowing Before Delaying

Go and no-go aren't the only choices.

| Option | Use it when |
|---|---|
| **Go** | The criteria are met, or the decision maker accepts what's missing |
| **Narrow** | It works well for some customers, and you can reliably tell who they are |
| **Delay** | The problem affects everyone, and more time will fix it |
| **Stop** | The reason for launching no longer holds |

You can narrow by customer type, feature, region or number of customers.

Narrowing has a cost. Two groups on two paths means more work for Support and Sales, and more confusion for customers. Before choosing it, answer:

- How do we keep everyone else out?
- What do we tell customers who don't qualify yet?
- Who can fix what this group finds?
- What has to be true before we widen it?

If nobody has time to fix what the first group finds, a smaller launch still creates problems you can't solve.

---

# Example: Online Booking

*This example is made up.*

A company that makes software for veterinary clinics plans to release online booking to all of its clinics on the first of the month. Ten days before:

| Criterion | Status |
|---|---|
| No defects that lose or duplicate a booking | Not met: clinics with several locations sometimes get duplicates |
| Clinics can turn booking off themselves | Met |
| Support has completed its practice cases | Met |
| Rollback tested | Met |

- **Go** would expose multi-location clinics to double bookings.
- **Delay** would make every clinic wait for a problem that affects some of them.
- **Narrow** would release to single-location clinics, which the system can identify.

The product lead recommends narrowing. The head of product accepts, on two conditions: multi-location clinics are told why and when they'll hear more, and one engineer stays on the duplicate problem.

They also agree when to widen: 30 days without a duplicate in testing with three volunteer clinics.

---

# Record the Decision

Keep it to half a page, using the [Decision Record Template](../08-templates/decision-record-template.md). For a launch, include:

- The stage, the customers and the date
- The status of each criterion at the time
- The risks accepted, and who accepted them
- What would make you pause or roll back
- When you'll review it

Write it on the day. A record written after a bad launch tends to become a defense of what happened.

---

# Common Mistakes

## Treating the Date as the Goal

A date is useful for coordinating people. It isn't evidence that anything is ready.

---

## Asking "Are We Ready?"

It invites a yes. Ask "what would make us stop?" instead.

---

## Testing the Screens but Not the Handoffs

A refund can look perfect to the customer and still be missing from the sales report. Follow one real task through every system it touches.

---

## Punishing Bad News

If raising a risk costs someone their credibility, the next risk will reach you after the launch.

---

# Success Looks Like

- Everyone can say what is launching, to whom and who decided.
- The criteria were written before anyone needed them to be met.
- Every risk raised got an answer.
- When the evidence changed, the plan could change with it.

A good launch decision can still have a bad outcome. What you can control is making it on time, with the right people and honest information.
