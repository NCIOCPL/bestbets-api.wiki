The Best Bets API has a single entry point at: `/BestBets/{collection}/{language}/{term}`

Where:
* **`{collection}`** Is the document collection to search. Valid values are `live` and `preview`.
* **`{language}`** is the language of the search. Valid values are `en` (English) and `es` (Spanish).
* **`{term}`** is the term to find "Best Bets" for.

The `BestBetsController` makes use of a set of three additional components: the _Match_, _Token Analyzer_, and _Display_ services.

At a very high level, the controller removes all punctuation from the search term and then uses the match service to find a list of category IDs matching it. Next, the controller uses the display service to retrieve each category's display details.

The match service makes use of the token analyzer service to find the number of tokens in the search term (the token analyzer does this by invoking Elasticsearch's analysis mechanism).

```mermaid

flowchart
  controller -->|"Get category ID(s)"| match[Match Service] -->|Get token count| analyzer[Analyzer Service] --> ESA[/Elasticsearch Analyzer/]
                 match                --->|Get matching synonyms| ES
  controller -->|Get categories| display[Display Service] --->                    ES[(Elasticsearch)]

```

An implementation detail which impacts the design of the display service is that the controller potentially makes _multiple_ asynchronous calls to the display service, one for each category ID returned by the match service.

## Match Service

The public interface to the Match service is composed of a single `GetMatches` method which retrieves a list of category IDs.

Internally, the match service uses the token analyzer service to determine the number of tokens in the search string. This becomes the maximum number of tokens to match.

The match service then makes one or more queries Elasticsearch to find all `synonyms` documents which match the search term and have up to maximum number of tokens. That is, one query for each number from one up to the maximum number of tokens. Documents having the exact number of tokens are also required to have their `is_exact` field set to `1`.

After the `synonyms` documents have been retrieved, they are filtered to remove any where the document's `is_negated` field is set to true. (A "Don't match for this term" synonym. [Is this an antonym?])

After this filtering, the remaining category IDs are returned to the caller.


## Token Analyzer Service

The public interface to the token analyzer service is composed of a single `GetTokenCount` method which takes a search collection and search term as inputs and returns the number of tokens in the term.

The number of tokens is determined by calling the Elasticsearch analyzer service, specifying the `nostem` analyzer (defined in the [index settings](https://github.com/NCIOCPL/bestbets-loader/blob/develop/es-mappings/settings.json#L19-L30)). The number of tokens returned by the analyzer service is returned with no further processing.

## Display Service

The public interface to the display service is composed of a single `GetBestBetForDisplay` method which takes a search collection and a single category ID as inputs and returns a list of corresponding display objects.

The display document is retrieved via a single `GET` operation based on its ID and using the search collection to choose the index.
 