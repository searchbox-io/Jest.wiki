### #1 - [SAMPLE TITLE]
[SAMPLE SUMMARY]

`SAMPLE CODE`

### #2 - How can we build a boolean query with Jest?
The following sample puts together a boolean OR query, which will match a given value against either field1 one field2.

    SearchSourceBuilder searchSourceBuilder = new SearchSourceBuilder();
    searchSourceBuilder.query(
        QueryBuilders.boolQuery()
        .should(QueryBuilders.matchQuery("field1", "1234567"))
        .should(QueryBuilders.matchQuery("field2", "7654321"))
    );

