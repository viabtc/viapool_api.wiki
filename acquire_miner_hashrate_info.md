# Acquire Miner Hashrate Info

- Description: Acquire a miner's realtime hashrate

- Request Method: GET

- Request Path: [/res/openapi/v1/hashrate/worker/{worker_id}](https://www.viabtc.com/res/openapi/v1/worker/{worker_id})

- Signature Required: No

- Response:

```
{
  "code": 0,
  "data": {
    "coin": "BTC",
    "group_id": 14,
    "group_name": "group1",
    "hashrate_10min": "747667906887",
    "hashrate_1hour": "124611317814",
    "hashrate_24hour": "0",
    "last_active": 1545811500,
    "reject_rate": "0",
    "worker_id": 369,
    "worker_name": "1x1",
    "worker_status": "active"
  },
  "message": "OK"
}
```