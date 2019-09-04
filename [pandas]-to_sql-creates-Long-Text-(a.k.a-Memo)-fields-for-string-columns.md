String values in a pandas DataFrame column can be larger than the maximum length of an Access "Short Text" column (255 characters), so when using `to_sql` to create an Access table the columns are created as "Long Text" (a.k.a. "Memo"). This will be fine in many cases, but Long Text columns cannot be used in JOINs so you may want to convert some Long Text columns to Short Text.

For example:

```python
df = pd.DataFrame(
    [(1, 'a'),
     (2, 'abcde'),
    ], columns=['id', 'text_column'])
max_text_column_len = df.text_column.map(lambda x: len(x) if x else 0).max()
df.to_sql("my_table", engine, if_exists="replace", index=False)
if max_text_column_len <= 255:
    engine.execute(f"ALTER TABLE my_table ALTER COLUMN text_column TEXT({max_text_column_len})")
```