# Tufman2 database changelog — UTC offset migration

**Audience:** anyone using the Tufman2 Database

**Applies to:**

- `log.trips_ll`, `log.trips_pl`, `log.trips_ps`, `log.trips_hl`, `log.trips_ds`, `log.trips_vn`
- `log.sets_ll`, `log.sets_pl`, `log.sets_ps`, `log.sets_hl`, `log.sets_ds`, `log.sets_vn`
- `log.transshipments`, `log.net_share_receives`

No other table or schema is changed.

---

## 1. Read this first

Dates and times in the log schema used to be stored as two columns: a `datetime` holding the date, with the time of day always midnight,
and a separate `char(4)` column holding the time as `HHmm`.

They are now stored as one `datetimeoffset(0)` column carrying the date, the time of day and the UTC offset together.

---

## 2. What changed

Columns changed to `datetimeoffset(0)` keep their name. They were `datetime` before and now carry the date, the time of
day and the UTC offset.

The dropped time columns (`char(4)`, `HHmm`) are folded into the date column of the same row.


### 2.1 `log` tables

| Table                    | Changed to `datetimeoffset(0)` | Dropped                                                                                    | Added                              |
|--------------------------|--------------------------------|--------------------------------------------------------------------------------------------|------------------------------------|
| `log.trips_ll`           | `depart_date`, `return_date`   | `depart_time`, `return_time`, `time_zone`, `departure_datetime_utc`, `return_datetime_utc` | `utc_origin`    |
| `log.trips_pl`           | `depart_date`, `return_date`   | `depart_time`, `return_time`                                                               | `utc_origin`           |
| `log.trips_ps`           | `depart_date`, `return_date`   | `depart_time`, `return_time`                                                               | `utc_origin`           |
| `log.trips_hl`           | `depart_date`, `return_date`   | `depart_time`, `return_time`                                                               | `utc_origin`           |
| `log.trips_ds`           | `depart_date`, `return_date`   | `depart_time`, `return_time`                                                               | `utc_origin`         |
| `log.trips_vn`           | `depart_date`, `return_date`   | `depart_time`, `return_time`                                                               | `utc_origin`           |
| `log.sets_ll`            | `logdate`                      | `set_time`, `log_datetime_utc`                                                             | –                                  |
| `log.sets_pl`            | `logdate`                      |                                                                 | –                                  |
| `log.sets_ps`            | `logdate`                      | `set_time`                                                                                 | –                                  |
| `log.sets_hl`            | `logdate`                      | `set_time`                                                                                 | –                                  |
| `log.sets_ds`            | `logdate`                      | `set_time`                                                                                 | –                                  |
| `log.sets_vn`            | `logdate`                      | `set_time`                                                                                 | –                                  |
| `log.transshipments`     | `start_date`, `end_date`       | `start_time`, `end_time`                                                                   | –                                  |
| `log.net_share_receives` | `receive_date`                 | `receive_time`                                                                             | –                                  |


## 3. The new `utc_origin` column

`utc_origin` records how the offset was calculated for a specific longline trip.

| Value | Name               | Meaning                                                               |
|-------|--------------------|-----------------------------------------------------------------------|
| `0`   | None               | Offset not calculated yet. Stored as `+00:00`. Do not convert to UTC yet as <br/> it would return a wrong value. |
| `1`   | VesselFlag         | Offset assumed from the vessel's flag (NC, PF and WF vessels).        |
| `2`   | OriginalValueInUtc | The original data was already recorded in UTC. Mainly used for purse seines.                        |
| `3`   | DecisionTreeV1     | Offset queried from a decision tree, trained from observer data.      |
| `4`   | LinkedObserverTrip | Offset queried from a linked observer trip.                           |
| `5`   | Coordinates        | Offset calculated from the activity's latitude/longitude.             |

## 4. Database migration and logsheet backfilling

