## v0.0.2 (12/08/2012)
* ElasticSearch dependency is now optional, please ensure to add it to use QueryBuilder and Settings.
* QueryBuilder usage is changed as 
```java
Search search = new Search(Search.createQueryWithBuilder(queryBuilder.toString()));
```
due to make ElasticSearch dependency optional.
* Jest http client supports execution of action with non blocking IO asynchronously.
* If it is enabled, Jest now discovers nodes with Nodes API [issue/2](https://github.com/searchbox-io/Jest/issues/2).
```java
clientConfig.getClientFeatures().put(ClientConstants.DISCOVERY_ENABLED, true);      //boolean
clientConfig.getClientFeatures().put(ClientConstants.DISCOVERY_FREQUENCY, 1l);      //long
clientConfig.getClientFeatures().put(ClientConstants.DISCOVERY_FREQUENCY_TIMEUNIT, TimeUnit.MINUTES); ```
```
* Sorting support added to Search API [pull/5](https://github.com/searchbox-io/Jest/pull/5). Thanks to [raymanrt](https://github.com/raymanrt)
* Index Exits API is implemented. Thanks to [hlassiege](https://github.com/hlassiege)
* While fetching search results as POJOS, if result of search request "_source" does not contains @JestId field, this marked field's value will be "_id". [Issue/7](https://github.com/searchbox-io/Jest/issues/7)
* List of POJOS can be indexed via bulk api.
```java
Bulk bulk = new Bulk("twitter", "tweet");
Article article1 = new Article("tweet1");
Article article2 = new Article("tweet1");
bulk.addIndexList(Arrays.asList(article1, article2););
client.execute(bulk);
```