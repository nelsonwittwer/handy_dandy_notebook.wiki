# What
`jsonb` is one of two ways of storing raw json object in Postgres. The other data type available is `json`. The difference being `jsonb` They accept almost identical sets of values as input. The major practical difference is one of efficiency. The json data type stores an exact copy of the input text, which processing functions must reparse on each execution; while jsonb data is stored in a decomposed binary format that makes it slightly slower to input due to added conversion overhead, but significantly faster to process, since no reparsing is needed. jsonb also supports indexing, which can be a significant advantage.

# Indexing
Since we are searching on objects vs your normal primitive data types, GIN is the preferred index type.
- [JSONB Example with index](https://blog.2ndquadrant.com/jsonb-type-performance-postgresql-9-4/)