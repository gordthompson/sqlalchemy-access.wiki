When saving a DataFrame with `to_sql`, pandas makes some assumptions regarding the data types of the columns it creates. These assumptions are "safe" ones, intending to ensure that no data is lost. However, they may not be the best choices depending on your needs.

For example, this code ...

```python
import pandas as pd

df = pd.DataFrame(
    [('bacon', 5.99),
     ('ham', 21.99),
    ], columns=['id', 'price'],)
df.to_sql('product', engine, if_exists='replace', index=None)
```

... produces a table where the [id] column is `Long Text` and the [price] column is `Double`. 

![product1.png](https://i.stack.imgur.com/zsxR2.png)

If you'd prefer that the [id] column is `Short Text` and the [price] column is `Currency` then simply specify them using the `dtype=` argument:

```python
import pandas as pd
import sqlalchemy_access as sa_a

df = pd.DataFrame(
    [('bacon', 5.99),
     ('ham', 21.99),
    ], columns=['id', 'price'],)
dtype_dict = {'id': sa_a.ShortText(20), 'price': sa_a.Currency}
df.to_sql('product', engine, if_exists='replace', index=None, dtype=dtype_dict)
```

![product2.png](https://i.stack.imgur.com/YMUxN.png)

See also:

[[faq] field (column) type summary](https://github.com/sqlalchemy/sqlalchemy-access/wiki/%5Bfaq%5D-field-(column)-type-summary)