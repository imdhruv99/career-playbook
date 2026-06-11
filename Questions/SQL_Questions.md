# SQL Questions

## What is SQL and why is it important?

**Answer**: SQL (Structured Query Language) is used to manage and manipulate relational databases. It allows developers to create, read, update, and delete data efficiently. It’s essential because almost all modern applications rely on structured data storage and retrieval.

**Category**: Basics

**Difficulty**: easy

**Type**: theory

---

## What is the difference between SQL and MySQL?

**Answer**: SQL is a language for querying databases, whereas MySQL is a database management system that implements SQL. In short, SQL is the language; MySQL is a tool that uses it to manage databases.

**Category**: Basics

**Difficulty**: easy

**Type**: theory

---

## What are the different types of SQL commands?

**Answer**: SQL commands are grouped into categories: DDL (Data Definition Language), DML (Data Manipulation Language), DCL (Data Control Language), TCL (Transaction Control Language), and DQL (Data Query Language). Each type performs a unique database operation.

**Category**: Basics

**Difficulty**: easy

**Type**: theory

---

## What is the difference between WHERE and HAVING clauses?

**Answer**: WHERE filters rows before aggregation, while HAVING filters groups after aggregation. You use WHERE with raw data and HAVING with aggregated results like SUM or COUNT, often combined with GROUP BY.

**Category**: Filtering

**Difficulty**: medium

**Type**: theory

---

## Explain primary key and foreign key.

**Answer**: A primary key uniquely identifies each record in a table. A foreign key establishes a link between two tables by referencing the primary key of another table, enforcing relational integrity between data sets.

**Category**: Constraints

**Difficulty**: easy

**Type**: theory

---

## What is normalization in SQL?

**Answer**: Normalization organizes data to reduce redundancy and improve data integrity. It divides tables into smaller, related tables and uses relationships to maintain data consistency. The main forms include 1NF, 2NF, and 3NF.

**Category**: Database Design

**Difficulty**: medium

**Type**: theory

---

## What is denormalization?

**Answer**: Denormalization combines tables to improve read performance. It introduces controlled redundancy to reduce complex joins during queries, often used in reporting or analytics databases where read speed is prioritized over updates.

**Category**: Database Design

**Difficulty**: medium

**Type**: theory

---

## What are joins in SQL?

**Answer**: Joins combine rows from multiple tables based on related columns. Common joins include INNER, LEFT, RIGHT, and FULL JOIN. They allow complex queries across tables, enabling data relationships to be queried efficiently.

**Category**: Joins

**Difficulty**: easy

**Type**: theory

---

## Explain INNER JOIN.

**Answer**: INNER JOIN returns only the rows that have matching values in both tables. It’s used when you want data that exists in both tables based on a common column.

**Category**: Joins

**Difficulty**: easy

**Type**: theory

---

## Explain LEFT JOIN.

**Answer**: LEFT JOIN returns all records from the left table and matched records from the right table. If no match exists, NULL values are shown for columns from the right table.

**Category**: Joins

**Difficulty**: easy

**Type**: theory

---

## What is a subquery?

**Answer**: A subquery is a query nested inside another SQL query. It can return single or multiple values and is often used to filter, calculate, or compare data dynamically based on another query.

**Category**: Subqueries

**Difficulty**: medium

**Type**: theory

---

## What are indexes in SQL?

**Answer**: Indexes improve the speed of data retrieval by creating a data structure for quick lookups. They act like a book index, allowing faster access to rows based on column values but increase storage and write overhead.

**Category**: Optimization

**Difficulty**: medium

**Type**: theory

---

## What is the difference between clustered and non-clustered indexes?

**Answer**: A clustered index sorts and stores the actual data rows in order, while a non-clustered index creates a separate structure pointing to data locations. A table can have only one clustered index.

**Category**: Optimization

**Difficulty**: medium

**Type**: theory

---

## What is a view in SQL?

**Answer**: A view is a virtual table created from a query. It stores no physical data but allows users to simplify complex queries, enhance security, and present specific data subsets.

**Category**: Views

**Difficulty**: easy

**Type**: theory

---

## Explain ACID properties.

**Answer**: ACID stands for Atomicity, Consistency, Isolation, and Durability — the four principles ensuring reliable transaction processing. They guarantee that transactions are processed completely or not at all, maintaining data integrity.

**Category**: Transactions

**Difficulty**: hard

**Type**: theory

---

## What is a transaction?

**Answer**: A transaction is a set of operations that execute as a single unit. If any part fails, the entire transaction is rolled back to maintain data integrity. It’s crucial in banking or financial systems.

**Category**: Transactions

**Difficulty**: medium

**Type**: theory

---

## What is the difference between DELETE, TRUNCATE, and DROP?

**Answer**: DELETE removes specific rows, TRUNCATE removes all rows but keeps the table structure, and DROP removes the entire table from the database. DELETE can use conditions; the others cannot.

**Category**: Data Manipulation

**Difficulty**: medium

**Type**: theory

---

## What are constraints in SQL?

**Answer**: Constraints enforce rules on data in tables. Common ones are PRIMARY KEY, FOREIGN KEY, UNIQUE, NOT NULL, CHECK, and DEFAULT. They maintain data accuracy and prevent invalid entries.

**Category**: Constraints

**Difficulty**: easy

**Type**: theory

---

## What is the difference between UNION and UNION ALL?

**Answer**: UNION combines results and removes duplicates, while UNION ALL includes duplicates. UNION requires extra processing for distinct filtering, whereas UNION ALL is faster since it skips duplicate checks.

**Category**: Set Operations

**Difficulty**: medium

**Type**: theory

---

## What is a stored procedure?

**Answer**: A stored procedure is a group of SQL statements stored in the database. It’s reusable, improves performance, and adds security by reducing direct data manipulation through user queries.

**Category**: Procedures

**Difficulty**: medium

**Type**: theory

---

## What is a trigger in SQL?

**Answer**: A trigger automatically executes predefined actions in response to specific table events like INSERT, UPDATE, or DELETE. It’s useful for maintaining audit logs or enforcing data integrity.

**Category**: Triggers

**Difficulty**: medium

**Type**: theory

---

## What is a cursor?

**Answer**: A cursor allows row-by-row processing of result sets. It’s helpful in cases where set-based operations aren’t sufficient, though it’s slower and less efficient compared to bulk SQL operations.

**Category**: Cursors

**Difficulty**: hard

**Type**: theory

---

## What are aggregate functions?

**Answer**: Aggregate functions perform calculations on multiple rows and return a single value. Common examples include COUNT, SUM, AVG, MIN, and MAX. They’re often used with GROUP BY clauses.

