`POST /authenticate_player`

`200 OK`

***

`GET /player`

```
{
    "statistics": {
        "best": 500,
        "worst": -5000,
        "average": 200
    },
    "transactions": [
        {
            "date": "2019-04-03T02:13:37+0000",
            "amount": 200,
            "balance": 300
        },
        {
            "date": "2019-03-27T02:13:37+0000",
            "amount": -100,
            "balance": 100
        },
        {
            "date": "2019-03-27T02:13:37+0000",
            "amount": 100,
            "balance": 200
        },
        {
            "date": "2019-03-20T02:13:37+0000",
            "amount": 100,
            "balance": 100
        }
    ]
}
```

***

`POST /transactions`

`200 OK`