- The database migration takes a few minutes. The backfilling job starts immediately after it and calculates the UTC
  offset of every existing logsheet in less than 2 hours. Tufman2 stays usable while the job runs.

---

## 5. Converting and formating a datetimeoffset column

In order to give you an overview of the transformations you can do from this new column, you can execute this query in your favorite SQL editor :

```sql
declare @example table
                 (
                   datetimeoffset datetimeoffset(0)
                 );
insert @example
values ('2025-11-04 07:24:00 -10:00');

select datetimeoffset                    as datetimeoffset,
       convert(date, datetimeoffset)     as date,
       convert(time, datetimeoffset)     as time,
       format(datetimeoffset, 'HHmm')    as formated_time,
       convert(datetime, datetimeoffset) as datetime,
       switchoffset(datetimeoffset, 0)   as utc,
       datetimeoffset at time zone 'UTC' as utc_at_time_zone
from @example;
```



| Column           | Result                       | Meaning                                                      |
|------------------|------------------------------|--------------------------------------------------------------|
| `datetimeoffset` | `2025-11-04 07:24:00 -10:00` | The value as stored                                          |
| `date`           | `2025-11-04`                 | Local calendar date      |
| `time`           | `07:24:00.0000000`           | Local time of day, as a `time` value                         |
| `formated_time`  | `0724`                       | Local time of day as `HHmm` text (the dropped `set_time`)    |
| `datetime`       | `2025-11-04 07:24:00.000`    | Local date and time                                          |
| `utc`            | `2025-11-04 17:24:00 +00:00` | UTC date and time         |
| `utc_at_time_zone` | `2025-11-04 17:24:00 +00:00` | UTC date and time, same result written another way |

---

## 6. Comparing a datetimeoffset column to a string literal

Comparing a `datetimeoffset` column against a bare string literal makes SQL Server interpret the literal at **`+00:00`**,
and `datetimeoffset` values compare as **UTC instants**. Your filter is then evaluated against the UTC instant, not the
local date that was actually written down.

Take two logsheets on either side of new year 2024, and filter them on `>= '2024-01-01'` in two ways. You can execute
this query in your favorite SQL editor:

```sql
declare @example table
                 (
                   id             int,
                   datetimeoffset datetimeoffset(0)
                 );
insert @example
values (1, '2023-12-31 21:00:00 -11:00'), -- a 2023 logsheet
       (2, '2024-01-01 06:30:00 +13:00'); -- a 2024 logsheet

select id,
       datetimeoffset                                                  as datetimeoffset,
       datetimeoffset at time zone 'UTC'                               as utc,
       iif(datetimeoffset >= '2024-01-01', 'yes', 'no')                as returned_by_string_literal,
       iif(convert(date, datetimeoffset) >= '2024-01-01', 'yes', 'no') as returned_by_local_date
from @example;
```

It returns two rows:

| `id` | `datetimeoffset`             | `utc`                        | `returned_by_string_literal` | `returned_by_local_date` |
|------|------------------------------|------------------------------|------------------------------|--------------------------|
| `1`  | `2023-12-31 21:00:00 -11:00` | `2024-01-01 08:00:00 +00:00` | `yes`                        | `no`                     |
| `2`  | `2024-01-01 06:30:00 +13:00` | `2023-12-31 17:30:00 +00:00` | `no`                         | `yes`                    |

The string literal filter returns the **2023** logsheet and misses the **2024** one.

The rule is : If you have to compare a datetimeoffset column to a string literal, convert datetimeoffset to date before.

do this : ``convert(date, datetimeoffset) >= '2024-01-01'``

not this : ``datetimeoffset >= '2024-01-01'``

## 7. Tufman2 reports

Please note that all impacted Tufman2 reports have already been migrated to use the ``convert(date, datetimeoffset)`` correction, 
as wel as the ``format(datetimeoffset, 'HHmm')`` to replace the droped `set_time` columns.

