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

- Space = `%20`, comma = `%2C`, colon = `%3A`, semicolon = `%3B`, parentheses = `%28` `%29`, ampersand = `%26`, `#` = `%23`.
- Never leave a raw `&` or `#` inside a title.

**Labels:**

- Show each link as a markdown link labeled with the milestone.
