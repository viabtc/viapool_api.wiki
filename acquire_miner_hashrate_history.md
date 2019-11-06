# Acquire Miner Hashrate History

- Description: Acquire miner hashrate history

- Request Method: GET

- Request Path: [/res/openapi/v1/hashrate/worker/{worker_id}/history](https://pool.viabtc.com/res/openapi/v1/hashrate/worker/{worker_id}/history)

- Signature Required: No

- Request Parameter:

| name | type | required | description |
| --- | --- | --- | --- |
| coin | string | yes | coin type |
| start_date | string | no | start date，such as 2019-01-24 |
| end_date | string | no | end date |
| utc | bool | no | true/false, default: false |
| page | int | no | page number |
| limit | int | no | return amount, default: 50 |

- Response:

```
{
  "code": 0,
  "data": {
    "count": 2,
    "curr_page": 1,
    "data": [
      {
        "coin": "BTC",
        "date": "2018-07-11",
        "hashrate": "10333373168",
        "reject_rate": "0"
      },
      {
        "coin": "BTC",
        "date": "2018-07-10",
        "hashrate": "7788207363",
        "reject_rate": "0"
      }
    ],
    "has_next": false,
    "total": 2,
    "total_page": 1
  },
  "message": "OK"
}
```