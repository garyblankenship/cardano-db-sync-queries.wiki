How many seconds behind?

```
SELECT EXTRACT(EPOCH FROM NOW() - MAX(time))::integer AS seconds_behind FROM block;
```