**Category**: Functions

**Difficulty**: easy

**Type**: theory

---

## What are scalar functions?

**Answer**: Scalar functions return a single value for each input value. Examples include UPPER(), LOWER(), LEN(), and ROUND(). They operate on individual data elements rather than groups.

**Category**: Functions

**Difficulty**: easy

**Type**: theory

---

## What is the GROUP BY clause used for?

**Answer**: GROUP BY organizes rows into groups based on one or more columns. It’s often used with aggregate functions to summarize data, such as calculating total sales per region.

**Category**: Grouping

**Difficulty**: easy

**Type**: theory

---

## What is the difference between IN and EXISTS?

**Answer**: IN compares a value to a list or subquery result, while EXISTS checks for the existence of rows in a subquery. EXISTS is generally faster for correlated subqueries.

**Category**: Subqueries

**Difficulty**: medium

**Type**: theory

---

## What is a self-join?

**Answer**: A self-join joins a table with itself to compare rows within the same table. It’s often used for hierarchical or recursive relationships, like employees reporting to managers.

**Category**: Joins

**Difficulty**: medium

**Type**: theory

---

## What is the purpose of the DISTINCT keyword?

**Answer**: DISTINCT removes duplicate records from query results. It ensures that only unique combinations of selected columns appear in the output.

**Category**: Filtering

**Difficulty**: easy

**Type**: theory

---

## What are wildcards in SQL?

**Answer**: Wildcards are used with the LIKE operator for pattern matching. For example, % matches any sequence of characters, and _ matches a single character. Useful for partial searches.

**Category**: Filtering

**Difficulty**: easy

**Type**: theory

---

## What is a surrogate key?

**Answer**: A surrogate key is an artificial unique identifier for a record, often implemented as an auto-increment column. It has no business meaning but ensures uniqueness in relational models.

**Category**: Keys

**Difficulty**: medium

**Type**: theory

---

## What is referential integrity?

**Answer**: Referential integrity ensures consistency between related tables using foreign keys. It prevents actions that would leave orphan records or break relationships between tables.

**Category**: Constraints

**Difficulty**: medium

**Type**: theory

---

## What is the difference between CHAR and VARCHAR?

**Answer**: CHAR has a fixed length, while VARCHAR has a variable length. CHAR is faster for fixed-size data, while VARCHAR is more space-efficient for varying text lengths.

**Category**: Data Types

**Difficulty**: easy

**Type**: theory

---

## What is the COALESCE function?

**Answer**: COALESCE returns the first non-null value among its arguments. It’s used for handling NULL values and providing default outputs in queries.

**Category**: Functions

**Difficulty**: easy

**Type**: theory

---

## What is a schema in SQL?

**Answer**: A schema is a logical container grouping related database objects like tables, views, and procedures. It helps organize data and manage permissions efficiently.

**Category**: Database Design

**Difficulty**: medium

**Type**: theory

---

## What are transactions isolation levels?

**Answer**: Isolation levels define how transaction integrity is maintained when multiple users access data concurrently. Common levels: READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, and SERIALIZABLE.

**Category**: Transactions

**Difficulty**: hard

**Type**: theory

---

## How can you optimize SQL queries?

**Answer**: Query optimization involves indexing, avoiding SELECT *, minimizing joins, using WHERE clauses, and analyzing query plans. Proper normalization, caching, and partitioning also enhance performance.

**Category**: Optimization

**Difficulty**: hard

**Type**: theory

---

## What is the difference between RANK() and DENSE_RANK()?

**Answer**: Both assign rankings based on order, but RANK() skips numbers after ties, whereas DENSE_RANK() doesn’t. If two rows tie for rank 1, the next RANK is 3, but DENSE_RANK is 2.

**Category**: Window Functions

**Difficulty**: medium

**Type**: theory

---

## What is a window function in SQL?

**Answer**: A window function performs calculations across a set of rows related to the current row. Examples: ROW_NUMBER(), RANK(), and SUM() OVER(). They’re used for analytics without grouping data.

**Category**: Window Functions

**Difficulty**: hard

**Type**: theory

---

## What is the difference between BETWEEN and IN?

**Answer**: BETWEEN filters a range of values (e.g., salary BETWEEN 2000 AND 5000), while IN matches specific values. BETWEEN works for continuous ranges; IN is for discrete value lists.

**Category**: Filtering

**Difficulty**: easy

**Type**: theory

---

## What is the CASE statement used for?

**Answer**: CASE adds conditional logic to SQL queries, similar to IF-ELSE. It allows returning specific values based on given conditions within SELECT or WHERE clauses.

**Category**: Functions

**Difficulty**: medium

**Type**: theory

---

## What are temporary tables?

**Answer**: Temporary tables store intermediate data during query execution. They exist only during a session and help break complex operations into simpler steps.

**Category**: Tables

**Difficulty**: medium

**Type**: theory

---

## What is a composite key?

**Answer**: A composite key combines two or more columns to uniquely identify each record. It’s used when no single column can serve as a unique identifier.

**Category**: Keys

**Difficulty**: medium

**Type**: theory

---

## What is a recursive query?

**Answer**: A recursive query repeatedly executes until a condition is met. Commonly used for hierarchical data like employee-manager structures using WITH RECURSIVE or CTEs.

**Category**: Subqueries

**Difficulty**: hard

**Type**: theory

---

## What are common table expressions (CTEs)?

**Answer**: CTEs are temporary result sets defined using WITH. They simplify complex queries, improve readability, and can be recursive for hierarchical data traversal.

**Category**: CTEs

**Difficulty**: medium

**Type**: theory

---

## What are SQL injections?

**Answer**: SQL injection is a security vulnerability where attackers manipulate queries by injecting malicious input. Using parameterized queries and ORM frameworks helps prevent it.

**Category**: Security

**Difficulty**: hard

**Type**: theory

---

## What is a pivot table in SQL?

**Answer**: A pivot table summarizes and transforms rows into columns. It’s useful for aggregating and reporting data, often achieved using the PIVOT operator or conditional aggregation.

**Category**: Aggregation

**Difficulty**: hard

**Type**: theory

---

## What is the difference between logical and physical data independence?

**Answer**: Logical independence allows changes in logical schema without affecting applications. Physical independence allows changes in storage without affecting the logical schema.

**Category**: Database Design

**Difficulty**: hard

**Type**: theory

---

## What is the difference between DELETE and UPDATE triggers?

**Answer**: DELETE triggers activate when rows are removed, while UPDATE triggers execute when data changes. Both are used to maintain audit logs or synchronize tables.

**Category**: Triggers

**Difficulty**: medium

**Type**: theory

