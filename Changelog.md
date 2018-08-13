## >= v6.3.1
 * Jest for ES6.

Status | ES API | Jest API | Notes
--- | --- | --- | ---
**CHANGED** | [Create Index](https://www.elastic.co/guide/en/elasticsearch/reference/current/indices-create-index.html) | `CreateIndex` | Now there exist separate methods for setting `aliases`, `mappings` and `settings`. Adding a `payload` ignores all other fields. These fields can be added as Map Objects or Strings. 
**CHANGED** | [Index](https://www.elastic.co/guide/en/elasticsearch/reference/current/docs-index_.html) | `AbstractDocumentTargetedAction` | Document `id` is no longer encoded while creating documents. Now, you should encode the `id` before indexing the document.

## >= v6.3.0
 * First Jest version available for ES6.

Status | ES API | Jest API | Notes
--- | --- | --- | ---
**REMOVED** | [Percolator](https://www.elastic.co/guide/en/elasticsearch/reference/5.6/search-percolate.html) | `Percolator` | Removed due to deprecation, instead use the [Percolate Query](https://www.elastic.co/guide/en/elasticsearch/reference/6.3/query-dsl-percolate-query.html).
**REMOVED** | [Suggest](https://www.elastic.co/guide/en/elasticsearch/reference/2.4/search-suggesters.html) | `Suggest` | Removed due to deprecation, instead use the [Suggesters](https://www.elastic.co/guide/en/elasticsearch/reference/6.3/search-suggesters.html).
**REMOVED** | [Field Stats](https://www.elastic.co/guide/en/elasticsearch/reference/5.6/search-field-stats.html) | `Field Stats`  | [Field Stats](https://www.elastic.co/guide/en/elasticsearch/reference/5.6/search-field-stats.html) is deprecated and removed, use [Field Capabilities](https://www.elastic.co/guide/en/elasticsearch/reference/6.3/search-field-caps.html) instead.
**CHANGED** | [Analyze](https://www.elastic.co/guide/en/elasticsearch/reference/6.3/indices-analyze.html) | `Analyze` | Requests to `_analyze` does not take `analyzer` type as a parameter anymore, pass the `analyzer` type in request body instead. Analyzers must have a `text` field now. Analyzers now accept multiple filters.
**CHANGED** | [Scripting](https://www.elastic.co/guide/en/elasticsearch/reference/6.3/modules-scripting.html) | `AbstractStoredScript` | Requests to `_scripts` does not take `lang` as the parameter anymore, specify the `lang` in the body instead. 

* :satellite: Dependency version upgrades:
 
  Component | Old Version | New Version
  --- | --- | ---
  *Test Scope* ||
  Elasticsearch | 5.3.2 | 6.3.1
  Lucene | 6.4.2 | 7.3.1

* :sparkles: Improvements:
* Default scripting language is set to `PAINLESS` in order to reflect the ES6 default scripting language.

## >= v5.3.4

Status | ES API | Jest API | Notes
--- | --- | --- | ---
**CHANGED** | [Create Index](https://www.elastic.co/guide/en/elasticsearch/reference/5.3/indices-create-index.html) | `CreateIndex` | Now there exist separate methods for setting `aliases`, `mappings` and `settings`. Adding a `payload` ignores all other fields. These fields can be added as Map Objects or Strings. 
**CHANGED** | [Index](https://www.elastic.co/guide/en/elasticsearch/reference/5.3/docs-index_.html) | `AbstractDocumentTargetedAction` | Document `id` is no longer encoded while creating documents. Now, you should encode the `id` before indexing the document.

## >= v2.0.1
 * Please see the git log

## >= v1.0.1
 * Please see the git log
 * :satellite: Dependency version upgrades:
 
  Component | Old Version | New Version
  --- | --- | ---
  *Compile Scope* | |
  Elasticsearch | 1.7.1 | 1.7.5
  HttpClient | 4.5.1 | 4.5.2
  Guava | 18.0 | 19.0
  Gson | 2.4 | 2.6.2
  *Plugin Scope* | |
  Surefire | 2.19 | 2.19.1

## v2.0.0 (15/11/2015)
* First version that is compatible with _Elasticsearch 2.0.0_!
* Huge thanks to [andrejserafim](https://github.com/andrejserafim) for taking the initiative for the update to es-2.0.0.
* **[BREAKING CHANGES since Jest v1.0.0]** :warning:

Status | ES API | Jest API | Notes
--- | --- | --- | ---
**REMOVED** | [More Like This](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-more-like-this.html) | `MoreLikeThis` | Removed in 2.0, instead use the [More Like This Query](https://www.elastic.co/guide/en/elasticsearch/reference/2.0/query-dsl-mlt-query.html).
**REMOVED** | [Facets](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-facets.html) | `Facet` `DateHistogramFacet` `FilterFacet` `GeoDistanceFacet` `HistogramFacet` `QueryFacet` `RangeFacet` `StatisticalFacet` `TermsFacet` `TermsStatsFacet` `SearchResult.getFacets()` | Facets are deprecated and removed. You are encouraged to migrate to [aggregations](https://www.elastic.co/guide/en/elasticsearch/reference/2.0/search-aggregations.html) instead.
**REMOVED** | [Index Status](https://www.elastic.co/guide/en/elasticsearch/reference/current/indices-status.html) | `Status` | The index _status API has been replaced with the [Indices Stats](https://www.elastic.co/guide/en/elasticsearch/reference/2.0/indices-stats.html) and [Indices Recovery](https://www.elastic.co/guide/en/elasticsearch/reference/2.0/indices-recovery.html) APIs.
**REMOVED** | [Search Type](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-request-search-type.html) | `SearchType.FS_QUERY_AND_FETCH` `SearchType.QUERY_AND_FETCH` | These 2 search types are removed from ES API and from the Jest SearchType enum.
**CHANGED** | [Analyze](https://www.elastic.co/guide/en/elasticsearch/reference/1.7/indices-analyze.html) | `Analyze.Builder.source(Object)` | Replaced with `Analyze.Builder.text(String / Collection<? extends String>)`
**WARNING** | [Delete By Query](https://www.elastic.co/guide/en/elasticsearch/reference/current/docs-delete-by-query.html) | `DeleteByQuery` | [API replaced with a plugin in 2.0](https://www.elastic.co/blog/core-delete-by-query-is-a-plugin). We are keeping the action class in Jest because it works with the plugin.

* :satellite: Dependency version upgrades:
 
  Component | Old Version | New Version
  --- | --- | ---
  *Test Scope* ||
  [Elasticsearch](http://mvnrepository.com/artifact/org.elasticsearch/elasticsearch) | 1.7.1 | 2.0.0
  [Elasticsearch Delete By Query plugin](http://mvnrepository.com/artifact/org.elasticsearch.plugin/delete-by-query) | - | 2.0.0
  Lucene | 4.10.4 | 5.2.1
  Randomized Testing | 2.1.14 | 2.1.16

## v1.0.0 (15/11/2015)
* :sparkles: Improvements:
 * Lazy instantiate socket factories, route planners and session strategies in `HttpClientConfig.Builder`.  ([#252](https://github.com/searchbox-io/Jest/pull/252) - [poblish](https://github.com/poblish) & [35d5617](https://github.com/searchbox-io/Jest/commit/35d561780dc7fe50d82c5c42d6b75af053cb57af))
 * Overall cleanup of poms, imports and unnecessary casts in equals methods. ([#249](https://github.com/searchbox-io/Jest/pull/249) - [nicoruti](https://github.com/nicoruti))
* :rocket: New features:
 * Added `JestResult.getSourceAsString()` method that returns the `source` element in response JSON as raw string. ([#249](https://github.com/searchbox-io/Jest/pull/249) - [nicoruti](https://github.com/nicoruti))
* :hankey: Bug fixes:
 * Fixed the case where `MultiSearch` action was erroneously wrapping individual search bodies in `query` elements. ([#245](https://github.com/searchbox-io/Jest/issues/245) - [hlassiege](https://github.com/hlassiege) & [2bc7afc](https://github.com/searchbox-io/Jest/commit/2bc7afc98e5ef3f23e61e5a27b749a70c79f92ce) & [97b4cf4](https://github.com/searchbox-io/Jest/commit/97b4cf46871f010c4a45efd10071982b57a1041a))
* :satellite: Dependency version upgrades:
 
  Component | Old Version | New Version
  --- | --- | ---
  *Compile Scope* ||
  [Apache HttpCore](http://mvnrepository.com/artifact/org.apache.httpcomponents/httpcore) | 4.4.1 | 4.4.4
  [Apache HttpClient](http://mvnrepository.com/artifact/org.apache.httpcomponents/httpclient) | 4.5 | 4.5.1
  [Apache HttpAsyncClient](http://mvnrepository.com/artifact/org.apache.httpcomponents/httpasyncclient) | 4.1 | 4.1.1
  [GSON](http://mvnrepository.com/artifact/com.google.code.gson/gson) | 2.3.1 | 2.4
  [SLF4J API](http://mvnrepository.com/artifact/org.slf4j/slf4j-api) | 1.7.12 | 1.7.13
  [SLF4J Android Binding](http://mvnrepository.com/artifact/org.slf4j/slf4j-android) | 1.7.12 | 1.7.13
  *Plugins* ||
  [Surefire](http://mvnrepository.com/artifact/org.apache.maven.plugins/maven-surefire-plugin) | 2.18.1 | 2.19
  [Coveralls](http://mvnrepository.com/artifact/org.eluder.coveralls/coveralls-maven-plugin) | 3.1.0 | 4.0.0


## v0.1.7 (16/08/2015)
* :sparkles: Improvements:
 * Replaced `HashMap` instances with `LinkedHashMap` for element order preservation and predictability (where it matters) - [bd7c793](https://github.com/searchbox-io/Jest/commit/bd7c793c7da5cda145620890ee2351473a9f3ed5).
 * Added fields `index`, `type` and `score` to `SearchResult.Hit`. ([#218](https://github.com/searchbox-io/Jest/pull/218)) - [sunilalmond](https://github.com/sunilalmond)
 * Added `responseCode` field to `JestResult` which returns the HTTP response code received from server - [4f04175](https://github.com/searchbox-io/Jest/commit/4f04175225a878032bcc42fd002c737a0ceb1fe6).
 * **[BREAKING CHANGE]** :warning: All action class constructors are now in `protected` access level. Classes that were previously on `public` level: `Health`, `NodesHotThreads`, `NodesInfo`, `NodesShutdown`, `NodesStats`, `State`, `Bulk`, `Count`, `DeleteByQuery`, `MultiGet`, `MultiSearch`, `Percolate`, `SearchScroll`, `Analyze`, `ClearCache`, `CloseIndex`, `CreateIndex`, `DeleteIndex`, `IndicesExists`, `OpenIndex`, `DeleteMapping`, `PutMapping`, `DeleteTemplate`, `PutTemplate`, `GetTemplate`, `TemplateAction`.
 * Replaced `StringBuilder` with `+` string concatenation where appropriate. ([#222](https://github.com/searchbox-io/Jest/pull/222)) - [nitram509](https://github.com/nitram509)
 * Added `DocumentResult` class that provides access to `index`, `type` and `id` fields in the response which is returned by actions: `Delete`, `Explain`, `Get`, `Index`, `Update`. ([#221](https://github.com/searchbox-io/Jest/pull/221)) - [bartekbp](https://github.com/bartekbp)
* :rocket: New features:
 * `Bulk` action now returns a `BulkResult` which provides access to individual items in a bulk response. ([#208](https://github.com/searchbox-io/Jest/issues/208))
 * Added `CreateIndexedScript`, `DeleteIndexedScript` and `GetIndexedScript` actions for dealing with [indexed scripts](https://www.elastic.co/guide/en/elasticsearch/reference/current/modules-scripting.html). ([#213](https://github.com/searchbox-io/Jest/pull/213)) - [nitram509](https://github.com/nitram509)
 * Added support for [Cat API](https://www.elastic.co/guide/en/elasticsearch/reference/1.6/cat.html). ([#224](https://github.com/searchbox-io/Jest/pull/224)) - [bartekbp](https://github.com/bartekbp)
* :hankey: Bug fixes:
 * Fixed a bug which could cause a `NullPointerException` when `TermsAggregation` was used against an older Elasticsearch server version. ([#210](https://github.com/searchbox-io/Jest/pull/210)) - [VlasShatokhin](https://github.com/VlasShatokhin)
 * `Bulk` action now considers the `errors` field in response when reporting success. ([#208](https://github.com/searchbox-io/Jest/issues/208))
 * Async client now has all the config options (timeout, maxConn etc.) set on it correctly. ([#219](https://github.com/searchbox-io/Jest/issues/219))
 * Fixed faulty code that did not pass the connection timeout property to the HttpClient correctly.  ([#227](https://github.com/searchbox-io/Jest/issues/227)) - [gunnarmorling](https://github.com/gunnarmorling)
* :satellite: Dependency version upgrades:
 
  Component | Old Version | New Version
  --- | --- | ---
  *Compile Scope* ||
  [Apache HttpClient](http://mvnrepository.com/artifact/org.apache.httpcomponents/httpclient) | 4.4.1 | 4.5
  [SLF4J Android Binding](http://mvnrepository.com/artifact/org.slf4j/slf4j-android) | 1.6.1-RC1 | 1.7.12
  *Test Scope* ||
  [Elasticsearch](http://mvnrepository.com/artifact/org.elasticsearch/elasticsearch) | 1.5.2 | 1.7.1 
  [RandomizedTesting Randomized Runner](http://mvnrepository.com/artifact/com.carrotsearch.randomizedtesting/randomizedtesting-runner) | 2.1.11 | 2.1.14
  [Apache Groovy](http://mvnrepository.com/artifact/org.codehaus.groovy/groovy-all) | 2.4.0 | 2.4.4

## v0.1.6 (17/05/2015)
* :sparkles: Improvements:
 * Most `Action` implementations (with a payload) now have their own `equals` and `hashCode` implementations [#180](https://github.com/searchbox-io/Jest/issues/180) - [ce215ee](https://github.com/searchbox-io/Jest/commit/ce215ee389a58f01ec520b4fcc49ec14ffe15811).
 * Deserialization process no more swallows (parse) exceptions [#185](https://github.com/searchbox-io/Jest/pull/185) - [puszczyk](https://github.com/puszczyk).
 * **[BREAKING CHANGE]** :warning: Refactored internal server pool iteration logic - [4d6cd25](https://github.com/searchbox-io/Jest/commit/4d6cd258610f05491785b41d3ee479d3228b93d8).
    * `RoundRobinServerList` class and `ServerList` interface is removed.
    * In class `AbstractJestClient`, method `public LinkedHashSet<String> getServers()` is replaced by `protected int getServerPoolSize()` .
    * In class `AbstractJestClient`, method `public void setServers(ServerList list)` is removed.
    * In class `AbstractJestClient`, method `protected String getElasticSearchServer()` is renamed to `protected String getNextServer()`.
 * Android module _jest-droid_ is now using the official Apache Android port of the http client [httpclient-android](https://hc.apache.org/httpcomponents-client-4.3.x/android-port.html) instead of [httpclientandroidlib](https://code.google.com/p/httpclientandroidlib/) - ([#193](https://github.com/searchbox-io/Jest/issues/193)) [ee7938b](https://github.com/searchbox-io/Jest/commit/ee7938bca7ddab38874cac101c0fc58b9f35feab).
 * Internal logging implementation is now `slf4j-log4j12` binding instead of `log4j-slf4j`; this change has no effect to users - [bc3178a](https://github.com/searchbox-io/Jest/commit/bc3178a1a0be0a5706fd4f6470d4956544171b94).
 * `AbstractAction` can now handle *clean api* parameters (parameters that are passed to Elasticsearch as comma separated values within the URL) and regular HTTP parameters at the same time for a single request/action - [a607910](https://github.com/searchbox-io/Jest/commit/a607910bcf63bda509842ae6a2eca49ad74a3ea4). Due to this refactor, clean api actions `NodesInfo`, `NodesStats`, and `State` had some **[BREAKING CHANGE]**s:
   * Optional field selector methods in builders now do not take any parameters and are prefixed with `with` (i.e.: `NodesStats.Builder.jvm(boolean value)` is now `NodesStats.Builder.withJvm()`).
 * **[BREAKING CHANGE]** :warning: Removed obsolete methods from `AbstractAction`: `isValid`, `isBulkOperation`, `setBulkOperation`, `setCleanApi`.
 * Default URI scheme for discovered nodes can now be set when constructing the client via `ClientConfig.Builder.defaultSchemeForDiscoveredNodes(String scheme)` [#196](https://github.com/searchbox-io/Jest/issues/196).
 * Added copying constructors to result classes to make extending easier.
* :rocket: New features:
 * [Authentication](https://github.com/searchbox-io/Jest/tree/master/jest#authentication), [HTTP/SSL](https://github.com/searchbox-io/Jest/tree/master/jest#https--ssl) and [proxy](https://github.com/searchbox-io/Jest/tree/master/jest#proxy) usage is now directly supported through `HttpClientConfig`.
 * Aggregations in search responses is now supported [#146](https://github.com/searchbox-io/Jest/issues/146) - [cfstout](https://github.com/cfstout). 
 * It is now possible to retrieve [the sort value](http://www.elastic.co/guide/en/elasticsearch/guide/current/sorting-by-distance.html) of a hit in a search result [#188](https://github.com/searchbox-io/Jest/pull/188) - [edreyer](https://github.com/edreyer).
 * `DeleteMapping` action is implemented [#190](https://github.com/searchbox-io/Jest/pull/190) - [FrancoisThareau](https://github.com/FrancoisThareau).
 * `Suggest` action is implemented [#156](https://github.com/searchbox-io/Jest/pull/156) - [ldez](https://github.com/ldez) & [0a9c7a6](https://github.com/searchbox-io/Jest/commit/0a9c7a675a8e87423b22428608c675453b7f792a).
 * Cluster actions `UpdateSettings` and `GetSettings` are implemented - [e6bb9ad](https://github.com/searchbox-io/Jest/commit/e6bb9ad1ad59be7d7d54c4f6ffe24cf8934b3477). 
 * `SearchShards` action is implemented [#198](https://github.com/searchbox-io/Jest/issues/198).
 * Request compression can now be enabled via `ClientConfig.Builder.requestCompressionEnabled(boolean isRequestCompressionEnabled)`, the setting `http.compression` also needs to be set on the server side for this to work - [8577a09](https://github.com/searchbox-io/Jest/commit/8577a09f0040b7ab1ccccfdab78e7ee326a47c64).
* :hankey: Bug fixes:
 * `NodesInfo` action was using an undocumented way of passing requested info sections to Elasticsearch which is no longer supported - [2ea8c15](https://github.com/searchbox-io/Jest/commit/2ea8c1534b0685b779dd42bdd6892635ae49bf79).
* :satellite: Dependency version upgrades:
 
  Component | Old Version | New Version
  --- | --- | ---
  *Compile Scope* ||
  [Apache Commons Lang](http://mvnrepository.com/artifact/org.apache.commons/commons-lang3) | 3.3.2 | 3.4
  [Apache HttpAsyncClient](http://mvnrepository.com/artifact/org.apache.httpcomponents/httpasyncclient) | 4.0.2 | 4.1
  [Apache HttpClient](http://mvnrepository.com/artifact/org.apache.httpcomponents/httpclient) | 4.4 | 4.4.1
  [Apache HttpCore NIO](http://mvnrepository.com/artifact/org.apache.httpcomponents/httpcore-nio) | 4.4 | 4.4.1
  [SLF4J API Module](http://mvnrepository.com/artifact/org.slf4j/slf4j-api) | 1.7.10 | 1.7.12
  *Provided Scope* ||
  [SLF4J LOG4J 12 Binding](http://mvnrepository.com/artifact/org.slf4j/slf4j-log4j12) | 1.7.10 | 1.7.12
  *Test Scope* ||
  [Elasticsearch](http://mvnrepository.com/artifact/org.elasticsearch/elasticsearch) | 1.4.2 | 1.5.2 
  [Lucene Test Framework](http://mvnrepository.com/artifact/org.apache.lucene/lucene-test-framework) | 4.10.2 | 4.10.4 
  *Plugin Scope* ||
  [Maven Surefire Plugin](http://mvnrepository.com/artifact/org.apache.maven.plugins/maven-surefire-plugin) | 2.18 | 2.18.1 
  [Apache Maven Compiler Plugin](http://mvnrepository.com/artifact/org.apache.maven.plugins/maven-compiler-plugin) | 3.2 | 3.3  
  [Maven Release Plugin](http://mvnrepository.com/artifact/org.apache.maven.plugins/maven-release-plugin) | 2.5 | 2.5.2  
  [Apache Maven Javadoc Plugin](http://mvnrepository.com/artifact/org.apache.maven.plugins/maven-javadoc-plugin) | 2.10.1 | 2.10.3  
  [Coveralls Maven Plugin](http://mvnrepository.com/artifact/org.eluder.coveralls/coveralls-maven-plugin) | 3.0.1 | 3.1.0 
  [Mojo's Maven Plugin For Cobertura](http://mvnrepository.com/artifact/org.codehaus.mojo/cobertura-maven-plugin) | 2.6 | 2.7 

## v0.1.5 (08/02/2015)
* :sparkles: Improvements:
 * Minor structural refactor on `JestHttpClient`
 * Structural and assertion refactor on test classes
* :rocket: New features:
 * None :disappointed: 
* :hankey: Bug fixes:
 * Date format for the default Gson instance did not match the date format (ISO date) used in default Elasticsearch date field. ([#165](https://github.com/searchbox-io/Jest/issues/165))
 * When using `JestResult.getSourceAsObject()` method, `@JestId` annotated field on the returned object was not set if no field corresponding to `_id` was present in `source` data (e.g.: indexing was done without using class serialization flow in Jest). ([#142](https://github.com/searchbox-io/Jest/issues/142)) - [tomsen-san](https://github.com/tomsen-san)
* :satellite: Dependency version upgrades:
 
  Component | Old Version | New Version
  --- | --- | ---
  Elasticsearch | 1.3.4 | 1.4.2
  Lucene | 4.9.1 | 4.10.2
  Randomizedtesting | 2.1.6 | 2.1.11
  HttpCore | 4.3.3 | 4.4
  HttpClient | 4.3.6 | 4.4
  Slf4j | 1.7.7 | 1.7.10
  Mockito | 1.10.8 | 1.10.19


## v0.1.4 (14/12/2014)
* :sparkles: Improvements:
 * Added contribution guidelines & code of conduct.
 * Converted JSON serialization process of `Sort` inside `Search` from string building to Gson. ([dcf2807](https://github.com/searchbox-io/Jest/commit/dcf2807d258852c91c4ecba5b7ebaf9a199cd922))
 * **[BREAKING CHANGE]** :warning: Moved getFacets method from JestResult to SearchResult ([#160](https://github.com/searchbox-io/Jest/issues/160))
 * **[BREAKING CHANGE]** :warning: Removed some of the setters from `Doc` class:
    * `void setIndex(String index)` 
    * `void setType(String type)` 
    * `void setId(String id)` 
    * `void removeAllFields()` 
    * `boolean removeField(String field)` 
 * **[BREAKING CHANGE]** :warning: Return type of `Doc.getFields()` has changed from `HashSet<String>` to `Collection<String>`
* :rocket: New features:
 * `MultiGet` action now supports `routing` and `source` fields per document through the helper class `Doc` ([#161](https://github.com/searchbox-io/Jest/issues/161))
* :hankey: Bug fixes:
 * Multiple index affecting operations do not accept the `ignore_indices` parameter since ES 1.x and was replaced by `ignore_unavailable` and `allow_no_indices` parameters; this change was not reflected in Jest previously. ([#162](https://github.com/searchbox-io/Jest/pull/162)) - [whiter4bbit](https://github.com/whiter4bbit)
* :satellite: Dependency version upgrades:
 
  Component | Old Version | New Version
  --- | --- | ---
  HttpCore | 4.3.2 | 4.3.3
  HttpClient | 4.3.5 | 4.3.6
  Log4J | 1.2.17 | 2.1
  Gson | 2.3 | 2.3.1
  Mockito | 1.9.5 | 1.10.8
  JUnit | 4.11 | 4.12
  Maven Surefire Plugin | 2.17 | 2.18
  Maven Compiler Plugin | 3.1 | 3.2
  Maven Source Plugin | 2.3 | 2.4
  Maven JavaDoc Plugin | 2.10 | 2.10.1
  Maven Coveralls Plugin | 2.2.0 | 3.0.1
  

## v0.1.3 (21/10/2014)
* Improvements:
 * Readme - [puszczyk](https://github.com/puszczyk)
 * Stability and predictability fixes for some tests
 * `SearchResult` now provides getters for `total` & `max_score` fields ([#140](https://github.com/searchbox-io/Jest/issues/140))
 * Less chatty log configuration for test phase
* New features:
 * Idle connection reaper - opt-in ability to clean idle connections in the pool periodically ([#149](https://github.com/searchbox-io/Jest/pull/149)) - [matthewbogner](https://github.com/matthewbogner)
 * `GetSettings` and `UpdateSettings` actions are implemented ([#155](https://github.com/searchbox-io/Jest/pull/155))
* Bug fixes:
 * `NullPointerException` was thrown when discovery is enabled and nodes do not have `http_address` element as part of their result  (i.e. logstash nodes) ([#139](https://github.com/searchbox-io/Jest/pull/139)) - [phospodka](https://github.com/phospodka)
 * When an empty string was provided as the body (or source) for an `Action` it was re-interpreted by GSON which lead to unexpected behavior in some edge-cases. Such arguments are sent to Elastichsearch as-is now.
* Dependency version upgrades:
  
  Component | Old Version | New Version
  --- | --- | ---
  Elasticsearch | 1.2.2 | 1.3.4
  Lucene | 4.8.1 | 4.9.1
  Randomized-testing | 2.1.2 | 2.1.6
  Apache HttpClient | 4.3.4 | 4.3.5
  Apache HttpAsyncClient | 4.0.1 | 4.0.2
  Guava | 17.0 | 18.0
  GSON | 2.2.4 | 2.3
  Maven JavaDoc Plugin | 2.9.1 | 2.10
  Exec Maven Plugin | 1.3.1 | 1.3.2

## v0.1.2 (20/07/2014)
* Improvements:
 * Readme
 * Added debug level logging for each executed action ([#124](https://github.com/searchbox-io/Jest/pull/124)) - [happyprg](https://github.com/happyprg)
 * Date format for the default GSON instance now matches the ES' format ([#130](https://github.com/searchbox-io/Jest/issues/130) & [#134](https://github.com/searchbox-io/Jest/pull/134)) - [puszczyk](https://github.com/puszczyk)
 * `CreateIndex` action now accepts any object as settings source ([#118](https://github.com/searchbox-io/Jest/issues/118) & [#40](https://github.com/searchbox-io/Jest/issues/40))
 * Added private default constructor for `JestResult` so that it plays nicely with mocking mechanisms when testing ([#137](https://github.com/searchbox-io/Jest/issues/137))
 * Refactored several integration tests so that they work with ES 1.2.x
* Implemented new actions:
 * `TypeExist` ([#122](https://github.com/searchbox-io/Jest/pull/122)) - [happyprg](https://github.com/happyprg)
* Bug fixes:
 * `SearchScroll` action always used HTTP GET method which caused problems with `scroll_id`s larger than 1900 characters ([#126](https://github.com/searchbox-io/Jest/pull/126)) - [srapp](https://github.com/srapp)
 * In alias mappings, provided JSON sources were unnecessarily escaped ([#127](https://github.com/searchbox-io/Jest/issues/127) & [#128](https://github.com/searchbox-io/Jest/pull/128)) - [puszczyk](https://github.com/puszczyk)
 * `ignore_indices` parameter was ignored even when it is explicitly set ([#133](https://github.com/searchbox-io/Jest/pull/133)) - [eschuchmann](https://github.com/eschuchmann)
* Dependency version upgrades:
  
  Component | Old Version | New Version
  --- | --- | ---
  Sonatype Parent POM | 7 | 9
  Elasticsearch | 1.0.2 | 1.2.2
  Lucene | 4.6.1 | 4.8.1
  Randomized-testing | 2.1.1 | 2.1.2
  Apache HttpClient | 4.3.3 | 4.3.4
  Apache HttpAsyncClient | 4.0 | 4.0.1
  Slf4j | 1.7.6 | 1.7.7
  Guava | 16.0.1 | 17.0
  Apache CommonsLang | 3.3.1 | 3.3.2
  Maven Source Plugin | 2.2.1 | 2.3
  Maven Exec Plugin | 1.2.1 | 1.3.1
  LittleProxy | 1.0.0-beta7 | 1.0.0-beta8
  Maven Surefire Plugin | 2.7.2 | 2.17
  Maven Release Plugin | 2.3.2 | 2.5


## v0.1.1 (20/04/2014)
* Improvements:
 * Better isolation for some tests
 * Readme
 * Result creation is now done by the respective `Action` implementation instead of `AbstractJestClient` [(#106)](https://github.com/searchbox-io/Jest/issues/106)
 * Added `CountResult` and `SearchResult` classes which are returned when the respective actions are executed (i.e.: `SearchResult result = client.execute(search);`)
 * "Explain" data is now available through `SearchResult` [(#106)](https://github.com/searchbox-io/Jest/issues/106)
 * System default proxy is now used by `JestClientFactory` [(#56)](https://github.com/searchbox-io/Jest/issues/56)
* Dependency version upgrades:
 * Elasticsearch to `1.0.2` from `1.0.0`
 * RandomizedTesting to `2.1.1` from `2.0.15`
 * HttpCore to `4.3.2` from `4.3.1`
 * HttpClient to `4.3.3` from `4.3.2`
 * Slf4j to `1.7.6` from `1.7.5`
 * Log4j to `1.2.17` from `1.2.16`
 * Guava to `16.0.1` from `16.0`
 * CommonsLang to `3.3.1` from `3.1`
* Maven plugin version upgrades:
 * Surefire to `2.17` from `2.7.2`
 * Compiler to `3.1` from `2.0.2`
 * Javadoc to `2.9.1` from `2.9`
 * Cobertura to `2.6` from `2.5.2`
 * Coveralls to `2.2.0` from `2.0.1`
* Bug fixes:
 * `JestHttpClient.getAsyncClient` return type was `HttpAsyncClient` instead of `CloseableHttpAsyncClient` [(#111)](https://github.com/searchbox-io/Jest/issues/111)
* **Breaking changes:**
 * `Action` interface and its implementation are moved from `io.searchbox` to `io.searchbox.action` package
 * `Action.isOperationSucceed` method is removed as it is obsolete with ES version > 1.0


## v0.1.0 (08/03/2014)
* First release with Elasticsearch v1.X compatibility.
* Improvements:
 * Refactored HttpClient creation and added ability to provide custom configuration to HttpClient - [renholm](https://github.com/renholm)
 * Fixed dependency converge issues [(#102)](https://github.com/searchbox-io/Jest/issues/102)
 * Now using eleasticsearch test-jar instead of [tlrx's elasticsearch-test package](https://github.com/tlrx/elasticsearch-test)
 * Added license file to root and informational tags to sub-module poms.
* Bug fixes:
 * NodeChecker elevated any exception caught while performing NodesInfo action which caused scheduled calls (and the discovery service) to stop.

## v0.0.6 (22/02/2014)
* The last release with support for Elasticsearch version 0.90.x
* Moved to a sub-module based structure to support jest-droid project
* Readme changes:
 * Added coveralls & bitdeli badges to readme
 * Clarified use of JestId annotation in readme and added a sample test case for JestId type conversion
* Version upgrades:
 * Upgrade gson to 2.2.4 due to hashing bug in 2.2.3 - [joningle](https://github.com/joningle)
 * Upgrade to HttpClient 4.3.x. - [markwoon](https://github.com/markwoon)
* Bug fixes:
 * Bulk operation ignored the user set defaultType [(#78)](https://github.com/searchbox-io/Jest/issues/78)
* Improvements:
 * Add timeout options when building ClientConfig - [MinCha](https://github.com/MinCha)
 * Index, type & id parameters are now kept mandatory by builder constructor for Explain and MoreLikeThis actions.
* **Breaking changes:**
 * Instead of `ClientConfig` you should now use `HttpClientConfig`or `DroidClientConfig` according to the actual client implementation you use.
 * `JestClientFactory.setClientConfig(ClientConfig)` is now `JestClientFactory.setHttpClientConfig(HttpClientConfig)`

## v0.0.5 (16/10/2013)

* Implemented new actions:
 * Clear Cache
 * Analyze
 * Nodes Stats
 * Nodes Hot Threads
 * Cluster State
* Bug fixes:
 * No httpclient value fails the NodeChecker task - [(#53)](https://github.com/searchbox-io/Jest/issues/53)
 * Bulk action removes all whitespaces from content of inner index actions - [(#60)](https://github.com/searchbox-io/Jest/issues/60)
 * Jest should url encode docids - [(#59)](https://github.com/searchbox-io/Jest/issues/59)
* Centralized GSON instance configuration
* Updated elasticsearch version to 0.90.5 - [markwoon](https://github.com/markwoon)
* Updated commons-lang version to 3.1 - [markwoon](https://github.com/markwoon)

## v0.0.4 (09/07/2013)

* Indices Status action implemented
* JestResult refactored [FilippoR](https://github.com/filippor)
* Discovery API refactored [tootedom](https://github.com/tootedom)
* Mapping actions refactored
* Flush action implemented
* Open/Close actions implemented
* Aliases implemented
* Indices Stats action implemented
* Fixed a bug JVM hangs - David Connard
* Responses with no entities handled properly - David Connard
* Cluster health action implemented [nigelzor](https://github.com/nigelzor)
* Update ES to v0.90.2 [markwoon](https://github.com/markwoon)
* Complete rewrite of Bulk actions

Special thanks to [kramer](https://github.com/kramer) for his great contribution.

## v0.0.3 (23/02/2013)

* Fixed a thread safe issue while working in multi threaded mode.
* Added support for http request headers to actions. Thanks to [peterhawkins](https://github.com/peterhawkins)
* Fixed "Search ignores addParameter() method".
* New client configuration parameters added which can be use if client constructed in multi threaded mode.
```java
ClientConstants.MAX_TOTAL_CONNECTION // Max total http connection 
ClientConstants.DEFAULT_MAX_TOTAL_CONNECTION_PER_ROUTE // Max total connection for each route (url)
ClientConstants.MAX_TOTAL_CONNECTION_PER_ROUTE // Configuration for each individual route
```
* Fixed an issue causes request fail for Sort if an empty list is provided.
* Added support for all types of facet query results.
For instance;
```java
Search search = new Search(query);
search.addIndex("terms_facet");
search.addType("document");
JestResult result = client.execute(search);
List<TermsFacet> termsFacets = result.getFacets(TermsFacet.class);
```
Please see facet integration tests.
* GetTemplate and PutTemplate action implemented. Thanks to [asierdelpozo](https://github.com/asierdelpozo)
* PutMapping and GetMapping implemented as draft.
* Client configuration simplified.Map of serverProperties and clientProperties merged as properties.
```java
clientConfig.getProperties().put(ClientConstants.SERVER_LIST, servers);
```
## v0.0.2 (08/12/2012)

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
clientConfig.getClientFeatures().put(ClientConstants.DISCOVERY_FREQUENCY_TIMEUNIT, TimeUnit.MINUTES);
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