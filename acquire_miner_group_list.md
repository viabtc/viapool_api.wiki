# Acquire Miner Group List

- Description: Acquire miner groups realtime hashrate

- Request Method: GET

- Request Path: [/res/openapi/v1/account/group](https://pool.viabtc.com/res/openapi/v1/account/group)

- Signature Required: No

- Request Parameter:

| name | type | required | description |
| --- | --- | --- | --- |
| coin | string | yes | coin type |

```
{
  "code": 0,
  "data": [
    {
      "active_workers": 0,      # count of active miners
      "group_id": null,         # group id. The id of default group is null.
      "group_name": null,       # group name. The name of default group is null.
      "total_workers": 0,       # count of miners
      "unactive_workers": 0     # count of unactive miners
    },
    {
      "active_workers": 0,
      "group_id": 42,
      "group_name": "group1",
      "total_workers": 0,
      "unactive_workers": 0
    }
  ],
  "message": "OK"
}