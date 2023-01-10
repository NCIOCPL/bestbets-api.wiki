# Best Bets Display

## Get by ID

```
GET /bestbets_live_v1/categorydisplay/36268
```

# Best Bets Match

## Match up to `n` tokens

```
GET /bestbets_live_v1/_search
{
    "query" : {
        "bool": {
            "must": [
                {"range": {"tokencount": {"lte": 4}}},
                {"term": {"is_exact": 0}},
                {"term": {"language": "en"}},
                {"match": {"synonym": {"query": "tumor", "minimum_should_match": 4}}}
            ]
        }
    },
    "size": 10000
}
```

## Up to `n` tokens OR exact match

```
GET /bestbets_live_v1/_search
{
    "query" : {
        "bool": {
            "should": [
                {
                    "bool": {
                        "must": [
                            {"range": {"tokencount": {"lte": 5}}},
                            {"term": {"is_exact": 0}},
                            {"term": {"language": "en"}},
                            {"match": {"synonym": {"query": "Time to End Cancer as We Know It", "minimum_should_match": 5}}}
                        ]
                    }
                },
                {
                    "bool": {
                        "must": [
                            {"term": {"tokencount": 5}},
                            {"term": {"is_exact": 1}},
                            {"term": {"language": "en"}},
                            {"match": {"synonym": {"query": "Time to End Cancer as We Know It", "minimum_should_match": 5}}}
                        ]
                    }
                }
            ]
        }
    },
    "size": 10000
}```
