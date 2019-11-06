# Acquire Observer List

- Description: Acquire observer list

- Request Method: GET

- Request Path: [/res/openapi/v1/account/observer](https://pool.viabtc.com/res/openapi/v1/account/observer)

- Signature Required: No

- Request Parameter:

| name | type | required | description |
| --- | --- | --- | --- |
| page | int | no | page number |
| limit | int | no | return amount, default: 50 |

- Response:

```
{
  "code": 0,
  "count": 2,
  "curr_page": 1,
  "data": [
    {
      "id": 55,
      "user_id": 23,
      "name": "ob1",
      "access_key": "87920fce6b25bcdc6fb86922b935609e",
      "create_time": 1548242387
    },
    {
      "id": 56,
      "user_id": 23,
      "name": "ob2",
      "access_key": "c5620fcf4b25bcdc6f568923b9306e87",
      "create_time": 1548242388
    }
  ],
  "has_next": false,
  "total": 2,
  "total_page": 1,
  "message": "OK"
}
```