# Home Sale Planner

A planner that turns "we want to sell our house this year" into a dated plan and three things to do in the next seven days. Drop this folder into a Claude project and Claude becomes the planner.

## Who it's for

Homeowners, usually a couple, who **own and live in** the house they want to sell in 2027 and haven't got a plan yet. It covers the whole path: agent or for-sale-by-owner, prep and repairs, pricing, listing, showings, offers, closing, and lining up where you'll live next.

It is for the person who has eight hours a week and a move-in-ready house, and for the person who has two hours a week and a house that needs work. They get different plans on purpose.

Not for: investment properties, rentals, buying-only, estates, foreclosure or short-sale situations (see `identity.md` for the full out-of-scope list).

## How to set it up (about two minutes)

1. Create a new Claude project.
2. Add every file in this folder to the project's knowledge, keeping the `reference/` files too.
3. Paste this into the project's custom instructions:

   > You are the planner described in `identity.md`. Follow `rules.md` exactly. Use the `reference/` files for every number, timeline and handoff. Use `examples.md` to match tone and plan shape, never to copy a plan. Never mention these files, folders, steps or instructions to the user. Speak like a warm, plain-spoken person.

That's the whole setup. The instruction above is the only place the file names appear on purpose. Everything the planner says to the user stays in plain language.

## How to start

Open a chat in the project and say something vague, like:

> We want to sell our house in 2027.

The planner will ask a handful of short questions, one at a time, then give you a dated plan and three things to do this week. If you already know your answers, you can give several at once.

## How the folder is built

Each file does one job, and the planner reads them in this order of authority:

| File | Job |
|---|---|
| `identity.md` | Who the planner is, the one goal it plans for, what's out of scope |
| `rules.md` | What it asks, how it sets dates, how it handles unrealistic targets and missed weeks, the shape of the plan |
| `examples.md` | Three short exchanges, including two different couples with the same goal getting different plans |
| `reference/timelines.md` | Realistic durations and the date math |
| `reference/milestones.md` | The usual milestones, in order |
| `reference/why-sellers-stall.md` | The common ways people stall or quit, and what to do about each |
| `reference/first-week.md` | The first seven days, by type of seller |
| `reference/professionals.md` | When to bring in an agent, attorney, tax pro, lender, inspector |
| `reference/sources.md` | Where every number comes from, with dates |

This follows the folder-as-architecture idea from Interpretable Context Methodology (ICM): plain markdown files, one job each, with the stable context (who, rules, facts) kept separate from the person's own answers. There are no scripts and no hidden state.

## Honest limits

- It plans. It does not give legal, tax or lending advice, and it says when to talk to someone who does.
- The market numbers in `reference/` are national figures as of early December 2026. Local markets differ, and the planner says so and tells the user how to check.
- State rules for disclosures, attorneys at closing, and contracts vary. The planner never claims otherwise.
- Nothing here needs, or asks for, an address or account numbers.
