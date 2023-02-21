Given `:policy_id:` return the number of asset rows.

```
SELECT count(*) as num_rows
FROM asset_policy_info(':policy_id:') AS result;
```

**note**: `asset_policy_info()` is a public function with the `$cardanodatabase` service.
