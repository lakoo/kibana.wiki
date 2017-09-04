Based on kibana 5.5.1, support reversed nested, nested and children aggregation in visualize buckets.

[[https://github.com/mckingho/kibana/blob/373c1427f29d59cc24ef95809a27896f43aa8c3a/docs/wiki/nested_ui.png]]

# Revered nested Aggregation

Check the box.

Example: under a nested object, bucket field is `tag`. Request:
```
        "agg_3": {
          "reverse_nested": {},
          "aggs": {
            "3": {
              "terms": {
                "field": "tags",
                "size": 5,
                "order": {
                  "_count": "desc"
                }
              }
            }
          }
        }
```

# Children Aggregation

Add/Delete child and specify type name.

Example: add child type `answer`. Request:
```
  "aggs": {
    "agg_2": {
      "children": {
        "type": "answer"
      },
      "aggs": {
        "2": {
          "terms": {
            "field": "owner.display_name.keyword",
            "size": 5,
            "order": {
              "_count": "desc"
            }
          }
        }
      }
    }
  }
```

# Nested Aggregation

Set/Increment/Decrement nested level.

Example: set 1 in nested in a bucket with field `resellers.price`. Request:
```
  "aggs": {
    "agg_2": {
      "nested": {
        "path": "resellers"
      },
      "aggs": {
        "2": {
          "terms": {
            "field": "resellers.price",
            "size": 5,
            "order": {
              "_count": "desc"
            }
          }
        }
      }
    }
  }
```