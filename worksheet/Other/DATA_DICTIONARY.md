# Campus Under Pressure — data dictionary

All four files contain fictional teaching data created for this challenge. They contain no real student records. Files are UTF-8 CSVs with a header row. Costs use the same fictional budget units as the student brief.

## `past_events.csv`

Each intended record is one historical event. `event_id` identifies the event; `venue_id` links it to the venue catalogue. Multiple different events can use the same venue.

| Field | Meaning | Intended type / unit |
| --- | --- | --- |
| `event_id` | Event identifier | Text |
| `venue_id` | Venue where the event took place | Text matching `venues.csv` |
| `registrations` | People who registered for that event | Whole-number count of people |
| `attendance` | People who actually attended | Whole-number count of people, or missing |

Registration and attendance are different measures. Attendance records can be missing; missing attendance does not mean nobody attended. A recorded zero means zero people attended. Some attendance exports include the word `people` after the count; interpret the underlying number in people.

Historical events differed in content and promotion, which are not recorded here. Their attendance can provide context but does not establish that a venue causes higher attendance. The required attendance for your new event is given in the brief, not inferred from these records.

## `student_preferences.csv`

Each intended record is one anonymous survey response. Each respondent could select one preferred activity or leave it unanswered. `response_id` identifies a response.

| Field | Meaning | Intended type |
| --- | --- | --- |
| `response_id` | Anonymous response identifier | Text |
| `preferred_activity_id` | The respondent's single preferred activity | Text matching `activities.csv`, or missing |

A missing preference is not a vote for any activity. State the denominator if you report percentages, including whether it includes unanswered responses. The survey is a convenience sample: preferences are neither guaranteed attendance nor evidence that every student agrees. Summing preference counts for selected activities describes respondents whose first choice is offered; it does not predict turnout.

## `venues.csv`

One record per venue. This operational catalogue is complete and internally consistent. All venues meet access requirements and can host any listed activity. Availability applies to the single fixed date used in the challenge; no date lookup is needed.

| Field | Meaning | Type / unit |
| --- | --- | --- |
| `venue_id` | Unique venue identifier | Text |
| `venue_name` | Display name | Text |
| `capacity` | Maximum event attendance the venue can accommodate | Whole-number count of people |
| `fixed_cost` | Whole-event venue package cost | Whole-number budget units |
| `available` | Availability for the fixed event date | Integer: `1` = available, `0` = unavailable |

Capacity includes the event's full planned attendance, not a separate limit for each activity. Costs are comparable package quotes; there are no additional venue fees to infer.

## `activities.csv`

One record per activity. This operational catalogue is complete and internally consistent. All activities can run at all listed venues, run sequentially, and have no separate attendance cap within the venue's capacity.

| Field | Meaning | Type / unit |
| --- | --- | --- |
| `activity_id` | Unique activity identifier | Text |
| `activity_name` | Display name | Text |
| `fixed_cost` | Whole-event activity package cost | Whole-number budget units |

Each package covers the required event attendance; these are not per-person prices. Choose three distinct activity IDs. The activity catalogue gives all required costs, including staffing and materials. Do not invent additional taxes, catering charges, or compatibility restrictions.

## Reading and checking the files

- Preserve identifiers as text. Leading/trailing whitespace may need attention before matching keys.
- Empty cells and the literal token `MISSING` mean an unknown or unanswered value. Treat both as missing where appropriate; neither means zero.
- The event and survey exports may contain repeated records. Check their identifiers before calculating totals or counts. Do not remove distinct events just because they share a venue, or distinct responses because they share a preference.
- Convert fields according to their meaning. CSVs have no stored spreadsheet cell types, and a numeric-looking field may still be read as text.
- Combine data by IDs, not by row position. Summaries at venue or activity level can be combined with the corresponding unique catalogue. Check row counts and unmatched keys.
- Both catalogues use the name `fixed_cost`; distinguish venue cost from activity cost when combining results.

For a plan, total spending is venue cost plus the costs of the three activities. Remaining money is total budget minus spending. Capacity margin is venue capacity minus required attendance. Follow the budget and reserve rules in the student brief. Explain checks and cleaning decisions in your notebook.
