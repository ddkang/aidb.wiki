# Named Function
## 
1. Named function in SELECT clause,
    * SELECT function1(col1, col2) FROM table1
    * Converted query: SELECT col1, col2 FROM table1, then run function1(col1, col2)

2. Named function in JOIN clause
    * SELECT col3 FROM table1 join table2 ON is_match(table1.col1, table2.col2) = True
    * Converted query: SELECT col3, col1, col2 FROM table1, table2, then run is_match(table1.col1, table2.col2) and select rows that the function result is True.
        

3. Named function in WHERE clause
    * SELECT col3 FROM table1, table2 WHERE  is_match(table1.col1, table2.col2) = True (Same expression as above JOIN clause)
    * Converted query: SELECT col3, col1, col2 FROM table1, table2   
        
    * SELECT col3 FROM table1 WHERE function1(col1, col2) > 100  OR col4 > 500
    * Converted query: SELECT col3, col1, col2, col4 FROM table1. then run function1(col1, col2) and select rows that satisfy function1(col1, col2) > 100  OR col4 > 500. col4 > 500 can't be execute directly in query string.
        

TODO: 

1. Convert query as above, extract mapping relations, {output_index : {function_name:’’,  related column name}}.  {column name: column index in new SELECT clause}
2. A function to execute user defined function and filter predicate that has OR relation with UDF
3. Refactor full scan engine, selectively filter input data based on User-Defined Function filtering predicates. (Required for multiple inference query, previous design has an issue that if current inp_query_str doesn’t contain required table, the filter predicate doesn’t work although that columns has been materialized.)
4. Run the converted query, execute user defined function on the results of converted query based on the extracted mapping relations, return final results.