
## The log route:

The log route `api/log/addLogEntry` accepts a `request.body` in a specific format, with the `userID`, a `keyword`(a specific set of strings that trigger an action) and a `timestamp`, in the **ISO format**, as well as particular additional parameters, documented below.

### Food Entry
For a new food entry into the log, the `request.body` should be structured as follows:


```json
{
    "userID": "USERID",
    "timestamp": "2024-04-01T22:38:21Z",
    "keyword": "food",
    "food": {
        "name": "Macaroni",
        "foodQuantity": 140,
        "calcium": 14,
        "carbohydrates": 41,
        "fat": 762,
        "fibre": 3.4,
        "iron": 1.1,
        "potassium": 0,
        "protein": 8.5,
        "sodium": 4.5,
        "sugar": 1.1,
        "vitamins": 1
    }
}
```

If the foodID cannot be found, then the request will fail, *unless* a food name is also specified. 

### Water Entry

For a new water entry into the log, the `request.body` should be structured as follows, noting the `waterAmount` is defined in millilitres:


```json
{
    "userID": "USERID",
    "timestamp": "2024-04-01T22:38:21Z",
    "keyword": "water",
    "water": {
        "waterAmount": 500
    }
}
```

### Symptom Entry

For a new symptom log, the `request.body` should be structured as below:
```json
{
    "userID": "USERID",
    "timestamp": "2024-04-01T22:38:21Z",
    "keyword": "symptom",
    "symptom": {
        "name": "NAME OF SYMPTOM",
        "intensity": 6
    }
}
```

