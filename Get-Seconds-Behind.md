How many seconds behind?

As a datetime string.
```sql
select now () - max (time) as behind_by from block;
```

example response:
```json
  {
    "behind_by": "00:00:48.596513"
  }
```

As seconds.
```sql
SELECT EXTRACT(EPOCH FROM NOW() - MAX(time))::integer AS seconds_behind FROM block;
```

example response:
```json
  {
    "seconds_behind": 9
  }
```