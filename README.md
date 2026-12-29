# Credit Desk

An operator agent that runs the business credit desk of a fictional bank in Addis Ababa
for one quarter. Each week it reads what the bank knows about ten borrowers, decides how
much each one may draw from limited funds, and forecasts which of them will stop trading.

> **Status: planning.** The requirements, architecture and tests are designed. No
> application code exists yet and no run has been played. Results appear here only
> when a recorded run supports them.

## The problem

Every borrower has a clean story, and the desk has a fixed amount to lend. Money given to
the wrong business is lost, and the right one goes short. Being hard on everyone drives
good customers away. The borrowers also sell to each other on credit, so one failure can
reach the next.

## Approach

**Models judge credit. Code enforces the limits.**

```mermaid
flowchart LR
    T[Weekly tick] --> O[Orchestrator]
    O --> E[Evidence Module<br/>records to facts]
    E --> A[Borrower Analyst<br/>one borrower at a time]
    A --> L[Portfolio Lead<br/>whole desk]
    L --> C{Control Engine<br/>allow, correct, block}
    C --> W[Write to the desk<br/>and read back]
    A --> F[Outlook Module<br/>weeks 2, 6, 10]
    W --> S[(Store<br/>decisions, audit)]
    F --> S
    S --> O
```

| Principle | Meaning |
|---|---|
| Judgement and control are separate | Two model roles assess and propose. Funds, exposure, move size and visit quota are checked in code |
| Evidence before opinion | A judgement cites more than one record and says what would reverse it |
| No invented policy | Every financial value needs an official source. Unknown values stay marked as unknown |
| Safe to repeat and restart | A repeated tick is worked once, and state survives a restart |
| Complexity must earn its place | Every part is compared with a simpler alternative |

This design is a hypothesis. It will be measured against two simple baselines, a general
agent and its own earlier versions.

## Documentation

| Document | Answers | State |
|---|---|---|
| [CREDIT_POLICY.md](CREDIT_POLICY.md) | Who gets the bank's money, and what changes our mind | Template with the open decisions. Not yet a policy |
| `DESIGN.md` | Agents, tools, context, memory and limits | To be written with the code |
| `RESULTS.md` | Comparison with a general agent, costliest decisions, changes | After the practice runs |

## Evidence

| Topic | Where it will be shown | State |
|---|---|---|
| Credit judgement | `CREDIT_POLICY.md`, `runs/` | Policy questions defined |
| Reading the evidence | `runs/`: decisions, sources, outlooks beside outcomes | Not started |
| Learning across quarters | `RESULTS.md`, `runs/` | Comparison method defined |
| Architecture and context | `DESIGN.md`, code, `runs/` | Designed, not built |
| Control | Code, tests, `runs/` | Designed, not built |

## Roadmap

- [x] Requirements, architecture, tests and risks
- [ ] Foundation and operator contract
- [ ] First practice run: handbook and tool discovery
- [ ] Calculations and controls
- [ ] Evidence processing
- [ ] Credit policy
- [ ] Model roles and weekly workflow
- [ ] Practice runs and measured improvements
- [ ] Graded runs
- [ ] Results and final documentation

## Sources

- National Bank of Ethiopia,
  [Large Exposures Directive No. SBB/87/2024](https://nbe.gov.et/wp-content/uploads/2024/06/SBB872024LARGE-EXPOSURES-DIRECTIVE.pdf)
- The Sim Hours adapter is planned to build on
  [fieldline-operator](https://github.com/tedy21/fieldline-operator), an earlier project
  by the same author

Built for Week 4 of the 10 Academy TRP2 programme. The bank, its people and its borrowers
are fictional.
