---
title: Team Meetings & Rituals
description: Recurring meeting schedule, agenda templates, and norms for the Demo Bank Payments team
---

# Team Meetings & Rituals

## Recurring Calendar

| Meeting | When | Duration | Location | Owner |
|---|---|---|---|---|
| **Sprint Planning** | Every second Monday, 09:30 | 2 h | Meeting room "SEPA" (B2.14) + Zoom | Lena Bauer |
| **Daily Standup** | Mon–Fri, 09:15 | 15 min | Zoom (link in `#payments-team` topic) | Rotating |
| **Backlog Refinement** | Every second Wednesday, 14:00 | 1.5 h | Meeting room "ISO" (B2.16) + Zoom | Lena Bauer |
| **Sprint Review** | Every second Friday, 15:00 | 1 h | Zoom | Tobias Reinholt |
| **Sprint Retrospective** | Every second Friday, 16:00 | 1 h | Zoom | Mihail Ionescu (rotating) |
| **Architecture Sync** | Every Wednesday, 11:00 | 45 min | Meeting room "SWIFT" (C1.08) | Tobias Reinholt |
| **PO–Tech Sync** | Every Tuesday, 13:00 | 30 min | Zoom | Lena Bauer + Tobias Reinholt |
| **On-Call Handover** | Every Monday, 09:00 | 15 min | Zoom | Current on-call → next on-call |
| **All-Hands (Payments Dept.)** | First Thursday of the month, 10:00 | 1 h | Auditorium A + livestream | Head of Payments |

Sprint length: **2 weeks**. Current sprint: Sprint 47 (2026-04-07 to 2026-04-18).

---

## Daily Standup Format

Each person answers:
1. What did I finish yesterday?
2. What am I working on today?
3. Any blockers?

Parking lot items go into the channel thread after standup — don't extend the 15 min slot.

---

## Sprint Planning Agenda

```
09:30 – Sprint goal proposal (PO, 10 min)
09:40 – Capacity check (team, 5 min)
09:45 – Story walkthrough + estimation (team, 75 min)
11:00 – Commitment & sprint goal finalised (PO + team, 10 min)
11:10 – Board setup & task breakdown (team, 20 min)
```

**Estimation:** Story points using Fibonacci (1, 2, 3, 5, 8, 13). Anything >13 must be split before it enters a sprint.

---

## Retrospective Format (Rotating)

The team rotates between three formats:
- **Sailboat** (what's our wind / anchors?)
- **Start / Stop / Continue**
- **4Ls** (Liked, Learned, Lacked, Longed for)

Actions from retros are tracked in Jira as `chore` tickets and assigned to owners by end of retro.

---

## Meeting Norms

- Meetings have a written agenda in the calendar invite — no agenda, decline the meeting
- Notes are written in Confluence under `Payments > Meeting Notes > <YYYY-MM-DD>`
- Cameras on for planning, retro, and review; optional for standup and architecture sync
- Start on time, end on time
- Decision-making: default to consensus; if stuck, tech decisions go to Tobias, product decisions go to Lena

---

## Ad-Hoc Meeting Requests

Use Calendly link in Slack profiles for 1:1s. For cross-team coordination, book via the shared `Payments Team` calendar (invite anyone with `@demobank.com` email).

For urgent alignment (P1/P2 incidents excluded — those go straight to `#incident-*`): tag `@payments-team` in Slack and request a 15-minute huddle.

---

## Upcoming Milestones (Q2 2026)

| Date | Milestone |
|---|---|
| 2026-04-18 | Sprint 47 ends; Sprint 48 planning |
| 2026-04-30 | Q1 retro & Q2 OKR kickoff |
| 2026-05-15 | Instant Payment (SCT Inst) MVP — internal demo |
| 2026-06-30 | Q2 OKR checkpoint |
| 2026-07-01 | Q3 planning starts |

---

## Related Docs

- [team-directory.md](./team-directory.md) — who's who
- [quarterly-goals.md](./quarterly-goals.md) — Q2 OKRs
