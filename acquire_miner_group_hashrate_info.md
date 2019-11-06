# Acquire Miner Group Hashrate Info

- Description: Acquire a miner group's realtime hashrate

- Request Method: GET

- Request Path: [/res/openapi/v1/hashrate/group/{group_id}](https://pool.viabtc.com/res/openapi/v1/hashrate/group/{group_id})

- Signature Required: No

```
{
  "code": 0,
  "data": {
    "active_workers": 2,
    "coin": "BTC",
    "group_id": 14,
    "group_name": "group1",
    "hashrate_10min": "505775348776",
    "hashrate_1hour": "313971653709",
    "hashrate_24hour": "0",
    "reject_rate": "0",
    "total_workers": 2
  },
  "message": "OK"
}
```