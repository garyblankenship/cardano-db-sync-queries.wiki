Get assets and addresses given a `:policy_id:`

```sql
SELECT
    DISTINCT ON (convert_from(ma.name, 'UTF8')) convert_from(ma.name, 'UTF8') as NAME,
    ENCODE(ma.policy, 'hex') as policy_id,
    txo.address,
    txo.id as tx_out_id
FROM
    multi_asset as ma
    inner join ma_tx_out as mtx on ma.id = mtx.ident
    inner join tx_out as txo on mtx.tx_out_id = txo.id
WHERE
    encode(ma.policy, 'hex') = ':policy_id:'
ORDER BY
    convert_from(ma.name, 'UTF8'),
    txo.id desc;
```

example response row:
```json
  {
    "name": "ZombieChains00001",
    "policy_id": "96580bbc4fe27ac0d127db3f8a0dc698c58d303d8cae870f5771f336",
    "address": "addr1q8e6wydadf0edddhpz38xqpmdswsv2kne9q4snlztnw36a99wkat2m0cys77e7gn67pj9re58l0dcmh8jetsxwlsnlhsq3kpff",
    "tx_out_id": 154541901
  }
```