
## The log route:

The log route `api/log/addLogEntry` accepts a `request.body` in a specific format, with the `userID`, a `keyword`(a specific set of strings that trigger an action) and a `timestamp`, in the **ISO format**, as well as particular additional parameters, documented below.

### Food Entry
For a new food entry into the log, the `request.body` should be structured as follows:


```json
{
"userID": "USERIDHERE",
"keyword": "food",
"timestamp": "2024-04-04T22:38:21Z"
"food": [
 "foodID": "NAME OF FOOD",
]

}
```

If the foodID cannot be found, then the request will fail, *unless* a food name is also specified. 

### Water Entry

For a new water entry into the log, the `request.body` should be structured as follows, noting the `waterQuantity` is defined in millilitres:


```json
{
"userID": "USERIDHERE",
"keyword": "water",
"timestamp": "2024-04-02T22:38:21Z"
"water": [
 "waterQuantity": 500
]

}
```