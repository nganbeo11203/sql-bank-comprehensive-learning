# SQL Advanced Commands and Techniques

## 1. CTE (Common Table Expressions)
Common Table Expressions allow you to define temporary result sets that can be referenced within a SELECT, INSERT, UPDATE, or DELETE statement.

### Syntax:
```sql
WITH cte_name AS (
    SELECT column1, column2
    FROM table_name
    WHERE condition
)
SELECT * FROM cte_name;
```

## 2. Window Functions
Window functions perform calculations across a set of table rows that are somehow related to the current row.

### Syntax:
```sql
SELECT column1, 
       window_function() OVER (PARTITION BY column2 ORDER BY column3)
FROM table_name;
```

## 3. JSON Functions
Working with JSON data type allows for direct manipulation of JSON objects within SQL.

### Example:
```sql
SELECT json_column->>'key' AS value
FROM table_name;
```

## 4. MERGE Statement
The MERGE statement is used to modify data in a target table based on data from a source table.

### Syntax:
```sql
MERGE INTO target_table AS target
USING source_table AS source
ON target.id = source.id
WHEN MATCHED THEN
    UPDATE SET target.column = source.column
WHEN NOT MATCHED THEN
    INSERT (column)
    VALUES (source.column);
```

## 5. Recursive Queries
Recursive queries allow you to retrieve hierarchical or parent-child relationships.

### Syntax:
```sql
WITH RECURSIVE cte_name AS (
    SELECT initial_column
    FROM table_name
    WHERE condition
    UNION ALL
    SELECT column1
    FROM table_name
    JOIN cte_name ON table_name.parent_id = cte_name.id
)
SELECT * FROM cte_name;
```

## 6. Full-Text Search
Full-Text Search allows you to run more complex queries on string data.

### Example:
```sql
SELECT *
FROM table_name
WHERE MATCH(column1) AGAINST ('search term');
```
