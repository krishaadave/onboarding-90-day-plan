# First 90 days: onboarding plan for a Talent Acquisition Associate

<p>![status](https://img.shields.io/badge/status-complete-0E2A38) ![duration](https://img.shields.io/badge/duration-90%20days-B4552F) ![measures](https://img.shields.io/badge/measures-6%20with%20targets-0E2A38)</p>

> ## Twelve weeks, each with an owner and a done-when. Six measures with day-90 targets.
>
> A week-by-week onboarding plan that runs past week one, with check-ins at day 7, 30, 60 and 90, a day-30 feedback form and six measures that show whether it worked.

> **Data: my own design plus my own test result.** The week-by-week plan, check-ins and measures are my design. The 34% to 46% activation figures come from an A/B test I ran on my own product (100 users per arm): that is product onboarding, not employee onboarding, not public data and not a client's employees, and it is evidence of how I measure rather than evidence that this plan will work.

![Four windows across 90 days](onboarding-windows.png)

## The problem

Most onboarding plans cover the first week and stop. A new recruiter is productive when they know which roles they own, can run a requisition from brief to offer without being chased, and know what good looks like at each stage. None of that is settled in week one.

## What I did

- Started from the posting corpus: the five duties employers ask for most are sourcing (56%), scheduling (57%), screening (21%), tracker hygiene (28%) and candidate communication (39%). The task list follows those five.
- Ran the plan as four windows rather than a task dump: days 1-7 learn, 8-30 assist, 31-60 own, 61-90 improve.
- Broke the windows into twelve weeks, each with an owner and a "done when".
- Wrote where the manager has to sign off: offer terms, anything promised to a candidate beyond the posting, and any change to a role's requirements after advertising.
- Wrote what the manager owes the new hire, because most onboarding failures are the manager's side of the contract.
- Wrote check-in questions for day 7, 30, 60 and 90, a five-question day-30 feedback form, and six measures with day-90 targets.

## Results

| Window | Goal | Measured by |
| --- | --- | --- |
| Days 1-7 Learn | Know the roles, systems and people | Can name every open role, its manager and its stage |
| Days 8-30 Assist | Run the checkable parts of the cycle | Ten screenings reviewed, zero missed interviews, tracker daily |
| Days 31-60 Own | Co-own one requisition end to end, manager signs off each stage | Time-to-shortlist, pipeline size, manager sign-off at each gate |
| Days 61-90 Improve | Fix one thing with data | One measured improvement, written up and adopted |

| Measure | Target at day 90 |
| --- | --- |
| Time to first solo requisition | 30 days or fewer |
| Tracker currency | 100% of weeks |
| Interview reliability | 95% or more |
| Applicant response rate | 100% |
| Hiring manager satisfaction | 4 of 5 average |
| Retention at six months | Tracked |

## What breaks this plan

A 90-day plan fails for reasons that are visible early. Each has an earliest signal and a countermeasure that sits inside the plan, not in a retrospective.

| What breaks it | Earliest signal | Countermeasure built into the plan |
| --- | --- | --- |
| The manager is unavailable in week 1 | No 30-minute slot with the manager in the first three days | Book the manager's four week-1 slots before the start date, and name a deputy in writing |
| Too much access, too fast | Week 2 tasks waiting on permissions nobody chased | One access checklist owned by IT, day-2 deadline, missing access raised at the daily check-in |
| The plan is treated as a reading list | A week's "done when" marked done with no artefact attached | Every week closes on an artefact the manager can open, not a tick |
| Feedback stops after week 2 | No written note from the manager between the week-2 and week-4 check-ins | A three-line written note after every weekly check-in, kept in one place |
| The new hire is absorbed into busywork | Requisition ownership slips past week 4 with no written reason | The week-4 gate is a dated decision: hand over the requisition or record why not |
| No one owns the measures | Day-30 and day-60 numbers missing at the day-90 review | One named owner per measure at kickoff, with the target written before the start |

Every failure on this list is a scheduling or ownership failure, not a capability failure. A plan that only measures the new hire's progress cannot see any of them.

## How it works

```mermaid
flowchart LR
  A[75 coded postings<br/>five most-requested duties] --> B[Four windows<br/>learn, assist, own, improve]
  B --> C[Twelve weeks<br/>owner + done-when]
  C --> D[Check-ins<br/>day 7, 30, 60, 90]
  C --> E[Day-30 feedback form]
  C --> F[Six measures<br/>with day-90 targets]
  D --> G[Readout at day 90]
  F --> G
classDef data fill:#0B1F2A,color:#FFFFFF,stroke:none
classDef proc fill:#1B9AAA,color:#FFFFFF,stroke:none
classDef out fill:#FF4D2E,color:#FFFFFF,stroke:none
classDef alt fill:#7B2FF7,color:#FFFFFF,stroke:none
class A data
class B,C,D,E,F proc
class G out
```

## What's in the repo

| File | What it is |
| --- | --- |
| `90-day-onboarding-plan.pdf` | The plan at a glance, week by week, manager obligations, check-ins, feedback form, measures |
| `onboarding-windows.png` | The four-window timeline |

## Limitations

The plan has not been run with a real new hire yet. The targets are what I would propose, not benchmarks from a specific company. If a week's "done when" cannot be evidenced at the end of that week, the week is wrong and should be rewritten.
