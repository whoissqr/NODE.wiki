in this single-page application, before web page is rendered, we need to crunch some data from database to be used for the search box suggestions (see twitter-typeahead and bloodhound). Consider this particular SQL statement:

'''PLpgSQL
SELECT distinct handlerid from lotintro where length(lotid) = 7;
'''
This will be executed in the server side (Node.js) for every single incoming visitor and the returned array of strings will be matched to match with user input in the search box. Over here, we observed that:

1) the statement needs to scan through all rows in lotintro table (400k+ records), and thus very slow.
2) the returned results will likely stay the same for months.
3) when incoming visitors increases, the massive queries will probably cause a burden to database server.

I am trying to explore ways to improve this.

Here is what I found out and implemented:

1) create a index for table lotintro

'''PLpgSQL
create index handler_btree_idx on lotintro using btree(length(lotid), handlerid);
'''

2) create a materialized view for the query

'''PLpgSQL
CREATE MATERIALIZED VIEW handler_list_MV AS
WITH RECURSIVE t AS (
   (SELECT handlerid FROM lotintro WHERE  length(lotid) = 7 ORDER  BY 1 LIMIT 1)
   UNION ALL
   SELECT (SELECT handlerid FROM lotintro WHERE  length(lotid) = 7 AND    handlerid > t.handlerid ORDER  BY 1 LIMIT 1)
   FROM  t
   WHERE t.handlerid IS NOT NULL
   )
SELECT handlerid FROM t WHERE  handlerid IS NOT NULL;
'''
3) create a trigger or job to refresh the view regularly
   we can do either
   a) trigger whenever lotintro is updated with new data

'''PLpgSQL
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
'''
   b) or set up scheduled job in pgAgent (you need to install this as additional utility using stack builder).
   


