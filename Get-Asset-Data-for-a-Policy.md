Given a `:policy:` get asset data.

```sql
SELECT
    asset_name,
    fingerprint,
    quantity,
    mint_or_burn_count,
    tx_metadata.tx_id,
    tx_metadata.json
FROM (
    SELECT
        multi_asset.id,
        encode(multi_asset.policy, 'hex') AS policy_id,
        encode(multi_asset.name, 'escape') AS asset_name,
        multi_asset.fingerprint AS fingerprint,
        sum(ma_tx_mint.quantity) AS quantity,
        count(DISTINCT ma_tx_mint.id) AS mint_or_burn_count,
        max(tx_metadata.id) AS tx_metadata_id,
        min(tx.id) AS tx_id
    FROM
        multi_asset
        JOIN ma_tx_mint ON ma_tx_mint.ident = multi_asset.id
        JOIN tx ON tx.id = ma_tx_mint.tx_id
        JOIN tx_metadata ON tx_metadata.tx_id = ma_tx_mint.tx_id
    WHERE
        tx_metadata.key IN(721)
        AND multi_asset.policy = decode(':policy:', 'hex')
    GROUP BY
        multi_asset.id) a
    JOIN tx_metadata ON tx_metadata.id = a.tx_metadata_id;

```

example response:
```json
  {
    "asset_name": "Alien10",
    "fingerprint": "asset1apexy50jyymhk2rah04wwfe6vjmd025kzfpcju",
    "quantity": 1,
    "mint_or_burn_count": 1,
    "tx_id": 59101954,
    "json": "{\"3270d31cb0803a014924e186d1f0b672ccff0ecb9f6d4b4e2709b301\": {\"Fight10\": {\"name\": \"Fight #10\", \"type\": \"image/png\", \"files\": [{\"src\": [\"ipfs://bafkreicbhq52ngs4ppn6skzgyymkujl5rnlhoqfxyuz7bszflfgoyp4\", \"gbe\"], \"name\": \"Fight\", \"mediaType\": \"image/png\"}], \"image\": [\"ipfs://bafkreicbhq52ngs4ppn6skzgyymkujl5rnlhoqfxyuz7bszflfgoyp4\", \"gbe\"], \"traits\": {\"Hunter\": \"ZombieHunter03465\", \"Zombie\": \"ZombieChains03467\", \"Hunter KO\": \"false\", \"Zombie KO\": \"true\", \"Background\": \"Serenity\", \"Fight Winner\": \"Hunter\", \"Hunter Record\": \"001-000\", \"Zombie Record\": \"000-001\", \"Hunter Life Bar\": \"100\", \"Zombie Life Bar\": \"0\"}, \"Project\": \"Zombie Fight Club\", \"twitter\": \"https://twitter.com/ZombieChains\", \"website\": \"https://zombiechains.io/\", \"copyright\": \"2022 Zombie Chains\"}}, \"4db36a48c088879b67612abea7236a2476d38d04d51e29df240eb007\": {\"Alien10\": {\"name\": \"Alien #10\", \"type\": \"image/png\", \"files\": [{\"src\": [\"ipfs://bafkreifksmndnjwq5rbjltypwr5nmg32pg6cfbecum4wlfr3hiniojk\", \"qhe\"], \"name\": \"Alien\", \"mediaType\": \"image/png\"}], \"image\": [\"ipfs://bafkreifksmndnjwq5rbjltypwr5nmg32pg6cfbecum4wlfr3hiniojk\", \"qhe\"], \"traits\": {\"Hat\": \"Headphones\", \"Eyes\": \"Normal\", \"Hand\": \"ZFilesFolder\", \"Skin\": \"Red\", \"Mouth\": \"Lips\", \"Clothing\": \"Dork\", \"Background\": \"Orange\"}, \"Project\": \"Zombie Fight Club Aliens\", \"twitter\": \"https://twitter.com/ZombieChains\", \"website\": \"https://zombiechains.io/\", \"copyright\": \"2022 Zombie Chains\"}}}"
  }
```
