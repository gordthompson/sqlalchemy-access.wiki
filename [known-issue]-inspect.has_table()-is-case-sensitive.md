Access SQL is case-insensitive regarding table and column names. However, reflection in this dialect is case-sensitive — particularly the `has_table()` function — which can lead to errors like this:

```python
with engine.begin() as conn:
    # equivalent of "DROP TABLE IF EXISTS MyTable"
    try:
        conn.exec_driver_sql("DROP TABLE MyTable")
    except ProgrammingError as pe:
        if "Table 'MyTable' does not exist." not in pe.args[0]:
            raise

df = pd.DataFrame([(1, "foo"), (2, "bar")], columns=["id", "txt"])

df.to_sql("MyTable", engine, index=False)  # mixed case

df.to_sql("mytable", engine, if_exists="append", index=False)  # lower case
"""
sqlalchemy.exc.ProgrammingError: … Table 'mytable' already exists.
"""
```

Solution: Be consistent with specifying table names.
