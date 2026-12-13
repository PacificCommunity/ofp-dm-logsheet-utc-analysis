# Tufman2 database changelog: logsheet dates and times with a UTC offset

## The two things to remember

### 1. Convert to a date before comparing

Logsheet dates now carry a UTC offset. If you have to compare one of these columns to a string literal, convert it
to a date before. Without the conversion the query still runs, but rows of the wrong day can be returned.

```sql
-- do this
where convert(date, logdate) >= '2024-01-01'

-- not this
where logdate >= '2024-01-01'
```

Section 6 explains why.

### 2. The time columns are gone

`set_time`, `depart_time`, `return_time` and the other `*_time` columns (`char(4)` columns with `HHmm` format) were dropped. The time
is now part of the date column of the same row, and must be queried from it:

```sql
-- before
select set_time from log.sets_ll

-- now
select convert(time, logdate) as set_time from log.sets_ll
```

`convert(time, logdate)` returns a `time` value. To get the former `HHmm` text, use `format(logdate, 'HHmm')`.
Section 2 lists the dropped columns, and section 5 the other conversions.

---

## 1. Context

Logsheet data in Tufman2 mirrors the paper logsheet, where a date and a time are written in two separate fields.
The database followed the same layout, with two columns for every date:

- a `datetime` column holding the date only, its time of day always midnight;
- a `char(4)` column holding the time as `HHmm`.

Nothing recorded whether that time was the vessel's local time or UTC, so the same value could mean two moments
several hours apart.

This migration does two things:

1. **It merges the date and the time into a single column.** Each pair becomes one `datetimeoffset(0)` column, which
   keeps the name of the former date column. The time column is dropped.
2. **It adds a UTC offset to every value**, which tells local time from UTC. For example,
   `2025-11-04 07:24:00 -10:00` is 07:24 on the vessel's clock and 17:24 UTC. For existing logsheets the offset is
   calculated by a backfilling job (section 4).

The date and the time themselves are not altered: each value still reads as it was written on the logsheet, with its
offset next to it.

**What is affected.** Only the logsheet tables of the `log` schema, listed in section 2, and their audit copies in
`z_audit`.

---

## 2. What changed

Columns changed to `datetimeoffset(0)` keep their name. They were `datetime` before and now carry the date, the time of
day and the UTC offset.

The dropped time columns (`char(4)`, `HHmm`) are folded into the date column of the same row.


### 2.1 `log` tables

| Table                    | `datetime` Columns changed to `datetimeoffset(0)` | Dropped columns                                                                                    | Added Columns                             |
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

Tufman2 calculates the UTC offset each time a logsheet is saved, from the best information it
has for that trip, and `utc_origin` tells you which method it used.

There is one value per trip, on each of the six `log.trips_*` tables. When the sets of a trip were not all resolved
the same way, it is the method used for most of them.

| Value | Name               | Meaning                                                               |
|-------|--------------------|-----------------------------------------------------------------------|
| `0`   | None               | Offset not calculated yet. Stored as `+00:00`. Do not convert to UTC yet as <br/> it would return a wrong value. |
| `1`   | VesselFlag         | Offset assumed from the vessel's flag.        |
| `2`   | OriginalValueInUtc | The original data was already recorded in UTC. Mainly used for purse seines.                        |
| `3`   | DecisionTreeV1     | Offset queried from a decision tree, trained from observer data.      |
| `4`   | LinkedObserverTrip | Offset queried from a linked observer trip.                           |
| `5`   | Coordinates        | Offset calculated from the activity's latitude/longitude.             |

## 4. Database migration and logsheet backfilling

- The database migration takes a few minutes. The backfilling job starts immediately after it and calculates the UTC
  offset of every existing logsheet in less than 2 hours. The Tufman2 API and database stays usable while the job runs, however slowdowns can be observed.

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

When a `datetimeoffset` column is compared to a string literal, SQL Server converts both sides to UTC before comparing:

1. the string literal is read as midnight UTC, so `'2024-01-01'` becomes `2024-01-01 00:00:00 +00:00`;
2. each stored value is brought to UTC by applying its offset.

The filter therefore compares UTC times, not the date written on the logsheet.

Take `logdate >= '2024-01-01'` and two logsheets on either side of new year 2024:

| Logsheet    | Stored value                 | Stored value in UTC          | Compared with                   | Result                                   |
|-------------|------------------------------|------------------------------|---------------------------------|------------------------------------------|
| 31 Dec 2023 | `2023-12-31 21:00:00 -11:00` | `2024-01-01 08:00:00 +00:00` | `>= 2024-01-01 00:00:00 +00:00` | Returned, although it is a 2023 logsheet |
| 1 Jan 2024  | `2024-01-01 06:30:00 +13:00` | `2023-12-31 17:30:00 +00:00` | `>= 2024-01-01 00:00:00 +00:00` | Missed, although it is a 2024 logsheet   |

With `convert(date, logdate) >= '2024-01-01'`, the offset is left out and only the date written on the logsheet is
compared:

| Logsheet    | Stored value                 | Converted to a date | Compared with   | Result       |
|-------------|------------------------------|---------------------|-----------------|--------------|
| 31 Dec 2023 | `2023-12-31 21:00:00 -11:00` | `2023-12-31`        | `>= 2024-01-01` | Not returned |
| 1 Jan 2024  | `2024-01-01 06:30:00 +13:00` | `2024-01-01`        | `>= 2024-01-01` | Returned     |

## 7. Tufman2 reports

Please note that all impacted Tufman2 reports have already been migrated to use the ``convert(date, datetimeoffset)`` correction, 
as well as the ``format(datetimeoffset, 'HHmm')`` to replace the droped `set_time` columns.

