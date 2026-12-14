# Movie Night practice data

Fictional data for the practice class. Four CSV files:

| File | One row is | Columns |
| --- | --- | --- |
| `rooms.csv` | One room | `room_id`, `room_name`, `capacity` (most people it holds), `fixed_cost` (price for the whole event), `available` (1 = available on the date, 0 = not available) |
| `snacks.csv` | One snack option | `snack_id`, `snack_name`, `fixed_cost` (price for the whole event, not per person) |
| `snack_survey.csv` | One student's answer | `response_id`, `favorite_snack_id` (the one snack they like most; empty or `MISSING` means no answer) |
| `past_screenings.csv` | One past movie night | `screening_id`, `room_id`, `registrations` (people who signed up), `attendance` (people who came; empty or `MISSING` means unknown) |

The files contain a few problems on purpose: repeated rows, missing values, extra spaces in IDs, and numbers stored as text.