---

## What are materialized views?

**Answer**: A materialized view stores the result of a query physically. Unlike normal views, it requires refreshing to update data, improving query performance in analytics.

**Category**: Views

**Difficulty**: hard

**Type**: theory

---

## What are window partitions?

**Answer**: Window partitions divide query results into groups before applying window functions. It allows calculations like ranking or running totals within specific data subsets.

**Category**: Window Functions

**Difficulty**: hard

**Type**: theory

---

## How do you handle recursive queries without CTEs?

**Answer**: Pre-CTE recursion uses stored procedures with loops/temp tables: DECLARE @level INT=0; CREATE TEMP \#hierarchy; INSERT \#hierarchy SELECT \* FROM nodes WHERE parent IS NULL; WHILE @@ROWCOUNT>0 BEGIN SET @level+=1; INSERT \#hierarchy SELECT n.\* FROM nodes n JOIN \#hierarchy h ON n.parent=h.id WHERE h.level=@level-1; END. Iterative, avoids stack overflow but verbose. Suitable for Oracle pre-11g or limited depth. Perf: index parent; limit iterations. Modern preference: recursive CTEs for readability.

**Category**: Hierarchical Queries

**Difficulty**: hard

**Type**: query

---

## Explain the use of LATERAL joins.

**Answer**: LATERAL enables outer-dependent subqueries in FROM: SELECT e.name, p.project FROM employees e CROSS JOIN LATERAL (SELECT \* FROM projects WHERE emp\_id=e.id ORDER BY start DESC LIMIT 3) p. Like correlated but returns sets; unnest arrays/JSON. Postgres/Oracle support; for top-N per row. Pros: cleaner than scalar subqueries; cons: serial execution unless parallel. Index join cols for speed. In 2025, vital for app dev with variable results.

**Category**: Joins

**Difficulty**: hard

**Type**: query

---

## What are covering indexes and when to use them?

**Answer**: Covering indexes include all SELECT columns (INCLUDE clause): CREATE INDEX idx\_cover ON sales(customer\_id, date) INCLUDE (amount, tax). Query uses index only, no table access—faster I/O. Detect via EXPLAIN 'Using index'. Use for read-heavy reports; avoid on write-frequent tables (rebuild overhead). Composite keys + INCLUDE for non-keys. In tuning, prioritize over scans. SQL Server/Postgres; size trade-off.

**Category**: Performance

**Difficulty**: hard

**Type**: query

---

## How do you implement row-level security in SQL?

**Answer**: RLS policies filter rows per user: Postgres CREATE POLICY emp\_policy ON employees USING (dept=current\_setting('app.current\_dept')); Enforced transparently. SQL Server: CREATE SECURITY POLICY p WITH (STATE=ON) TO role; predicate function filters. Pros: DB-enforced, no app code; cons: perf hit (scan more). Test with SET ROLE; audit violations. For multi-tenant SaaS, combine VPD. 2025 compliance essential (GDPR).

**Category**: Security

**Difficulty**: hard

**Type**: query

---

## What is the difference between correlated subquery and lateral join?

**Answer**: Correlated subquery in WHERE/SELECT executes per row: SELECT \* FROM emp e WHERE sal > (SELECT AVG(sal) FROM peers p WHERE p.dept=e.dept). Lateral in FROM: SELECT e.\*, sub.avg FROM emp e LEFT JOIN LATERAL (SELECT AVG(sal) FROM peers p WHERE p.dept=e.dept) sub ON true. Lateral returns multi-cols/sets; often faster, parallelizable. Use lateral for complex per-row (e.g., arrays). Both correlated; index outer.

**Category**: Subqueries

**Difficulty**: hard

**Type**: query

---

## Explain dynamic pivoting in SQL.

**Answer**: Dynamic pivot builds columns runtime: DECLARE @cols NVARCHAR(MAX)=STUFF((SELECT ','+QUOTENAME(month) FROM months FOR XML PATH('')),1,1,''); EXEC('SELECT \* FROM sales PIVOT(SUM(amount) FOR month IN('+@cols+'))'). For unknown pivots (e.g., dynamic categories). Sanitize to prevent injection; use sp\_executesql params. Alternatives: STRING\_AGG in Postgres. Common in dashboards; perf: pre-aggregate.

**Category**: Data Transformation

**Difficulty**: hard

**Type**: query

---

## How do you detect and resolve deadlocks?

**Answer**: Deadlocks: circular waits; detect via Extended Events (deadlock\_graph) or sys.dm\_os\_waiting\_tasks. Graph XML shows victims/processes. Resolve: short trans, lock hints (UPDLOCK), consistent order, isolation (SNAPSHOT). Prevention: app retries with exponential backoff. Analyze traces for patterns; Query Store historical. High-concurrency key; monitor @@DEADLOCK\_INT.

**Category**: Transactions

**Difficulty**: hard

**Type**: query

---

## What is query hinting and when to use it?

**Answer**: Hints force plans: MySQL SELECT \* FROM t FORCE INDEX(idx); SQL Server OPTION(LOOP JOIN). For bad cardinality estimates or missing stats. Use rarely—aspirin, not vitamin; fix root (stats/index). Non-portable; adaptive queries (SQL 2017+) reduce need. Analyze EXPLAIN first. In emergencies like prod slowness.

**Category**: Performance

**Difficulty**: medium

**Type**: query

---

## Explain the use of generated columns.

**Answer**: Generated: auto-derived: CREATE TABLE logs (id INT, full\_path VARCHAR(200) GENERATED ALWAYS AS (CONCAT(dir, '/', file)) STORED). VIRTUAL recomputes; STORED persists/indexable. For computed keys (e.g., MD5 hash), JSON paths. Pros: integrity, no triggers; cons: space/update cost. Postgres 12+; use for denormalized views.

**Category**: Tables

**Difficulty**: medium

**Type**: query

---

## How do you implement full-text search?

**Answer**: Full-text indexes text: Postgres CREATE INDEX ON docs USING GIN(to\_tsvector('english', content)); SELECT \* WHERE to\_tsvector(content) @@ to\_tsquery('sql & interview'). Scoring with ts\_rank. MySQL FULLTEXT MATCH AGAINST. Pros: stemming, relevance; cons: lang-specific, rebuilds. For search apps; integrate Lucene if complex.

**Category**: Search

**Difficulty**: hard

**Type**: query

---

## What are table partitions and subpartitions?

**Answer**: Partitions split: CREATE TABLE sales PARTITION BY RANGE (date) (PARTITION p2024 VALUES LESS THAN ('2025-01-01'), ...); SUBPARTITION BY HASH(id) SUBPARTITIONS 4. Pruning: queries skip. Manage: EXCHANGE/REBUILD. Pros: parallel delete/query; cons: cross-part joins slow. For time-series; auto in BigQuery.

