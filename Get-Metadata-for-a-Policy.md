Get metadata given a `:policy:`

```sql
SELECT
    json
FROM
    multi_asset
    LEFT JOIN ma_tx_mint ON multi_asset.id = ma_tx_mint.ident
    LEFT JOIN tx ON ma_tx_mint.tx_id = tx.id
    LEFT JOIN tx_metadata ON tx_metadata.tx_id = ma_tx_mint.tx_id
WHERE
    policy = decode(':policy:', 'hex')
ORDER BY
    multi_asset.id;
```

example response:

```json
  {
    "json": "{\"3270d31cb0803a014924e186d1f0b672ccff0ecb9f6d4b4e2709b301\": {\"Fight9\": {\"name\": \"Fight #9\", \"type\": \"image/png\", \"files\": [{\"src\": [\"ipfs://bafkreidnjvmssmngw3xhqpqaj33pjwpk37yxe5lbncyubwm7dcnnh6s\", \"upi\"], \"name\": \"Fight\", \"mediaType\": \"image/png\"}], \"image\": [\"ipfs://bafkreidnjvmssmngw3xhqpqaj33pjwpk37yxe5lbncyubwm7dcnnh6s\", \"upi\"], \"traits\": {\"Hunter\": \"ZombieHunter09639\", \"Zombie\": \"ZombieChains00067\", \"Hunter KO\": \"false\", \"Zombie KO\": \"false\", \"Background\": \"ConcreteJungle\", \"Fight Winner\": \"Hunter\", \"Hunter Record\": \"001-000\", \"Zombie Record\": \"000-001\", \"Hunter Life Bar\": \"40\", \"Zombie Life Bar\": \"20\"}, \"Project\": \"Zombie Fight Club\", \"twitter\": \"https://twitter.com/ZombieChains\", \"website\": \"https://zombiechains.io/\", \"copyright\": \"2022 Zombie Chains\"}}, \"4db36a48c088879b67612abea7236a2476d38d04d51e29df240eb007\": {\"Alien9\": {\"name\": \"Alien #9\", \"type\": \"image/png\", \"files\": [{\"src\": [\"ipfs://bafkreic34fucad65k4nvzpxcbthxs5n46ysnhv6w7poy6237xawtelx\", \"mea\"], \"name\": \"Alien\", \"mediaType\": \"image/png\"}], \"image\": [\"ipfs://bafkreic34fucad65k4nvzpxcbthxs5n46ysnhv6w7poy6237xawtelx\", \"mea\"], \"traits\": {\"Hat\": \"Antennas\", \"Eyes\": \"Spider\", \"Hand\": \"Backhand\", \"Skin\": \"Grey\", \"Mouth\": \"Tongue\", \"Clothing\": \"Area51\", \"Background\": \"Green\"}, \"Project\": \"Zombie Fight Club Aliens\", \"twitter\": \"https://twitter.com/ZombieChains\", \"website\": \"https://zombiechains.io/\", \"copyright\": \"2022 Zombie Chains\"}}}"
  }
```
