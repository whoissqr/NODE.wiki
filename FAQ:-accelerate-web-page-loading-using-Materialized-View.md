For this single-page application, before web page is rendered, we need to crunch some data from database to be used as search box suggestions (see [typeahead.js](http://twitter.github.io/typeahead.js/) and [bloodhound](https://github.com/twitter/typeahead.js/blob/master/doc/bloodhound.md)). For example, we want to grab all existing handler ids so that user don't have to type he full name of any particular handler id. 

Consider this particular SQL statement:
```PLpgSQL
SELECT distinct handlerid from lotintro where length(lotid) = 7;
```
This will be executed in the server side (Node.js) for every single incoming visitor and the returned array of strings will match against user input (partial) in the search box and show as pop-up suggestions in the search box. Over here, we observed that:

+ the statement will scan through all rows in _lotintro_ table (400k+ records), and thus very slow.
+ the returned results will likely stay the same for months.
+ when incoming visitors increases, the massive queries will probably create a burden to database server.

I am trying to explore ways to improve this before it is getting worse.

Here is what I found out and implemented:

step 1) create a index for table lotintro to speed up the query

```PLpgSQL
create index handler_btree_idx on lotintro using btree(length(lotid), handlerid);
```

step 2) create a materialized view for the query so that subsequent query is grabbed from the view instantaneously (well, almost)

```PLpgSQL
CREATE MATERIALIZED VIEW handler_list_MV AS
WITH RECURSIVE t AS (
   (SELECT handlerid FROM lotintro WHERE  length(lotid) = 7 ORDER  BY 1 LIMIT 1)
   UNION ALL
   SELECT (SELECT handlerid FROM lotintro WHERE  length(lotid) = 7 AND    handlerid > t.handlerid ORDER  BY 1 LIMIT 1)
   FROM  t
   WHERE t.handlerid IS NOT NULL
   )
SELECT handlerid FROM t WHERE  handlerid IS NOT NULL;
```
step 3) create a trigger or job to refresh the view regularly; we can do achieve this by

a) trigger a function whenever lotintro is updated with new data
```PLpgSQL
create FUNCTION refresh_mvs()  RETURNS trigger AS $$
BEGIN
   REFRESH MATERIALIZED VIEW handler_list_MV;
   RETURN NULL;
END;
$$ LANGUAGE plpgsql;
CREATE TRIGGER updateMV AFTER INSERT OR UPDATE OR DELETE OR TRUNCATE
   ON lotintro
   for each statement
   execute procedure refresh_mvs();
```
b) or refresh it less frequently by setting up scheduled job in pgAgent (you need to install this as additional utility using stack builder) according to user defined frequencies.
   
### Note:
1) expressions used in table index must match exactly with the SQL statement in order for the index to be invoked during SQL execution; for example, if we used length(...) in SQL statement and char_length(...) in index creation, the index will not work at all.

2) we can validate the trigger and execution time using _explain_.

<pre><b>explain (analyze on, BUFFERS on, TIMING off)</b></pre>
```PLpgSQL
WITH RECURSIVE t AS (
   (SELECT handlerid FROM lotintro WHERE  length(lotid) = 7 ORDER  BY 1 LIMIT 1)
   UNION ALL
   SELECT (SELECT handlerid FROM lotintro WHERE  length(lotid) = 7 AND    handlerid > t.handlerid ORDER  BY 1 LIMIT 1)
   FROM  t
   WHERE t.handlerid IS NOT NULL
   )
SELECT handlerid FROM t WHERE  handlerid IS NOT NULL;
```


```PLpgSQL
"CTE Scan on t  (cost=444.52..446.54 rows=100 width=32) (actual rows=151 loops=1)"
"  Filter: (handlerid IS NOT NULL)"
"  Rows Removed by Filter: 1"
"  Buffers: shared hit=487 read=121"
"  CTE t"
"    ->  Recursive Union  (cost=0.42..444.52 rows=101 width=32) (actual rows=152 loops=1)"
"          Buffers: shared hit=487 read=121"
"          ->  Limit  (cost=0.42..4.17 rows=1 width=6) (actual rows=1 loops=1)"
"                Buffers: shared hit=1 read=3"
"                ->  Index Scan using handler_btree_idx on lotintro lotintro_1  (cost=0.42..7704.41 rows=2056 width=6) (actual rows=1 loops=1)"
"                      Index Cond: (length(lotid) = 7)"
"                      Buffers: shared hit=1 read=3"
"          ->  WorkTable Scan on t t_1  (cost=0.00..43.83 rows=10 width=32) (actual rows=1 loops=152)"
"                Filter: (handlerid IS NOT NULL)"
"                Rows Removed by Filter: 0"
"                Buffers: shared hit=486 read=118"
"                SubPlan 1"
"                  ->  Limit  (cost=0.42..4.36 rows=1 width=6) (actual rows=1 loops=151)"
"                        Buffers: shared hit=486 read=118"
"                        ->  Index Scan using handler_btree_idx on lotintro  (cost=0.42..2698.13 rows=685 width=6) (actual rows=1 loops=151)"
"                              Index Cond: ((length(lotid) = 7) AND (handlerid > t_1.handlerid))"
"                              Buffers: shared hit=486 read=118"
"Planning time: 1.106 ms"
```
<pre>Execution time: <b>29.696 ms</b></pre>