**Category**: Performance

**Difficulty**: hard

**Type**: query

---

## Explain encryption at rest vs in transit.

**Answer**: At rest: TDE encrypts files/DB: ALTER DATABASE SET ENCRYPTION ON (cert). Protects theft. In transit: TLS/SSL for connections: Encrypt=True in conn string. Prevents eavesdropping. At rest static; transit dynamic. Keys: EKM for rotation. Overhead low; PCI/HIPAA req.

**Category**: Security

**Difficulty**: hard

**Type**: query

---

## How do you use recursive CTEs for graph traversal?

**Answer**: Recursive CTE for graphs: WITH RECURSIVE path (node, path, depth) AS (SELECT node, ARRAY[node], 1 FROM graph WHERE id=START UNION ALL SELECT g.node, p.path \|\| g.node, p.depth+1 FROM graph g JOIN path p ON g.from=p.node WHERE g.node != ALL(p.path) AND depth<MAX) SELECT \* FROM path. Detects cycles via array. For social networks; index edges.

**Category**: CTE

**Difficulty**: hard

**Type**: query

---

## What is the NTILE window function?

**Answer**: NTILE(n) divides partition into n groups: NTILE(5) OVER(ORDER BY revenue) assigns 1-5 quintiles. Even distribution; last bucket may have more. For segmentation (e.g., RFM analysis). With PARTITION BY customer. Ties sequential.

**Category**: Window Functions

**Difficulty**: medium

**Type**: query

---

## How do you unpivot data dynamically?

**Answer**: UNPIVOT cols to rows: SELECT product, metric, val FROM (SELECT \* FROM pivoted) UNPIVOT (val FOR metric IN (Jan\_sales, Feb\_sales)) u. Dynamic: UNION ALL per col in loop: SELECT 'Jan' metric, Jan\_sales val FROM t UNION SELECT 'Feb', Feb\_sales FROM t. For ETL normalization.

**Category**: Data Transformation

**Difficulty**: hard

**Type**: query

---

## Explain the use of FIRST\_VALUE and LAST\_VALUE.

**Answer**: FIRST\_VALUE(col) OVER(ORDER BY date ROWS UNBOUNDED PRECEDING) first in partition. LAST\_VALUE requires frame: OVER(ORDER BY date ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) for last. IGNORE NULLS option. For session starts/ends. Combine with WHERE for filters.

**Category**: Window Functions

**Difficulty**: medium

**Type**: query

---

## What is a filtered index?

**Answer**: Filtered: CREATE INDEX ON table (col) WHERE status='active'. Indexes subset; smaller/faster for WHERE matches. SQL Server; like partial in Postgres. Use for sparse (e.g., soft deletes). No updates to filtered rows.

**Category**: Performance

**Difficulty**: medium

**Type**: query

---

## How do you audit database changes?

**Answer**: Auditing: Triggers INSERT audit VALUES (OLD.id, USER(), NOW(), 'update'). Or SQL Server CDC: sp\_cdc\_enable\_db; query cdc tables. Server audit for logins. Pros: granular; cons: perf (async if possible). Rotate; query for compliance.

**Category**: Security

**Difficulty**: medium

**Type**: query

---

## What are common table expressions with multiple CTEs?

**Answer**: Multiple: WITH cte1 AS (SELECT dept, AVG(sal) avg FROM emp GROUP BY dept), cte2 AS (SELECT e.\*, c.avg FROM emp e JOIN cte1 c ON e.dept=c.dept) SELECT \* FROM cte2 WHERE sal > avg. Chained; improves modularity. No inter-deps except sequential. For complex pipelines.

**Category**: CTE

**Difficulty**: medium

**Type**: query

---

## Explain window frame specifications.

**Answer**: Frames: ROWS/RANGE/GROUPS BETWEEN bounds. ROWS 2 PRECEDING TO CURRENT: 3 physical rows. RANGE: peers (e.g., same value). Example: AVG(sal) OVER(ORDER BY date ROWS 7 PRECEDING) 7-day moving. Default RANGE to CURRENT. For precise calcs like EMA.

**Category**: Window Functions

**Difficulty**: hard

**Type**: query

---

## How do you handle JSON data querying?

**Answer**: JSON: Postgres data->'key' extracts; \#> '{path}' nested. Index GIN (jsonb). SELECT \* WHERE data @> '{\"status\":\"active\"}'. MySQL JSON\_SEARCH, ->>. Aggregate: json\_agg. For APIs; extract to columns for perf.

**Category**: JSON

**Difficulty**: medium

**Type**: query

---

## What is connection pooling and its benefits?

**Answer**: Pooling reuses connections: HikariCP min 10, max 100; reduces open/close overhead (100ms+). Benefits: throughput up 10x, less resource exhaustion. Monitor idle timeout; leaks via JMX. In cloud: RDS Proxy. Tune for app load.

**Category**: Performance

**Difficulty**: medium

**Type**: query

---

## Explain role-based access control (RBAC) in SQL.

**Answer**: RBAC: CREATE ROLE viewer; GRANT SELECT ON SCHEMA public TO viewer; GRANT viewer TO user1. Hierarchical: GRANT role2 TO role1. Vs DAC: scalable for teams. Audit grants; revoke cascades. For orgs, least privilege.

**Category**: Security

**Difficulty**: medium

**Type**: query

---

## How do you use CTEs for running totals?

**Answer**: WITH ordered AS (SELECT id, val, ROW\_NUMBER() OVER(ORDER BY date) rn FROM t) SELECT rn, SUM(val) OVER(ORDER BY rn ROWS UNBOUNDED PRECEDING) running FROM ordered. Or direct window. For inventory; index order col. Vs self-join: O(n).

**Category**: CTE

**Difficulty**: medium

**Type**: query

---

## What is the PERCENT\_RANK window function?

**Answer**: PERCENT\_RANK() OVER(ORDER BY score DESC) = (rank-1)/(total-1), 0-1 relative rank. For % better than: 0.8 top 20%. PARTITION by group. Ties averaged in RANGE. Use in scoring, percentiles.

**Category**: Window Functions

**Difficulty**: medium

**Type**: query

---

## How do you pivot with conditional aggregation?

**Answer**: Pivot manual: SELECT product, SUM(CASE WHEN region='North' THEN sales ELSE 0 END) North\_sales FROM data GROUP BY product. For static cols; dynamic build string. Cross-DB; no operator needed. For Excel-like reports.

**Category**: Data Transformation

**Difficulty**: medium

