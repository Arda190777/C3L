# Module 10: Attendance and Participation

Record daily attendance and participation in C3L. The module includes attendance history, course totals, student reports, and CSV export.

## Run locally

From the C3L repository root:

```sh
bun install --frozen-lockfile
bun run dev
```

Open [Module 10](http://localhost:3000/10-attendance). Use fictional course and student IDs until [sign-in and enrollment checks](https://github.com/Arda190777/C3L/issues/5) are integrated.

## Using the module

- **Record attendance:** Choose Present, Absent - excused, or Absent - unexcused. Saving the same course, student, and date updates the existing mark.
- **Attendance history:** Filter by exact course and student IDs or an inclusive date range.
- **Participation:** Enter an activity and a whole-number score from 0 to 5. Saving the same course, student, date, and activity updates its score.
- **Statistics and Reports:** View attendance totals and participation scores. Reports show a row per course and student and can be downloaded as CSV.

Present rate uses recorded marks. Missing marks are excluded from the calculation. SQLite stores records in the local, ignored `data/attendance.sqlite` file. Back up an existing database before first opening it with schema version 2.

## Tests and documentation

```sh
bun test src/modules/10-attendance
bun run check
```

- [API and demo steps](docs/sprint-3/current-api.md) and [OpenAPI specification](openapi.json)
- [Architecture and database design](docs/sprint-3/design.md)
- [Requirements](docs/sprint-3/requirements-map.md) and [test evidence](docs/sprint-3/testing.md)
- [Sprint 3 release notes](docs/sprint-3/release-readiness.md) and [Sprint 1 submissions](docs/submissions)
