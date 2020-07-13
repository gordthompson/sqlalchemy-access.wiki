Access SQL does not support "upserts" (e.g., `ON DUPLICATE KEY` or `INSERT ... ON CONFLICT`) but we can upsert from a DataFrame to Access using a temporary table, an UPDATE statement, and an INSERT statement. For example, if the existing table has a 2-column composite primary key the code would be something like this:

``` python
import pandas as pd
import sqlalchemy as sa
import sqlalchemy_access as sa_a

# ...

main_table_name = "Branch"
temp_table_name = "zzzUpsertTemp"

# initial state
with engine.begin() as conn:
    print(conn.execute(sa.text(f"SELECT * FROM {main_table_name}")).fetchall())
    """console output:
    [('ATB', 'Calgary', '555 5th St NE', 5), 
     ('TD', 'Calgary', '???', -1)]
    """
# test data
data_update = pd.DataFrame(
    [
        ("ATB", "Medicine Hat", "ADDED: 333 3rd St", 3),
        ("TD", "Calgary", "UPDATED: 1717 17th Ave SW", 7),
    ],
    columns=["Institution", "City", "Address", "ATMs"],
)

# step 1: upload to temporary table
data_update.to_sql(
    temp_table_name,
    engine,
    if_exists="replace",
    index=False,
    dtype={
        # override default LongText type for (PK) columns to be JOINed
        "Institution": sa_a.ShortText(50),
        "City": sa_a.ShortText(50),
    },
)
with engine.begin() as conn:
    #
    # step 2: update
    sql = sa.text(
        f"""\
        UPDATE 
            {main_table_name} main
            INNER JOIN 
            {temp_table_name} tmp
            ON main.Institution = tmp.Institution 
                AND main.City = tmp.City
        SET main.Address = tmp.Address, main.ATMs = tmp.ATMs
        """
    )
    conn.execute(sql)
    #
    # step 3: insert
    sql = sa.text(
        f"""\
        INSERT INTO {main_table_name} (Institution, City, Address, ATMs)
        SELECT Institution, City, Address, ATMs FROM {temp_table_name} tmp
        WHERE NOT EXISTS (
            SELECT * FROM {main_table_name} main
            WHERE main.Institution = tmp.Institution
                AND main.City = tmp.City
            )
        """
    )
    conn.execute(sql)
# exit "with" block to trigger commit

# step 4: clean up
with engine.begin() as conn:
    conn.execute(sa.text(f"DROP TABLE {temp_table_name}"))

# final state
with engine.begin() as conn:
    print(conn.execute(sa.text(f"SELECT * FROM {main_table_name}")).fetchall())
    """console output:
    [('ATB', 'Calgary', '555 5th St NE', 5), 
     ('TD', 'Calgary', 'UPDATED: 1717 17th Ave SW', 7), 
     ('ATB', 'Medicine Hat', 'ADDED: 333 3rd St', 3)]
    """
```