**Type**: query

---

## Explain the use of HASH vs MERGE joins.

**Answer**: HASH: builds in-memory hash on build side (smaller table), probes; equi-joins, no sort. MERGE: sorted inputs, zipper; preserves order, range scans. Optimizer picks; bad stats → hint. HASH spills to tempdb if large. For big data.

**Category**: Performance

**Difficulty**: hard

**Type**: query

---

## What are database sequences and their advantages?

**Answer**: Sequences: CREATE SEQUENCE order\_seq; NEXTVAL(order\_seq) unique IDs. Advantages: concurrent (no locks like auto-inc), shareable, CACHE 20 for perf. Cycle for wrap. Postgres/Oracle; vs identity: gap-tolerant. For sharding.

**Category**: Sequences

**Difficulty**: easy

**Type**: query

---

## How do you secure stored procedures?

**Answer**: Secure: WITH EXECUTE AS OWNER for context; validate params (IF @id<=0 RETURN); parameterized dynamic SQL; schema-bind if UDF. GRANT EXECUTE TO role only. No xp\_cmdshell. Audit executions. Prevent elevation.

**Category**: Security

**Difficulty**: medium

**Type**: query

---

## Explain CTE materialization.

**Answer**: CTEs inline or temp table per optimizer: large/reused → materialize. Postgres WITH ... AS MATERIALIZED forces. Vs temp: no DDL. Recursive always temp. Check plan: Table Scan on CTE. For perf, use temp if scanned multiple.

**Category**: CTE

**Difficulty**: hard

**Type**: query

---

## What is CUME\_DIST window function?

**Answer**: CUME\_DIST() OVER(ORDER BY val) = rows <= current / total, cumulative % up to row. For CDF: 0.6 means 60% at/below. RANGE includes ties. Use in distributions, thresholds.

**Category**: Window Functions

**Difficulty**: medium

**Type**: query

---

## How do you handle data skew in joins?

**Answer**: Skew: few keys dominate; detect via histograms (ANALYZE). Mitigate: broadcast small side, salt keys (add rand%100), separate skew tables, dynamic partitioning. In SQL: UNION skewed/normal. For hash joins, avoid OOM.

**Category**: Performance

**Difficulty**: hard

**Type**: query

---

## What is transparent data encryption (TDE)?

**Answer**: TDE: whole-DB encryption: CREATE DATABASE ENCRYPTION KEY WITH ALGORITHM AES\_256 ENCRYPTED BY cert; ALTER DB SET ENCRYPTION ON. Transparent; protects mdf/ldf. Backups encrypted. Keys exportable; EKM for cloud. ~3-5% overhead. For rest compliance.

**Category**: Security

**Difficulty**: hard

**Type**: query

---

## How do you use CTEs for data validation?

**Answer**: WITH anomalies AS (SELECT \* FROM orders EXCEPT SELECT \* FROM expected\_orders) SELECT COUNT(\*) FROM anomalies. Or recursive for referential chains. If >0, raise error. For ETL: assert integrity. Vs EXCEPT direct: modular.

**Category**: CTE

**Difficulty**: medium

**Type**: query

---

## Explain the ROWS vs RANGE in window frames.

**Answer**: ROWS: count physical rows (e.g., ROWS 1 PRECEDING: prior row). RANGE: value-based (RANGE 1 DAY PRECEDING: same/prior day). RANGE peers ties; for time windows. Example: SUM OVER(RANGE INTERVAL 1 DAY). Default RANGE.

**Category**: Window Functions

**Difficulty**: hard

**Type**: query

---

## What are partial indexes?

**Answer**: Partial: CREATE INDEX ON logs (user\_id) WHERE deleted=false. Indexes active subset; tiny for flags. Postgres; filtered equiv SQL Server. Use for 90% filtered queries. No index on false rows.

**Category**: Performance

**Difficulty**: medium

**Type**: query

---

## How do you prevent SQL injection in dynamic queries?

**Answer**: Parameterized: EXEC sp\_executesql N'SELECT \* FROM users WHERE id=@id', @id=5. Or PREPARE/EXECUTE in MySQL. No concat strings. Validate/escape if needed. ORM auto-params. Audit dynamic use.

**Category**: Security

**Difficulty**: medium

**Type**: query

---

## What is a hierarchical query without recursion?

**Answer**: Oracle CONNECT BY: SELECT LEVEL, name FROM emp START WITH manager IS NULL CONNECT BY PRIOR id=manager\_id. Pseudos: LEVEL, SYS\_CONNECT\_BY\_PATH. For trees; limited depth. Vs CTE: vendor-specific. Modern migrate to recursive.

**Category**: Hierarchical Queries

**Difficulty**: hard

**Type**: query

---

## Explain the use of LEAD with offset.

**Answer**: LEAD(col, 3, 'N/A') OVER(PARTITION BY dept ORDER BY date) third future value. For forecasts: sales - LEAD(sales,1). Offset dynamic via var. Default end. For gaps/trends.

**Category**: Window Functions

**Difficulty**: medium

**Type**: query

---

## How do you optimize for write-heavy workloads?

**Answer**: Writes: bulk INSERT (BULK/VALUES), minimal indexes (disable/re-enable), staging tables, batched UPDATE, async logging. Tune checkpoints/WAL. Partition append-only. Vs reads: less denorm. Monitor I/O waits.

**Category**: Performance

**Difficulty**: hard

**Type**: query

---

## What are database roles and schemas?

**Answer**: Roles group perms: CREATE ROLE auditor; GRANT SELECT ON audit.\* TO auditor. Schemas namespace: CREATE SCHEMA prod; objects in prod.table. GRANT USAGE/ALL ON SCHEMA. Vs users: inheritable. For deploys.

**Category**: Security

**Difficulty**: medium

**Type**: query

---

## How do CTEs interact with temp tables?

