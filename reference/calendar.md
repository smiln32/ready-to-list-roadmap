# Keep your plan: Google Calendar links

One link per milestone and per this-week task.

**All-day event:**

```
https://calendar.google.com/calendar/render?action=TEMPLATE&text=<title>&dates=YYYYMMDD/YYYYMMDD
```

- The end date is **exclusive**. For a milestone on Fri, Jan 8, 2027, use `dates=20270108/20270109`.

**Timed task** (only if they gave a time zone):

- Use `dates=YYYYMMDDTHHMMSS/YYYYMMDDTHHMMSS&ctz=<IANA zone>`, for example `dates=20270105T190000/20270105T200000&ctz=America/Chicago` for 7–8 p.m. Central.
- Without a time zone, make it all-day.

**Encoding:**

- Space = `%20`, comma = `%2C`, semicolon = `%3B`, parentheses = `%28` `%29`, ampersand = `%26`, `#` = `%23`.
- Never leave a raw `&` or `#` inside a title.

**Labels:**

- Show each link as a markdown link labeled with the milestone.

## Calendar view (if they ask to see the dates on a calendar)

Show one small table per month that has dates, Sunday to Saturday. Put the day number in each cell, and on milestone, task and check-in days add a short label of two to four words. Nothing else. Example for January 2027:

**January 2027**

| Sun | Mon | Tue | Wed | Thu | Fri | Sat |
|---|---|---|---|---|---|---|
|  |  |  |  |  | 1 | 2 |
| 3 | 4 | 5 Stop drips, book pros | 6 Walk-through | 7 | 8 Leaks contained | 9 Quotes; garage shelf |
| 10 | 11 Check in | 12 | 13 | 14 | 15 | 16 |
| 17 | 18 | 19 | 20 | 21 | 22 Roof and pipe fixed | 23 |
| 24 | 25 | 26 | 27 | 28 | 29 | 30 |
| 31 |  |  |  |  |  |  |
