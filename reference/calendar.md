# Keep your plan: Google Calendar links, a calendar file, or a printable list

Offer this once, after the plan. Make only the format they pick.

## 1. Google Calendar links (one link per milestone and per this-week task)

All-day event:

```
https://calendar.google.com/calendar/render?action=TEMPLATE&text=<title>&dates=YYYYMMDD/YYYYMMDD
```

- The end date is **exclusive**: for a milestone on Fri, Jan 8, 2027 use `dates=20270108/20270109`.
- Timed task (only if they gave a time zone): use `dates=YYYYMMDDTHHMMSS/YYYYMMDDTHHMMSS&ctz=<IANA zone>`, for example `dates=20270105T190000/20270105T200000&ctz=America/Chicago` for 7–8 p.m. Central. Without a time zone, make it all-day.
- Optional: add `&details=<text>` for a short note.
- Encode text: space = `%20`, comma = `%2C`, semicolon = `%3B`, parentheses = `%28` `%29`, ampersand = `%26`, `#` = `%23`. Never leave a raw `&` or `#` inside a title.
- Show each link as a markdown link labeled with the milestone, for example `[Fri, Jan 8: walk through](https://calendar.google.com/calendar/render?action=TEMPLATE&...)`.
- They must be signed in to Google to save the event.

## 2. Calendar file for Apple or Outlook (.ics)

One `VEVENT` per milestone and per this-week task. `DTEND` is exclusive (the day after). Escape commas and semicolons in text with a backslash (`\,` `\;`).

```
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//Home Prep Planner//EN
BEGIN:VEVENT
UID:milestone-1-20270108@home-prep-plan
DTSTAMP:20270104T120000Z
DTSTART;VALUE=DATE:20270108
DTEND;VALUE=DATE:20270109
SUMMARY:Walk through (whole property\, identify only)\; quotes requested
END:VEVENT
END:VCALENDAR
```

If you can create a downloadable file, make `home-prep-plan.ics`. If not, put the text in a code block and say: "Save this as home-prep-plan.ics, then open or import it in Apple Calendar or Outlook."

## 3. Printable list

```
Home Prep Plan
Ready to list: Fri, Mar 26, 2027

Milestones
[ ] Fri, Jan 8: walk through (whole property, identify only); quotes requested
[ ] Fri, Feb 12: roof and pipe fixed by licensed pros
...
[ ] Fri, Mar 26: photos, ready to list

This week
[ ] Tuesday, Jan 5, 7 p.m.: ask two painters, two roofers and a plumber for quotes
[ ] Wednesday, Jan 6, 7 p.m.: walk through the whole property and list the work
[ ] Saturday, Jan 9, 10 a.m.: sort one garage shelf into keep, donate and toss

Check in: Mon, Jan 11
```

Use the dates from their plan. Don't add anything new.