**Answer**: CTEs reference temps: WITH cte AS (SELECT \* FROM \#temp) SELECT \* FROM cte. Temps persist; CTEs ephemeral. For hybrid: load temp, CTE transform. Optimizer: CTE may spill to temp. Choose: temp for indexes/multi-session.

**Category**: CTE

**Difficulty**: medium

**Type**: query

---

## What is the LAG function for gap detection?

**Answer**: LAG(date,1) OVER(ORDER BY id); WHERE date > LAG(date,1) OVER(ORDER BY id) +1 detects missing. COUNT gaps: SUM(CASE WHEN gap THEN 1 ELSE 0 END) OVER(). For sequences, logs.

**Category**: Window Functions

**Difficulty**: medium

**Type**: query

---

## Explain index fragmentation and defragmentation.

**Answer**: Fragmentation: splits >30% (avg\_fragmentation\_in\_percent). Detect: sys.dm\_db\_index\_physical\_stats. Defrag: ALTER INDEX REORGANIZE (low frag) or REBUILD (high, online=ON). Schedule weekly; fillfactor 70 OLTP. Vs drop/create.

**Category**: Performance

**Difficulty**: hard

**Type**: query

---

## How do you implement data masking?

**Answer**: Masking: Dynamic Data Masking (SQL Server): ALTER COLUMN email ADD MASKED WITH (FUNCTION='email()'). Views: CASE WHEN @role='admin' THEN email ELSE LEFT(email,3)+'***' END. Static for non-prod: UPDATE SET masked=SHA2(email). For PII in dev.

**Category**: Security

**Difficulty**: medium

**Type**: query

---

## What are recursive queries for bill of materials?

**Answer**: BOM explosion: WITH RECURSIVE bom(part, component, qty) AS (SELECT part, sub, 1 FROM assembly WHERE part=TOP UNION ALL SELECT a.part, a.sub, bom.qty\*a.qty FROM assembly a JOIN bom ON a.part=bom.component) SELECT SUM(qty) FROM bom GROUP BY part. Accumulates; cycle detect. For supply chain.

**Category**: CTE

**Difficulty**: hard

**Type**: query

---

## How does the RANK function handle ties?

**Answer**: RANK() ties share (1,1), skips next (3). OVER(ORDER BY sal DESC). For positions with gaps. Vs DENSE no skip. NULLs low/high? DESC high. Use in leaderboards.

**Category**: Window Functions

**Difficulty**: easy

**Type**: query

---

## What is adaptive query processing?

**Answer**: Adaptive: runtime plan adjust, e.g., SQL Server batch serialization, memory grant feedback (resizes on second exec). For variable cardinality. Reduces spills; in Azure. Vs static: handles drift. Monitor via Query Store.

**Category**: Performance

**Difficulty**: hard

**Type**: query

---

## Explain certificate-based authentication.

**Answer**: Cert auth: CREATE CERTIFICATE client\_cert; CREATE LOGIN FROM CERTIFICATE client\_cert; map to users. Client presents cert on connect. Stronger than passwords; for services. Revoke by dropping cert. Azure AD hybrid.

**Category**: Security

**Difficulty**: hard

**Type**: query

---

## How do you use CTEs for pagination?

**Answer**: WITH ranked AS (SELECT \*, ROW\_NUMBER() OVER(ORDER BY id) rn FROM large\_table WHERE filter) SELECT \* FROM ranked WHERE rn BETWEEN @offset+1 AND @offset+@limit. Efficient post-filter rank. Index order; vs OFFSET direct (slower deep).

**Category**: CTE

**Difficulty**: medium

**Type**: query

---

## What is the DENSE\_RANK function for leaderboards?

**Answer**: DENSE\_RANK() ties share (1,1), next consecutive (2). No gaps; for dense packing. PARTITION by league. For tournaments without skips.

**Category**: Window Functions

**Difficulty**: medium

**Type**: query

---

## How do you tune for concurrent users?

**Answer**: Concurrency: SNAPSHOT isolation, rowversion optimistic, covering indexes, read scaled replicas. Tune maxdop=1, cost threshold. Monitor SOS\_SCHEDULER\_YIELD waits. App: pooling, async IO. Shard if extreme.

**Category**: Performance

**Difficulty**: hard

**Type**: query

---

## What are audit specifications in SQL Server?

**Answer**: Audit specs: CREATE SERVER AUDIT SPECIFICATION s FOR SERVER AUDIT a ADD (DATABASE\_OPERATION\_GROUP); Logs to file/event. Filter events/users. For SOX: SELECT/INSERT on sensitive. Vs trace: lighter. Query fn\_dblog.

**Category**: Security

**Difficulty**: medium

**Type**: query

---

## Explain non-recursive CTEs for modularity.

**Answer**: Non-rec: WITH filters AS (SELECT \* FROM raw WHERE date>=@start), aggs AS (SELECT dept, SUM(sal) FROM filters GROUP BY dept) SELECT \* FROM aggs ORDER BY sum DESC. Stepwise; reference prior CTEs. For refactoring monsters.

**Category**: CTE

**Difficulty**: easy

**Type**: query

---

## How do you use window functions for cohort analysis?

**Answer**: Cohort retention: FIRST\_VALUE(signup\_month) OVER(PARTITION BY user ORDER BY activity\_date) cohort, COUNT(\*) OVER(PARTITION BY user, cohort\_month\_diff) / COUNT(\*) OVER(PARTITION BY cohort, cohort\_month\_diff) rate. For churn.

**Category**: Window Functions

**Difficulty**: hard

**Type**: query

---

## What is statistics maintenance?

**Answer**: Stats: UPDATE STATISTICS table (SAMPLE 10 PERCENT); histograms for optimizer. Auto SQL Server (trace 2028); manual after bulk. Fullscan accurate but slow. For skewed: auto-update on 500+ mods.

**Category**: Performance

**Difficulty**: medium

**Type**: query

---

## How do you secure data in transit?

**Answer**: Transit: Enforce TLS: ALTER SERVER CONFIGURATION SET ENCRYPTION = ON; client VerifyCertificate. TDS EncryptedConnection. Vs VPN: app-level. Cert pinning prevents MITM. Audit unencrypted connects.

**Category**: Security

**Difficulty**: medium

**Type**: query

---

## What are the limitations of CTEs?

**Answer**: Limits: single-statement scope, no indexes, potential non-materialization (re-execute), update restrictions (no TOP/OLAP). Depth 100 recursive. Vs views: no persist. For ultra-complex: procs/temps.

**Category**: CTE

**Difficulty**: medium

**Type**: query

---

## Explain the use of ROW\_NUMBER for deduplication.

**Answer**: Deduplicate: WITH dups AS (SELECT \*, ROW\_NUMBER() OVER(PARTITION BY email ORDER BY created DESC) rn FROM users) DELETE FROM dups WHERE rn>1. Keeps newest. Safe in trans; index partition. Vs MIN(id) subquery.

**Category**: Window Functions

**Difficulty**: medium

**Type**: query

---

## What is conditional aggregation in SQL?

**Answer**: Conditional aggregation applies CASE inside aggregates for conditional sums/counts, e.g., SELECT dept, SUM(CASE WHEN gender='M' THEN salary ELSE 0 END) AS male\_salary FROM employees GROUP BY dept. It pivots data without PIVOT, efficient for reports. Handles NULLs via COALESCE; outperforms self-joins for large datasets. Use for gender-based analytics or status filtering. In 2025, key for BI tools like Tableau integration. Alternatives: filtered aggregates in Postgres 14+.

**Category**: Aggregations

**Difficulty**: medium

**Type**: query

---

## Write a SQL query to select all employees from the employees table where the salary is greater than 50000.

**Answer**: SELECT * FROM employees WHERE salary > 50000;

**Category**: SELECT

**Difficulty**: easy

**Type**: query

---

## How do you find the second highest salary from the employees table?

**Answer**: SELECT MAX(salary) FROM employees WHERE salary < (SELECT MAX(salary) FROM employees);

**Category**: AGGREGATE

**Difficulty**: medium

**Type**: query

---

## Write a query to join two tables, employees and departments, on department_id.

**Answer**: SELECT e.name, d.department_name FROM employees e INNER JOIN departments d ON e.department_id = d.id;

**Category**: JOIN

**Difficulty**: easy

**Type**: query

---

## Delete all duplicate records from a table keeping only one instance of each duplicate.

**Answer**: DELETE FROM table_name WHERE id NOT IN (SELECT MIN(id) FROM table_name GROUP BY column_name HAVING COUNT(*) > 1);

**Category**: DELETE

**Difficulty**: hard

**Type**: query

---

## Write a SQL query to find the number of employees in each department.

**Answer**: SELECT department_id, COUNT(*) as employee_count FROM employees GROUP BY department_id;

**Category**: GROUP BY

**Difficulty**: medium

**Type**: query

---

## How to update the salary of all employees in a specific department by 10%?

**Answer**: UPDATE employees SET salary = salary * 1.10 WHERE department_id = 5;

**Category**: UPDATE

**Difficulty**: easy

**Type**: query

---

## Write a query to select the top 5 highest paid employees.

**Answer**: SELECT * FROM employees ORDER BY salary DESC LIMIT 5;

**Category**: ORDER BY

**Difficulty**: easy

**Type**: query

---

## Find employees who earn more than their department average salary.

**Answer**: SELECT e1.* FROM employees e1 WHERE e1.salary > (SELECT AVG(e2.salary) FROM employees e2 WHERE e2.department_id = e1.department_id);

**Category**: SUBQUERY

**Difficulty**: hard

**Type**: query

---

## Write a query to insert a new employee into the employees table.

**Answer**: INSERT INTO employees (name, salary, department_id) VALUES ('John Doe', 60000, 1);

**Category**: INSERT

**Difficulty**: easy

**Type**: query

---

## How to create a view that shows employee names and their manager names?

**Answer**: CREATE VIEW employee_managers AS SELECT e.name as employee, m.name as manager FROM employees e LEFT JOIN employees m ON e.manager_id = m.id;

**Category**: VIEW

**Difficulty**: medium

**Type**: query

---

## Write a query to find the employee with the highest salary in each department.

**Answer**: SELECT department_id, MAX(salary) as max_salary FROM employees GROUP BY department_id;

**Category**: WINDOW FUNCTION

**Difficulty**: medium

**Type**: query

---

## How do you handle NULL values in a SELECT statement?

**Answer**: SELECT COALESCE(column_name, 'Default Value') FROM table_name;

**Category**: NULL HANDLING

**Difficulty**: easy

**Type**: query

---

## Write a query to find duplicates in the email column of users table.

**Answer**: SELECT email, COUNT(*) FROM users GROUP BY email HAVING COUNT(*) > 1;

**Category**: DUPLICATES

**Difficulty**: medium

**Type**: query

---

## Create a recursive query to fetch all subordinates of a manager.

**Answer**: WITH RECURSIVE subordinates AS ( SELECT id, name, manager_id FROM employees WHERE manager_id = 1 UNION ALL SELECT e.id, e.name, e.manager_id FROM employees e INNER JOIN subordinates s ON e.manager_id = s.id ) SELECT * FROM subordinates;

**Category**: RECURSIVE CTE

**Difficulty**: hard

**Type**: query

---

## How to pivot data in SQL to transform rows into columns?

**Answer**: SELECT department_id, SUM(CASE WHEN salary < 50000 THEN 1 ELSE 0 END) as low_salary, SUM(CASE WHEN salary >= 50000 THEN 1 ELSE 0 END) as high_salary FROM employees GROUP BY department_id;

**Category**: PIVOT

**Difficulty**: hard

**Type**: query

---

## Find the Nth highest salary using window functions.

**Answer**: SELECT salary FROM (SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) as rnk FROM employees) WHERE rnk = N;

