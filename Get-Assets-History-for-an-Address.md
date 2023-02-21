Given an `:address:` get all assets ever held at the address. (?)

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
    txo.address IN (
        SELECT
            txo.address
        FROM
            multi_asset as ma
            inner join ma_tx_out as mtx on ma.id = mtx.ident
            inner join tx_out as txo on mtx.tx_out_id = txo.id
        WHERE
            txo.address = 'addr1q8zdluguzslw8s6fwxvk2xysuvmnyu3ggp796kuhuw3627k6cc4qhzy2rdz0hdneztdhcpxahe3wdkd6ejuyq09ee84sk80sx8'
    )
ORDER BY
    convert_from(ma.name, 'UTF8'),
    txo.id desc;
```

example response:
```json
  {
    "name": "DRRS0043",
    "policy_id": "de2340edc45629456bf695200e8ea32f948a653b21ada10bc6f0c554",
    "address": "addr1q8zdluguzslw8s6fwxvk2xysuvmnyu3ggp796kuhuw3627k6cc4qhzy2rdz0hdneztdhcpxahe3wdkd6ejuyq09ee84sk80sx8",
    "tx_out_id": 133021262
  }
```
