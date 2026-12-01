
# Employee Scheduling Resources

Practical examples, templates and tools for planning employee shifts, tracking working hours and handling schedule changes. Built for small businesses, shift managers and developers working on workforce scheduling workflows.

Maintained by the team behind [Simple Shift Management](https://www.simpleshiftmanage.com/), a browser-based scheduling application. The examples in this repository are standalone resources, not the application's source code or an official API.

## Contents

- [Planning a weekly schedule](#planning-a-weekly-schedule)
- [Sample schedule (CSV)](#sample-schedule-csv)
- [Calculate paid hours in Python](#calculate-paid-hours-in-python)
- [Common shift patterns](#common-shift-patterns)
- [Free scheduling tools](#free-scheduling-tools)
- [Templates and forms](#templates-and-forms)
- [Scheduling checklist](#scheduling-checklist)
- [Further reading](#further-reading)
- [Contributing](#contributing)

## Planning a weekly schedule

Start with the coverage your business needs, not the number of employees available. A useful schedule answers three questions: who is working, when are they working, and which hours still need coverage?

1. Record opening hours and the number of staff needed for each period.
2. Collect employee availability, approved leave and role requirements.
3. Assign staff to shifts and check for conflicts, including shifts that cross midnight.
4. Review working hours, rest periods and applicable employment rules.
5. Publish the schedule and record changes in one place.
6. Compare actual attendance with the planned schedule at the end of the week.

For a more detailed walkthrough, see [how to make a work schedule](https://www.simpleshiftmanage.com/guides/how-to-make-a-work-schedule/).

## Sample schedule (CSV)

Copy this example into a file called `schedule.csv` and open it in a spreadsheet or import it into your own scheduling script. The employee IDs are fictional, and the dates and times are illustrative.

```csv
employee_id,start_local,end_local,unpaid_break_minutes,role
E001,2026-12-07T08:00,2026-12-07T16:30,30,Front desk
E002,2026-12-07T12:00,2026-12-07T20:00,30,Support
E003,2026-12-07T22:00,2026-12-08T06:00,30,Night support
E001,2026-12-08T08:00,2026-12-08T16:30,30,Front desk
E002,2026-12-08T12:00,2026-12-08T20:00,30,Support
```

The overnight shift explicitly records the next calendar date as its end date. This avoids treating an overnight shift as a negative duration.

For production scheduling, store an IANA time zone (such as `Asia/Kolkata` or `America/New_York`) and calculate actual elapsed time using timezone-aware instants, especially across daylight-saving transitions.

## Calculate paid hours in Python

This dependency-free example totals scheduled paid hours per employee and rejects overlapping shifts.

Save it as `schedule_hours.py` next to `schedule.csv`, then run `python schedule_hours.py` with Python 3.

```python
import csv
from collections import defaultdict
from datetime import datetime

shifts = defaultdict(list)
with open('schedule.csv', newline='', encoding='utf-8') as file:
    for row in csv.DictReader(file):
        employee = row['employee_id']
        start = datetime.fromisoformat(row['start_local'])
        end = datetime.fromisoformat(row['end_local'])
        unpaid = int(row['unpaid_break_minutes'])
        minutes = (end - start).total_seconds() / 60
        if minutes <= 0 or not 0 <= unpaid < minutes:
            raise ValueError(f'Invalid shift or break for {employee}')
        shifts[employee].append((start, end, minutes - unpaid))

for employee, entries in sorted(shifts.items()):
    entries.sort()
    previous_end = None
    for start, end, _ in entries:
        if previous_end is not None and start < previous_end:
            raise ValueError(f'Overlapping shifts for {employee}')
        previous_end = end
    total_hours = sum(minutes for _, _, minutes in entries) / 60
    print(f'{employee}: {total_hours:.2f} hours')
```

Expected output for the sample:

```text
E001: 16.00 hours
E002: 15.00 hours
E003: 7.50 hours
```

This is a planning example using local timestamps in one time zone on ordinary days; it is not a payroll engine. It does not calculate overtime, premiums, daylight-saving adjustments, actual clock-ins or statutory breaks. Review local rules before using any calculations for payroll.

For quick manual checks, use the [work hours calculator](https://www.simpleshiftmanage.com/tools/work-hours-calculator/).

## Common shift patterns

| Pattern | Example | Planning consideration |
| --- | --- | --- |
| Fixed day shift | 08:00–16:00 | Simple coverage and predictable hours |
| Split shift | 07:00–11:00 and 16:00–20:00 | Check the gap and total daily working hours |
| Overnight shift | 22:00–06:00 next day | Record both dates and consider fatigue |
| 2-2-3 rotation | Work 2 days, off 2, work 3; reverse the following week | Plan handovers and rest periods |
| 4-on/4-off rotation | Four working days followed by four days off | Verify coverage across weekends |

No single pattern fits every business. Consider staffing levels, workload, recovery time and the employment rules that apply to your team.

See the [2-2-3 schedule guide](https://www.simpleshiftmanage.com/guides/2-2-3-schedule/) for an example rotation.

## Free scheduling tools

These browser-based utilities are hosted by Simple Shift Management and can be used without signing up for the main application.

| Resource | When to use it |
| --- | --- |
| [Work schedule maker](https://www.simpleshiftmanage.com/tools/schedule-maker/) | Draft a weekly rota and export it as CSV or print it. |
| [Rotating schedule generator](https://www.simpleshiftmanage.com/tools/rotating-schedule-generator/) | Explore repeating patterns before assigning staff. |
| [Time card calculator](https://www.simpleshiftmanage.com/tools/time-card-calculator/) | Total a week's clock-in and clock-out times and unpaid breaks. |
| [All free calculators and tools](https://www.simpleshiftmanage.com/tools/) | Find additional time, labor cost and leave calculation resources. |

## Templates and forms

- [Work schedule template](https://www.simpleshiftmanage.com/templates/work-schedule-template/) — Start from a spreadsheet or printable weekly schedule.
- [Employee availability form](https://www.simpleshiftmanage.com/templates/employee-availability-form/) — Collect available working days and hours before building a rota.
- [All scheduling templates](https://www.simpleshiftmanage.com/templates/) — Additional schedule formats and forms for leave and shift changes.

## Scheduling checklist

Before publishing:

- [ ] Each operating period has the required coverage.
- [ ] Staff assigned to a role have the necessary qualifications.
- [ ] Approved leave and availability have been respected.
- [ ] No employee has overlapping assignments.
- [ ] Overnight shifts use the correct dates and time zone.
- [ ] Breaks, working-hour limits and rest periods have been reviewed.
- [ ] Staff know how to view the latest schedule and report an absence.
- [ ] A manager has reviewed any uncovered shifts.

After the week, compare scheduled time with actual attendance, record approved corrections and investigate recurring coverage gaps.

## Further reading

- [Shift scheduling guides](https://www.simpleshiftmanage.com/guides/) — Learn about rota design, shift types and recurring patterns.
- [Python datetime documentation](https://docs.python.org/3/library/datetime.html) — Reference for working with dates, times and durations.
- [Python zoneinfo documentation](https://docs.python.org/3/library/zoneinfo.html) — Reference for handling real-world time zones.
- [Simple Shift Management shift planner](https://www.simpleshiftmanage.com/features/shift-scheduling/) — For teams that want a managed application rather than maintaining their own spreadsheets and scripts.

## Contributing

Suggestions for better scheduling examples, clearer templates and edge cases are welcome through GitHub issues or pull requests.

Please explain the change and use fictional employee data in examples. Do not include employee names, contact details, actual attendance records, payroll files or credentials.

---

This resource is maintained by [Simple Shift Management](https://www.simpleshiftmanage.com/). Examples are for educational and scheduling purposes; they are not legal, payroll or employment compliance advice. The hosted application is separate from the examples in this repository.