**Category**: WINDOW FUNCTION

**Difficulty**: medium

**Type**: query

---

## Write a query to find the difference between consecutive rows in a table.

**Answer**: SELECT time, value, value - LAG(value) OVER (ORDER BY time) as diff FROM sales;

**Category**: WINDOW FUNCTION

**Difficulty**: medium

**Type**: query

---

## How to find the running total for sales by date?

**Answer**: SELECT date, sales, SUM(sales) OVER (ORDER BY date) as running_total FROM sales_table;

**Category**: WINDOW FUNCTION

**Difficulty**: medium

**Type**: query

---

## Query to find customers who placed more than 3 orders.

**Answer**: SELECT customer_id FROM orders GROUP BY customer_id HAVING COUNT(*) > 3;

**Category**: GROUP BY

**Difficulty**: easy

**Type**: query

---

## Write a LEFT JOIN query to find employees without departments.

**Answer**: SELECT e.* FROM employees e LEFT JOIN departments d ON e.dept_id = d.id WHERE d.id IS NULL;

**Category**: JOIN

**Difficulty**: medium

**Type**: query

---

## How to use UNION to combine results from two SELECT statements?

**Answer**: SELECT name FROM table1 UNION SELECT name FROM table2;

**Category**: SET OPERATIONS

**Difficulty**: easy

**Type**: query

---

## Find the average salary per department using GROUP BY.

**Answer**: SELECT department_id, AVG(salary) FROM employees GROUP BY department_id;

**Category**: AGGREGATE

**Difficulty**: medium

**Type**: query

---

## Write a query to replace employee ID with unique identifier from another table.

**Answer**: SELECT u.unique_id, e.name FROM Employees e LEFT JOIN EmployeeUNI u ON e.id = u.id;

**Category**: JOIN

**Difficulty**: easy

**Type**: query

---

## How to select recyclable and low-fat products?

**Answer**: SELECT product_id FROM Products WHERE low_fats = 'Y' AND recyclable = 'Y';

**Category**: SELECT

**Difficulty**: easy

**Type**: query

---

## Find customers who are not referred by customer with id 2.

**Answer**: SELECT name FROM Customer WHERE referee_id != 2 OR referee_id IS NULL;

