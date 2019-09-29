When we create a table using `to_sql` the resulting table has no primary key or indexes. Fortunately it is easy to add them afterwards by issuing DDL commands. For example

```python
import pandas as pd
import sqlalchemy_access as sa_a

# create tables via to_sql
df = pd.DataFrame(
    [(1, 'Homer'),
    ], columns=['ID', 'ParentName'],)
dtype_dict = {'ID': sa_a.AutoNumber, 'ParentName': sa_a.ShortText(20)}
df.to_sql('parent', engine, if_exists='replace', index=None, dtype=dtype_dict)
#
df = pd.DataFrame(
    [(1, 1, 'Lisa'),
    ], columns=['ID', 'ParentID', 'ChildName'],)
dtype_dict = {'ID': sa_a.AutoNumber, 'ParentID': sa_a.LongInteger, 'ChildName': sa_a.ShortText(20)}
df.to_sql('child', engine, if_exists='replace', index=None, dtype=dtype_dict)

# now add primary keys and foreign key index
sql = f"ALTER TABLE parent ALTER COLUMN ID {sa_a.AutoNumber.__visit_name__} PRIMARY KEY"
engine.execute(sql)
sql = f"ALTER TABLE child ALTER COLUMN ID {sa_a.AutoNumber.__visit_name__} PRIMARY KEY"
engine.execute(sql)
sql = f"CREATE INDEX IX_child_ParentID ON child (ParentID)"
engine.execute(sql)
```

The `__visit_name__` variable inserts the correct DDL column type into the statement (`COUNTER` in this case).

Note: 

Due to a limitation of Access ODBC we cannot add a foreign key constraint via DDL. That is, the following ***will not*** work:

```python
sql = """\
ALTER TABLE child
   ADD CONSTRAINT FK_child_ParentID
   FOREIGN KEY CONSTRAINT (ParentID) REFERENCES
      parent (ID)
   ON UPDATE CASCADE
   ON DELETE CASCADE
"""
engine.execute(sql)
```