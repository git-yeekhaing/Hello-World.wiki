**Validation Rules**
* Rules around validating the value might change frequently -> no validation
* Rules around validating the value are complex -> no validation
* We want to make sure we have the right type or domain of value -> add validation

**Index**
- Can be large! Stores data from at least one column of the real table
- Slows down insert/update/delete - the index has to be updated!
- Index might not actually get used!

Useful SQL 
```sql
Select pg_size_pretty (pg_relation_size('users_username_idx'));

SELECT relname, relkind
FROM pg_class
WHERE relkind = 'i';

CREATE EXTENSION pageinspect;

SELECT *
FROM bt_metap('users_username_idx');

SELECT *
FROM bt_page_items('users_username_idx', 3);

