Given a stake address `:stake_addr:` get a list of associated addresses.

```sql
SELECT
    DISTINCT address,
    address_raw,
    VIEW
FROM
    tx_out
    INNER JOIN stake_address ON stake_address.id = tx_out.stake_address_id
WHERE
    stake_address.view = ':stake_addr:';
```

example response:
```json

  {
    "address": "addr1q802yzex6hqhh7ekv9mhd56tkekqgvetaerun2jc5k3kl0f7lrlk7t0u69w9hgwnatjtuz9y0qxwy93zfxfraz62ms9qth6326",
    "address_raw": "57 bytes",
    "view": "stake1uyl03lm09h7dzhzm58f74e97pzj8sr8zzc3yny373d9dczselrur9"
  }
```