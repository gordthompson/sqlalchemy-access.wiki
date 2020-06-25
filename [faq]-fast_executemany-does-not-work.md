That's right. It doesn't.

pyodbc's `fast_executemany` feature depends on an internal ODBC mechanism named "parameter arrays" and the Microsoft Access ODBC driver does not support them, so `fast_executemany` simply cannot work with this dialect.