**Category**: WHERE

**Difficulty**: easy

**Type**: query

---

## Select big countries with area > 3000000 or population > 25000000.

**Answer**: SELECT name, population, area FROM World WHERE area > 3000000 OR population > 25000000;

**Category**: WHERE

**Difficulty**: easy

**Type**: query

---

## Find articles viewed by author id 1.

**Answer**: SELECT DISTINCT author_id AS id FROM Views WHERE author_id = 1;

**Category**: DISTINCT

**Difficulty**: easy

**Type**: query

---

## Select invalid tweets longer than 15 characters.

**Answer**: SELECT tweet_id FROM Tweets WHERE LENGTH(content) > 15;

**Category**: STRING FUNCTIONS

**Difficulty**: easy

**Type**: query

---

## Write a query for product sales analysis.

**Answer**: SELECT product_id, year, quantity, price FROM Sales s JOIN Product p ON s.product_id = p.product_id;

**Category**: JOIN

**Difficulty**: easy

**Type**: query

---

## How to use CTE for complex queries?

**Answer**: WITH cte AS (SELECT * FROM table) SELECT * FROM cte WHERE condition;

**Category**: CTE

**Difficulty**: medium

**Type**: query

---

## Find the percentage of users who are active.

**Answer**: SELECT ROUND((COUNT(CASE WHEN active = 1 THEN 1 END) * 100.0 / COUNT(*)), 2) FROM users;

**Category**: AGGREGATE

**Difficulty**: medium

**Type**: query

---

## Query to find the mode (most frequent value) in a column.

**Answer**: SELECT mode_column FROM (SELECT column, COUNT(*) as cnt FROM table GROUP BY column ORDER BY cnt DESC LIMIT 1) t;

**Category**: AGGREGATE

**Difficulty**: hard

**Type**: query

---

## How to handle date ranges in queries?

**Answer**: SELECT * FROM orders WHERE order_date BETWEEN '2025-01-01' AND '2025-12-31';

**Category**: DATE FUNCTIONS

**Difficulty**: easy

**Type**: query

---

## Write a query using LIKE for pattern matching.

**Answer**: SELECT * FROM customers WHERE name LIKE 'A%';

**Category**: LIKE

**Difficulty**: easy

**Type**: query

---

## Find the first and last login for each user.

**Answer**: SELECT user_id, MIN(login_time) as first, MAX(login_time) as last FROM logins GROUP BY user_id;

**Category**: GROUP BY

**Difficulty**: medium

**Type**: query

---

## How to use CASE statement for conditional logic?

**Answer**: SELECT name, CASE WHEN salary > 50000 THEN 'High' ELSE 'Low' END as category FROM employees;

**Category**: CASE

**Difficulty**: easy

**Type**: query

---

## Query to swap gender in a table.

**Answer**: UPDATE salary SET sex = CASE WHEN sex = 'm' THEN 'f' ELSE 'm' END;

**Category**: UPDATE

**Difficulty**: medium

**Type**: query

---

## Find consecutive numbers in a table.

**Answer**: SELECT DISTINCT l1.num AS ConsecutiveNums FROM Logs l1 JOIN Logs l2 ON l1.id = l2.id + 1 AND l1.num = l2.num JOIN Logs l3 ON l2.id = l3.id + 1 AND l2.num = l3.num;

**Category**: JOIN

**Difficulty**: hard

**Type**: query

---

## Write a query for self-join to find employees earning more than managers.

**Answer**: SELECT e1.name FROM employee e1 JOIN employee e2 ON e1.managerId = e2.id WHERE e1.salary > e2.salary;

**Category**: JOIN

**Difficulty**: medium

**Type**: query

---

## How to delete duplicate emails?

**Answer**: DELETE p1 FROM Person p1 JOIN Person p2 ON p1.email = p2.email AND p1.id > p2.id;

**Category**: DELETE

**Difficulty**: medium

**Type**: query

---

## Find the rank of each employee by salary.

**Answer**: SELECT name, salary, DENSE_RANK() OVER (ORDER BY salary DESC) as rank FROM employees;

**Category**: WINDOW FUNCTION

**Difficulty**: medium

**Type**: query

---

## Query to find overlapping intervals.

**Answer**: SELECT * FROM meetings m1 WHERE EXISTS (SELECT 1 FROM meetings m2 WHERE m1.start < m2.end AND m1.end > m2.start AND m1.id != m2.id);

**Category**: SUBQUERY

**Difficulty**: hard

**Type**: query

---

## How to use FULL OUTER JOIN?

**Answer**: SELECT * FROM table1 FULL OUTER JOIN table2 ON table1.id = table2.id;

**Category**: JOIN

**Difficulty**: medium

**Type**: query

---

## Write a query for cohort analysis.

**Answer**: SELECT cohort_month, COUNT(*) as users FROM (SELECT DATE_TRUNC('month', signup_date) as cohort_month FROM users) GROUP BY cohort_month;

**Category**: DATE FUNCTIONS

**Difficulty**: hard

**Type**: query

---

## Find the median salary.

**Answer**: SELECT AVG(salary) as median FROM (SELECT salary FROM employees ORDER BY salary LIMIT 2 - (SELECT COUNT(*) FROM employees) % 2 OFFSET (SELECT (COUNT(*) - 1) / 2 FROM employees)) t;

**Category**: AGGREGATE

**Difficulty**: hard

**Type**: query

---

## How to use EXCEPT to find differences between two sets?

**Answer**: SELECT * FROM table1 EXCEPT SELECT * FROM table2;

**Category**: SET OPERATIONS

**Difficulty**: medium

**Type**: query

---

## Query to find top 3 salaries per department.

**Answer**: SELECT * FROM (SELECT d.name as dep, e.name, e.salary, DENSE_RANK() OVER (PARTITION BY e.departmentId ORDER BY e.salary DESC) as rnk FROM employee e JOIN department d ON e.departmentId = d.id) WHERE rnk <= 3;

**Category**: WINDOW FUNCTION

**Difficulty**: hard

**Type**: query

---

## How to create an index on a table?

**Answer**: CREATE INDEX idx_name ON table(column);

**Category**: INDEX

**Difficulty**: easy

**Type**: query

---

## Write a query using JSON functions to extract data.

**Answer**: SELECT json_column->>'key' FROM table;

**Category**: JSON

**Difficulty**: medium

**Type**: query

---

## Find users who have never made a purchase.

**Answer**: SELECT u.name FROM Users u LEFT JOIN Orders o ON u.id = o.buyer_id WHERE o.buyer_id IS NULL;

**Category**: JOIN

**Difficulty**: medium

**Type**: query

---

