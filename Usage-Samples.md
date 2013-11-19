### #1 - How to build a boolean query with Jest?
The following sample puts together a boolean OR query, which will match a given value against either field1 or field2.

    SearchSourceBuilder searchSourceBuilder = new SearchSourceBuilder();
    searchSourceBuilder.query(
        QueryBuilders.boolQuery()
        .should(QueryBuilders.matchQuery("field1", "1234567"))
        .should(QueryBuilders.matchQuery("field2", "7654321"))
    );

### #2 - How to build a nested boolean query with Jest?
Often using the `must` and `should` ops together (as siblings) in a boolean query doesn't really accomplish what you're looking for because you don't want your query to be like `if (A || (B || C || D))` ... rather you want it to be like `if (A && (B || C || D))` in which case `should` has to be nested as a child of `must` and here is how you do this with Jest:

	BoolQueryBuilder matchOnAnyOneOfTheseFields = QueryBuilders.boolQuery()
			.should(QueryBuilders.matchQuery("field_b", someData))
			.should(QueryBuilders.matchQuery("field_c", someData))
			.should(QueryBuilders.matchQuery("field_d", someData)));
	searchSourceBuilder.query(
			QueryBuilders.boolQuery()
			.must(QueryBuilders.matchQuery("field_a", someOtherData))
			.must(matchOnAnyOneOfTheseFields)
	);

### #3 - How to build a Facet with Jest?
The following sample shows how the Java equivalent to a raw JSON for building facets into a query:

JSON you might be working with:

        {
          "query": {"bool": {...}},
          "facets": {
            "my_facet_name": {
              "terms": {
                "field": "my_field_name",
                "size": 5
              },
              "facet_filter": {
                "not": {
                  "terms": {
                    "my_field_name": ["do", "not", "want", "these", "values", "to", "be" "faceted"]
                  }}}}}}

Java equivalent with Jest:

    searchSourceBuilder.facet(
      new TermsFacetBuilder("my_facet_name")
      .field("my_field_name")
      .size(5)
      .facetFilter(
        new NotFilterBuilder(
          new TermsFilterBuilder(
            "my_field_name",
            "do", "not", "want", "these", "values", "to", "be" "faceted"
          )
        )
      )
    );


