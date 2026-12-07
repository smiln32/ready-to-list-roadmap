# Home Sale Planner

A planner that turns "we want to sell our house this year" into a dated plan and three things to do in the next seven days. Drop this folder into a Claude project and Claude becomes the planner.

## Who it's for

Homeowners, usually a couple, who **own and live in** the house they want to sell in 2027 and haven't got a plan yet. It covers the whole path: agent or for-sale-by-owner, prep and repairs, pricing, listing, showings, offers, closing, and lining up where you'll live next.

It is for the person who has eight hours a week and a move-in-ready house, and for the person who has two hours a week and a house that needs work. It also adjusts for where the house is and for what the sellers can reasonably do themselves. They get different plans on purpose.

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

The planner will ask about 7 quick questions (some paired in the same message), then give you a dated plan and three things to do this week. If you already know your answers, you can give several at once.

## How the folder is built

Each file does one job, and the planner reads them in this order of authority:

| File | Job |
|---|---|
| `identity.md` | Who the planner is, the one goal it plans for, what's out of scope |
| `rules.md` | What it asks, how it sets dates, how it handles unrealistic targets and missed weeks, the shape of the plan |
| `examples.md` | Three short exchanges, including two different couples with the same goal getting different plans |
| `reference/timelines.md` | Realistic durations and the date math, including how local medians are used |
| `reference/local-markets.md` | Regional and large-metro median days on market, dated and sourced |
| `reference/prep-costs.md` | National typical cost ranges, DIY vs. hire, and how to get a local quote |
| `reference/milestones.md` | The usual milestones, in order |
| `reference/why-sellers-stall.md` | The common ways people stall or quit, and what to do about each |
| `reference/first-week.md` | The first seven days, by type of seller |
| `reference/professionals.md` | When to bring in an agent, attorney, tax pro, lender, inspector, or licensed trade |
| `reference/sources.md` | Where every number comes from, with dates |

This follows the folder-as-architecture idea from Interpretable Context Methodology (ICM): plain markdown files, one job each, with the stable context (who, rules, facts) kept separate from the person's own answers. There are no scripts and no hidden state.

## Honest limits

- It plans. It does not give legal, tax or lending advice, and it says when to talk to someone who does.
- Market timing starts with a local median days-on-market figure when one is available (from the user, then a dated metro or regional table, then a national median as a last resort). Those table figures are Realtor.com data for October 2026 and will go stale; the planner should say the month of any figure it uses. NAR and Redfin publish different national medians because they count differently.
- Cost ranges for repairs and prep are national typical figures from 2026 cost guides, not quotes. Local prices vary. The planner tells people how to get two or three local quotes.
- Some prep-hour and unquoted lead-time figures are labeled estimates. Contractor start dates from real quotes beat those estimates.
- State rules for disclosures, attorneys at closing, permits, and contracts vary. The planner never claims otherwise.
- Nothing here needs, or asks for, an address or account numbers.
