The Best Bets API has a single entry point at: `/BestBets/{collection}/{language}/{term}`

Where:
* **`{collection}`** Is the document collection to search. Valid values are `live` and `preview`.
* **`{language}`** is the language of the search. Valid values are `en` (English) and `es` (Spanish).
* **`{term}`** is the term to find "Best Bets" for.

The `BestBetsController` makes use of a set of three additional components: the _Match_, _Token Analyzer_, and _Display_ services.

At a very high level, the controller calls the match service to find a list of category IDs matching a search term and then uses the display service to retrieve each category's display details. The match service makes use of the token analyzer to find the number of tokens in the search term (the token analyzer does this by invoking Elasticsearch's analysis mechanism).

```mermaid

flowchart
  controller -->|"Get category ID(s)"| match[Match Service] -->|Get token count| analyzer[Analyzer Service] --> ESA[/Elasticsearch Analyzer/]
                 match                --->|Get matching synonyms| ES
  controller -->|Get categories| display[Display Service] --->                    ES[(Elasticsearch)]

```