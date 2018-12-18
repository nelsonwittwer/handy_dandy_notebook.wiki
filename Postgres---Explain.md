Explain is used to show the query plan of a query. Use to understand why queries take a long time to run.

option | default | value | Description
--- | --- | --- | ---
ANALYZE | false | boolean | 
VERBOSE | false | boolean | Output for each node of query
COSTS | false | boolean | Info related to est startup and total cost for plan node
BUFFERS | false | boolean | Info related to how memory buffers are used
TIMING | false | boolean | Includes actual startup time and time spend in each node of the query. How long each node of query took to execute.
FORMAT | false | TEXT, XML, JSON, YAML | Output of explain keyword

## Syntax

```
EXPLAIN [ (option [, ...] ) ] statement
```

