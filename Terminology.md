### Terminology
dbExpression uses specific terminology to identify the "nouns and verbs" and to provide clarity between concepts that are database engine specific, but have a dbExpression correlation to provide the functionality to the database engine.

* **Query Type** - the type of query executed against the database (one of SELECT, INSERT, UPDATE, and DELETE).
* **QueryExpression** - a compile-time expression constructed using the fluent builders provided by dbExpression that represents a query for execution against the target database. 
* **Expression element** - the abstract parts that are stitched together using fluent builders to form a complete QueryExpression.
* **SQL statement** - a QueryExpression rendered as a string for execution against a target database.
* **Execution Pipeline** - service that manages the process of assembling a QueryExpression into a SQL statement, executing against the target database, and optionally managing/mapping any returned rowset data.
