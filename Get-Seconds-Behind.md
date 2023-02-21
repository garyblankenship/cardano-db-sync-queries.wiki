How many seconds behind?

As a datetime string.
```
select now () - max (time) as behind_by from block;
```

As seconds.
```
SELECT EXTRACT(EPOCH FROM NOW() - MAX(time))::integer AS seconds_behind FROM block;
```