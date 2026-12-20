# SQL Analytics: Country Club Database

Business reporting queries written in SQL against a country club database (members, facilities and bookings) in SQLite, run from Python with `sqlite3` and pandas.

All queries and their output are in [`SQLite_Test.ipynb`](SQLite_Test.ipynb).

## Database

| Table | Contents |
|---|---|
| `Members` | Member names and who recommended them |
| `Facilities` | Courts and rooms with member and guest pricing and set up costs |
| `Bookings` | Each booking with facility, member, start time and number of half hour slots |

Guests are stored as member ID 0, and guests pay a different rate from members. Most of the queries have to account for that.

## Business questions answered

| Question | SQL techniques |
|---|---|
| Which facilities earn less than 1,000 in total revenue? | Joins, `CASE WHEN` for member versus guest pricing, aggregation inside a subquery, filtering on the aggregate |
| Who recommended each member? | Self join on `Members`, `LEFT JOIN` to keep members with no recommender, string concatenation, sorting |
| How heavily do members (not guests) use each facility? | Joins, `WHERE` filter on member ID, `GROUP BY` and `COUNT` |
| How does member usage of each facility change by month? | Date formatting with `strftime`, grouping by two dimensions |

## Selected results

- Table Tennis (180), Snooker Table (240) and Pool Table (270) are the facilities with revenue under 1,000.
- The Pool Table is the most used facility by members, with 783 bookings, followed by the Snooker Table and Massage Room 1 at 421 each.

## Tools

SQL (SQLite), Python, pandas, Jupyter

## Author

Michael I. Jumbo · [LinkedIn](https://www.linkedin.com/in/ikechukwu-michael-jumbo-mba-b7340974) · [GitHub](https://github.com/MIJUMBO)
