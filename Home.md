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
    },
    "items": [{
        // children clauses
    }]
}
```
* "_condition_" supports "**and**", "**or**"
* "_operator_" supports "**=**", "**<>**", "**>**", "**>=**", "**<**", "**<=**", "**like**", "**not like**"
* "_exfuc_" supports "**isnull**", "**pyszm**"