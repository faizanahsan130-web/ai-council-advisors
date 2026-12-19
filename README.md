# AI Council Advisors

A council of 5 AI advisor agents, chaired by Jack, that reviews an idea, proposal, or decision from five different angles, debates it, votes, and returns a clear verdict with the next 3 steps.

> No secrets are stored in this repository. Keep API keys, passwords, and tokens in a secure secret manager or environment variables, never in source files.

## The Council

| Agent | Role | Focus |
| --- | --- | --- |
| **Zara** | Client Voice | What the client or customer actually wants, their pain points, and whether the offer speaks to them. |
| **Omar** | Money Guard | Pricing, costs, margins, cash flow, and whether the numbers make sense. |
| **Daniyal** | Tech Builder | Feasibility, tools, build effort, and the simplest technical path to deliver. |
| **Hina** | Risk Checker | Risks, weak assumptions, compliance and delivery pitfalls, and what could go wrong. |
| **Sara** | Market Scout | Market demand, competitors, positioning, and timing. |
| **Jack** | Chair | Runs the session, keeps the debate on track, calls the vote, and delivers the verdict. |

## How It Works

1. **Brief** - Present the idea, proposal, or decision to the council with the goal, audience, budget, and deadline.
2. **First positions** - Each of the 5 agents gives an independent first take from their own angle: client, money, tech, risk, and market.
3. **Debate** - Agents challenge each other's assumptions. Jack the chair keeps the debate focused, asks for evidence, and surfaces disagreements instead of smoothing them over.
4. **Vote** - Each agent votes one of:
   - **Go** - Proceed as proposed.
   - **Fix** - Proceed only after specific fixes are made.
   - **Drop** - Do not proceed.
5. **Verdict** - Jack summarizes the vote, the strongest arguments for and against, any conditions attached to a Fix vote, and the final verdict.
6. **Next 3 steps** - The council ends with exactly 3 concrete next steps, in order, so the decision turns into action immediately.

## Output Format

```text
Topic: <idea or decision>

Zara (Client Voice): <take> - Vote: Go/Fix/Drop
Omar (Money Guard): <take> - Vote: Go/Fix/Drop
Daniyal (Tech Builder): <take> - Vote: Go/Fix/Drop
Hina (Risk Checker): <take> - Vote: Go/Fix/Drop
Sara (Market Scout): <take> - Vote: Go/Fix/Drop

Verdict (Jack, Chair): <Go / Fix / Drop and why>
Next 3 steps:
1. <step>
2. <step>
3. <step>
```

## Rules

- Every agent must state a position and a vote; no silent abstentions.
- Disagreement is expected and recorded, not hidden.
- A Fix vote must name the specific fix required.
- The verdict always ends with the next 3 steps.
- No secrets, credentials, or private client data are stored in this repository.
