Given a `:stake_addr:` get the assets it currently holds.

```sql
select * from assets_at_stake_addr('stake1u8dvv2st3z9pk38mkeu39kmuqnwmuchxmxavewzq8juun6cskuqyv');
```

example response:
```json
  {
    "fingerprint": "asset17nam7vekwprk82zyq23a8swzz2dv2n3ac88585",
    "asset_name": "EARTHQUAKE",
    "policy_str": "27eee19588c997ca54d3137f64afe55a18dfcf9062fa83a724bf2357",
    "asset_metadata": "{\"name\": \"Earthquake\", \"files\": [{\"src\": \"ipfs://QmemXF5kApmxe7R7TRJXcYozke5kUerh21ZTEmRNNNehA4\", \"mediaType\": \"image/png\"}], \"image\": \"ipfs://QmemXF5kApmxe7R7TRJXcYozke5kUerh21ZTEmRNNNehA4\", \"ticker\": \"EARTHQUAKE\", \"website\": \"https://cardanolands.com/\", \"attributes\": {\"recipe\": [\"ENERGY\", \"ENERGY\", \"EARTH\", \"EARTH\"], \"inventor\": \"stake1uy7gezs5ya5vzmvr5gd0c7e6vdrfl80xjq6d8yc2ef5djwg4tqv05\"}, \"description\": \"Craftable Element of CardanoLands Universe\"}"
  }
```

```sql
SELECT to_jsonb(assets_at_stake_addr('stake1u8dvv2st3z9pk38mkeu39kmuqnwmuchxmxavewzq8juun6cskuqyv'));
```

example response:
```json
  {
    "to_jsonb": "{\"asset_name\": \"EARTHQUAKE\", \"policy_str\": \"27eee19588c997ca54d3137f64afe55a18dfcf9062fa83a724bf2357\", \"fingerprint\": \"asset17nam7vekwprk82zyq23a8swzz2dv2n3ac88585\", \"asset_metadata\": {\"name\": \"Earthquake\", \"files\": [{\"src\": \"ipfs://QmemXF5kApmxe7R7TRJXcYozke5kUerh21ZTEmRNNNehA4\", \"mediaType\": \"image/png\"}], \"image\": \"ipfs://QmemXF5kApmxe7R7TRJXcYozke5kUerh21ZTEmRNNNehA4\", \"ticker\": \"EARTHQUAKE\", \"website\": \"https://cardanolands.com/\", \"attributes\": {\"recipe\": [\"ENERGY\", \"ENERGY\", \"EARTH\", \"EARTH\"], \"inventor\": \"stake1uy7gezs5ya5vzmvr5gd0c7e6vdrfl80xjq6d8yc2ef5djwg4tqv05\"}, \"description\": \"Craftable Element of CardanoLands Universe\"}}"
  }
```