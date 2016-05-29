Welcome to the DQuery wiki!

The full query clause format:
------------
```javascript
{
    "condition": "or",
    "fieldname": "cusname",
    "operator": "like",
    "value": "YUN",
    "exfuc": {
        "name": "isnull",
        "params": ["bYUNb"]
    }
}
```