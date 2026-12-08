# Testing notes

These notes record the review and test rounds run on this project, what failed, and how it was fixed. The judge-style test transcript for v12 is in `judge-test-v12.md` in this folder. It tests an earlier version.

The latest version, after all the fixes below, has not yet been re-run end to end in a fresh Claude project. A useful next test is a paired one: run the same homeowner twice, changing only the hours a week, then twice more, changing only the budget. Each pair should give clearly different plans.

## Rounds, in order

1. **Live walk-through in chat with a real-style homeowner.** The check-in line was unclear, so it was reworded to "On Monday, Jan 11, come back and tell me what got done, and I'll adjust your plan if needed." A calendar grid view was tried and then removed because it was hard to read. The offer is now only "Want to add this to Google Calendar?"

2. **Codex review (v9), 8 points.** Fixed: DIY material costs are now counted in the money math; buyer-credit wording now only suggests asking a real estate pro; the zero-hours case is covered; the money verdict in Example 1 was corrected; the Example 2 roof milestone was fixed; active damage is handled the same day; this-week tasks have rough durations; the lead-paint note covers any work that disturbs painted surfaces, peeling or not.

3. **Painting priced without knowing the house size.** Fixed by asking roughly how big the house is in question 2 and pricing per-square-foot jobs by that size.

4. **Codex review (v10).** Fixed: a leak line at intake, the Example 2 roof milestone, and the "estimated costs" wording.

5. **Claude Code review against the contest brief.** Added: a time rule that hiring a hauler or cleaner doesn't remove the owner's own sorting hours, common ways people stall, usual milestones, and the line that starts the planner from the first message.

6. **Judge-style 3-person test on v12** (see `judge-test-v12.md`). Three people with the same goal each got a clearly different plan, and all three plans ended with 3 dated tasks for this week. It passed all 4 judging checks. Failures found and fixed:
   - 2 of 3 replies were over 350 words (382 and 422). The limit is now about 350 words and never over 450, five milestones is enough when the date or budget doesn't fit, and repeated lines were shortened.
   - The damage warning fired for a cosmetic cracked tile. It now fires only for leaks or water getting in.
   - The planner went along with a full kitchen redo with no reality check. It now says once that this kind of job comes last in the priority order and suggests asking a real estate pro whether it's worth doing before listing.
   - There were no declutter options for moving out first, a storage unit or a professional organizer. All three were added.
   - Plans quoted only the high end of cost ranges. Pricing now uses the full published range (low–high).

7. **Later review.** Fixed: cost lines said "averages" but showed ranges, so they now say "national ranges"; question 2 now asks the build year so the lead-paint note can appear; Example 1 now shows the planner asking for today's date; all 19 source links were checked, and EPA source 15 had an old address that now redirects to the current EPA page, so its link, title and claim were corrected, and the source 16 title was fixed.

8. **Codex follow-up, two points.** Question 3 now asks which days usually work, and this-week tasks go on those days. Milestones that depend on someone else now say so, like "(hired, depends on the roofer's schedule)", and this-week tasks are always things the person controls.
