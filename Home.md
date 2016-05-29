Welcome to the DQuery wiki!

The full query clause format:
------------
```javascript
{
    "operator": "like",
    "condition": "or",
    "value": "YUN",
    "fieldname": "cusname",
    "exfuc": {
        "name": "isnull",
        "params": ["bYUNb"]
    }
}
```