## Welcome to the Cardano DB Sync Queries wiki!

Let's start adding some interesting queries.

## Get Seconds Behind
how many seconds behind is the current db?  
```
SELECT EXTRACT(EPOCH FROM NOW() - MAX(time))::integer AS seconds_behind FROM block;
```

